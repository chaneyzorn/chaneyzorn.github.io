---
title: 用 k8s 原生机制实现后端能力
url: "/codes/kubernetes-native-backend/"
date: 2026-12-13T16:19:38+08:00
isCJKLanguage: true
draft: false
tags:
  - kubernetes
  - backend
  - architecture
  - persistence
  - service-discovery
---

不久前，我实现了一个简单的后端服务。为了减少外部依赖和部署复杂度，我将持久化、认证、变更通知等能力委托给 k8s 原生机制。

## 1. 后端能力与 k8s 机制

一个常见的后端服务，即使业务逻辑很简单，也通常需要持久化、并发控制、身份认证、变更通知和服务发现。为这些能力分别引入数据库、消息队列和注册中心，会增加部署配置、凭据管理和故障排查的复杂度。k8s API 已经提供了部分相近能力。对于数据量小、写入频率低、状态不复杂的服务，可以直接组合这些机制，减少外部依赖。

| 后端能力 | 可复用的 k8s 机制 |
| --- | --- |
| 持久化存储 | ConfigMap、Secret |
| 乐观并发控制 | `resourceVersion` |
| 认证与授权 | ServiceAccount、TokenReview、mTLS、RBAC |
| 变更通知 | Watch、Informer |
| 实时分发 | 长轮询与 Informer 结合 |
| 副本发现与状态聚合 | EndpointSlice，以及旧版 Endpoints |
| 网络访问控制 | Service 暴露方式、NetworkPolicy |

这些机制可以独立使用，也可以围绕同一份状态组合。例如，服务将状态写入 ConfigMap，通过 `resourceVersion` 避免并发覆盖，再由 Informer 接收变更并唤醒等待中的 HTTP 请求。

## 2. 使用 ConfigMap 和 Secret 保存状态

[ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) 适合保存非敏感配置和少量结构化状态，[Secret](https://kubernetes.io/docs/concepts/configuration/secret/) 适合保存令牌、密钥等敏感数据。ConfigMap 的常见消费方式包括：

- 卷挂载（内容为只读）；
- 环境变量注入（内容为只读）；
- 使用 k8s API 读写对象（内容可读写，用作后端状态存储）；

作为示例，下面的 ConfigMap 保存了一组功能开关：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: feature-flags
  namespace: example
  labels:
    app.kubernetes.io/managed-by: config-service
data:
  flags.json: |
    {"newCheckout":true}
  max-concurrency: "20"
```

对象名称可以作为记录主键，标签可以用于筛选同一类对象，命名空间可以提供基础隔离。少量数据也可以序列化为 JSON 后存入对象的 `data` 字段。

### 2.1 通过 k8s API 读写

集群内应用可以使用 Pod 的 ServiceAccount 调用 k8s API。下面的 client-go 示例先读取 `flags.json`，再通过 Merge Patch 将 `max-concurrency` 更新为 `30`。Merge Patch 只修改指定字段，`data` 中的其他键保持不变。

```go
import (
    "context"

    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/apimachinery/pkg/types"
    "k8s.io/client-go/kubernetes"
)

func readAndUpdateFlags(ctx context.Context, client kubernetes.Interface) (string, error) {
    configMaps := client.CoreV1().ConfigMaps("example")

    cm, err := configMaps.Get(ctx, "feature-flags", metav1.GetOptions{})
    if err != nil {
        return "", err
    }
    flags := cm.Data["flags.json"]

    patch := []byte(`{"data":{"max-concurrency":"30"}}`)
    if _, err := configMaps.Patch(
        ctx,
        "feature-flags",
        types.MergePatchType,
        patch,
        metav1.PatchOptions{},
    ); err != nil {
        return "", err
    }
    return flags, nil
}
```

调用方需要相应对象的 `get` 和 `patch` 权限。涉及“读取—修改—写回”的并发更新时，还需要处理 `resourceVersion` 冲突。

### 2.2 通过卷挂载读取

Pod 可以将 ConfigMap 挂载为目录，每个 `data` 键对应一个文件，应用可以读取 `/etc/config/flags.json` 和 `/etc/config/max-concurrency`：

```yaml
spec:
  containers:
    - name: app
      volumeMounts:
        - name: config
          mountPath: /etc/config
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: feature-flags
```

ConfigMap 卷始终只读，省略 `readOnly` 或将其设为 `false` 都不会改变这一点。示例显式设置 `readOnly: true` 是为了明确挂载用途。卷挂载适合提供配置，不适合应用回写状态。

ConfigMap 从外部更新后，kubelet 会将新内容最终同步到普通卷挂载的文件中。需要注意的特例是，通过 `subPath` 挂载的单个文件不会自动更新：

```yaml
spec:
  containers:
    - name: app
      volumeMounts:
        - name: config
          mountPath: /etc/config/flags.json
          subPath: flags.json
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: feature-flags
```

### 2.3 通过环境变量注入

只需要个别标量配置时，可以将指定的 ConfigMap 键注入环境变量：

```yaml
env:
  - name: MAX_CONCURRENCY
    valueFrom:
      configMapKeyRef:
        name: feature-flags
        key: max-concurrency
```

环境变量在容器启动时确定。ConfigMap 更新不会修改已运行进程的环境变量，容器需要重启后才能读取新值。

Secret 的读写方式相近，敏感字段可以放在 `stringData` 或 Base64 编码后的 `data` 中。`stringData` 只是提交时的便捷写法，k8s API Server 会将其中的内容编码为 Base64，再合并到 `data` 中。Base64 只负责数据编码，不具备保密能力，也不能替代静态加密。

这种存储方式存在一些局限：

- ConfigMap 和 Secret 的单个对象均有 1 MiB 的大小限制；
- 更新通常以整个对象为单位，不适合频繁修改的大型文档；
- k8s API 不支持复杂的条件查询、聚合查询和多对象事务；
- 对象会随命名空间删除而删除，持久化不等于已经具备备份和灾难恢复能力；
- 大量对象和高频读写会增加 API Server 及其后端存储的负担；

这类存储更适合功能开关、控制参数等规模可控的数据。需要保存完整历史、执行复杂查询或维持多记录事务时，独立数据库更适合这类要求。

## 3. 使用 resourceVersion 实现乐观并发控制

多个副本同时修改同一个对象时，简单的“读取—修改—写入”可能覆盖其他副本刚刚提交的更新。k8s 对象的 [`metadata.resourceVersion`](https://kubernetes.io/docs/reference/using-api/api-concepts/#resource-versions) 可以作为并发控制条件。

一次更新可以按照以下流程执行：

1. 读取对象，取得当前的 `resourceVersion`；
2. 在内存中修改对象；
3. 携带原 `resourceVersion` 提交更新；
4. 如果对象已被其他客户端修改，API Server 返回冲突错误；
5. 重新读取最新对象，并重放修改操作；

下面的示例使用 client-go 的冲突重试工具。`Get` 返回的对象已经携带 `resourceVersion`，发生更新冲突时，闭包会重新读取对象并重放修改。示例省略了客户端初始化。

```go
import (
    "context"
    "strconv"

    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/client-go/kubernetes"
    "k8s.io/client-go/util/retry"
)

func setMaxConcurrency(ctx context.Context, client kubernetes.Interface, value int) error {
    configMaps := client.CoreV1().ConfigMaps("example")

    return retry.RetryOnConflict(retry.DefaultRetry, func() error {
        cm, err := configMaps.Get(ctx, "feature-flags", metav1.GetOptions{})
        if err != nil {
            return err
        }
        cm.Data["max-concurrency"] = strconv.Itoa(value)
        _, err = configMaps.Update(ctx, cm, metav1.UpdateOptions{})
        return err
    })
}
```

`DefaultRetry` 是 client-go 预设的退避重试策略：

```go
var DefaultRetry = wait.Backoff{
    Steps:    5,                     // 最多执行 5 次：首次尝试 + 最多 4 次重试
    Duration: 10 * time.Millisecond, // 基础等待时间
    Factor:   1.0,                   // 等待时间不随重试次数增长
    Jitter:   0.1,                   // 加入少量随机扰动，避免多个客户端同时重试
}
```

只有 Conflict 错误会触发重试，其他错误会立即返回；达到次数上限后返回最后一次冲突错误，不会无限重试。

`resourceVersion` 表示 k8s 对象的内部版本，主要服务于 API 并发控制和缓存同步。业务客户端如果需要判断数据是否发生变化，可以使用单独的业务版本号或内容摘要。业务版本号的更新应与对象写入放在同一次冲突重试中，避免版本号与实际内容不一致。

乐观并发控制只覆盖单个对象。多个对象之间不存在自动事务，因此状态更新、审计记录和计数器更新可能出现部分成功。需要跨对象一致性的服务，应定义补偿、重试或幂等处理规则。

对象首次创建也需要考虑并发。多个副本可能同时判断对象不存在，随后只有一个副本创建成功，其余副本收到“对象已存在”错误。创建流程需要处理这种情况，而不能只处理更新冲突。

## 4. 使用 ServiceAccount、TokenReview 和 mTLS 处理身份

集群内的工作负载已经具有 [ServiceAccount](https://kubernetes.io/docs/reference/access-authn-authz/authentication/) 身份。服务可以接受短期 ServiceAccount 令牌，并通过 [TokenReview API](https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-review-v1/) 验证令牌，避免自行实现账号、密码和会话存储。

以 [Headlamp](https://headlamp.dev/) 为例，用户通过 `kubectl create token` 生成 ServiceAccount 令牌，再将其粘贴到登录页面。登录后的操作权限由该 ServiceAccount 的 RBAC 配置决定。[Headlamp 官方安装文档](https://headlamp.dev/docs/latest/installation/#create-a-service-account-token)提供了完整步骤。

![Headlamp 的服务账号令牌身份验证页面](asserts/headlamp-service-account-token.webp#center)

验证过程需要检查：

- 令牌是否通过认证；
- 返回的用户名是否属于预期的 ServiceAccount；
- 令牌的 audience 是否包含当前服务；
- 该身份是否有权执行请求的操作。

audience 用于标识令牌的预期接收方，签发给其他服务的令牌不适用于本服务。TokenReview 负责认证，不会自动完成业务授权。身份白名单、应用权限策略或 k8s 授权机制仍需明确哪些操作可以执行。

下面的示例同时检查认证结果、audience 和允许写入的 ServiceAccount。最后一步属于应用授权，不能由 TokenReview 代替。

```go
import (
    "context"
    "errors"
    "slices"

    authenticationv1 "k8s.io/api/authentication/v1"
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/client-go/kubernetes"
)

func authenticate(ctx context.Context, client kubernetes.Interface, token string) error {
    review, err := client.AuthenticationV1().TokenReviews().Create(
        ctx,
        &authenticationv1.TokenReview{
            Spec: authenticationv1.TokenReviewSpec{
                Token:     token,
                Audiences: []string{"config-service"},
            },
        },
        metav1.CreateOptions{},
    )
    if err != nil {
        return err
    }
    if !review.Status.Authenticated ||
        !slices.Contains(review.Status.Audiences, "config-service") {
        return errors.New("unauthenticated")
    }

    const writer = "system:serviceaccount:ops:config-writer"
    if review.Status.User.Username != writer {
        return errors.New("forbidden")
    }
    return nil
}
```

mTLS 适合需要传输层双向认证的调用关系。服务端通过受信 CA 验证客户端证书，再从证书中取得身份。证书链验证解决了身份可信问题，访问权限仍需单独配置。受信 CA 的范围也应受到控制，避免无关证书获得管理权限。

服务端可以通过以下 TLS 配置要求并验证客户端证书。`serverCert` 是服务端证书，`clientCAPool` 只包含受信的客户端 CA。

```go
import "crypto/tls"

tlsConfig := &tls.Config{
    MinVersion:   tls.VersionTLS12,
    Certificates: []tls.Certificate{serverCert},
    ClientCAs:    clientCAPool,
    ClientAuth:   tls.RequireAndVerifyClientCert,
}
```

ServiceAccount 更适合工作负载身份。需要识别具体人员、区分用户角色或接入企业账号体系时，OIDC 等用户身份机制通常更合适。让所有人员共享同一个 ServiceAccount 令牌，会削弱审计记录的个人可追溯性。

ServiceAccount + TokenReview 与 mTLS 是两套独立的认证机制，分别在应用层和 TLS 握手阶段验证调用方身份。服务可以选择其中一种，也可以组合使用；组合时需要明确是任一机制通过即可，还是两种都必须通过，以及授权和审计采用哪个身份。

## 5. 使用 Informer 接收对象变更

k8s Watch API 可以持续返回对象变更。Go 客户端中的 [Informer](https://pkg.go.dev/k8s.io/client-go/tools/cache#SharedInformer) 在 List 和 Watch 之上维护本地缓存，并向事件处理器提供新增、更新和删除通知。

Informer 适合维护“当前状态”的本地副本。多个组件共享同一个 Informer，还可以减少重复 Watch 和 API 请求。

下面的示例监听带有指定标签的 ConfigMap，并把新增、更新和删除事件合并为一次变更唤醒。事件处理器不关心数据增量，消费者被唤醒后重新读取当前状态。

```go
import (
    "context"

    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/client-go/informers"
    "k8s.io/client-go/kubernetes"
    "k8s.io/client-go/tools/cache"
)

func watchConfigs(ctx context.Context, client kubernetes.Interface) <-chan struct{} {
    changes := make(chan struct{}, 1)
    notify := func() {
        select {
        case changes <- struct{}{}:
        default:
            // channel 已满时丢弃本次通知，已有通知足以触发一次最新状态读取
        }
    }

    factory := informers.NewSharedInformerFactoryWithOptions(
        client,
        0,
        informers.WithNamespace("example"),
        informers.WithTweakListOptions(func(options *metav1.ListOptions) {
            options.LabelSelector = "app.kubernetes.io/managed-by=config-service"
        }),
    )
    informer := factory.Core().V1().ConfigMaps().Informer()
    informer.AddEventHandler(cache.ResourceEventHandlerFuncs{
        AddFunc:    func(any) { notify() },
        UpdateFunc: func(_, _ any) { notify() },
        DeleteFunc: func(any) { notify() },
    })

    factory.Start(ctx.Done())
    factory.WaitForCacheSync(ctx.Done())
    return changes
}
```

消费端等待同一个 channel 的通知，并在收到通知后重新读取对象：

```go
import (
    "context"
    "fmt"

    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/client-go/kubernetes"
)

func consumeChanges(ctx context.Context, client kubernetes.Interface, changes <-chan struct{}) {
    for {
        select {
        case <-ctx.Done():
            return
        case <-changes:
            cm, err := client.CoreV1().ConfigMaps("example").Get(
                ctx,
                "feature-flags",
                metav1.GetOptions{},
            )
            if err != nil {
                fmt.Printf("read current state: %v\n", err)
                continue
            }
            fmt.Printf("current flags: %s\n", cm.Data["flags.json"])
        }
    }
}
```

启动生产端和消费端时，将返回的 channel 传给消费函数：

```go
changes := watchConfigs(ctx, client)
go consumeChanges(ctx, client, changes)
```

带缓冲 channel 在这里只承担唤醒作用，因此可以合并连续事件；需要逐条处理事件的业务不能采用这种丢弃策略。

网络波动、代理超时或 API Server 重启可能导致 Watch 中断。API Server 和 etcd 也不会无限保留历史变更，watch cache 更新和 etcd compaction 会使旧版本逐渐不可用；客户端使用过旧的 `resourceVersion` 恢复 Watch 时，可能收到 `410 Gone`。`SharedInformerFactory` 会通过底层 Reflector 自动重连，并在需要时重新 List 获取最新状态和版本后恢复 Watch，无需应用手写恢复逻辑。

Informer 与持久消息队列的语义不同：

- 通知对应 k8s 对象的当前状态，而不是需要长期保存的业务事件；
- 事件处理器可能收到重复通知或重新同步产生的更新；
- 消费者收到通知后，应以对象当前内容为准，避免依赖单次事件中的增量；
- 需要逐条处理、失败重放或长期保留的业务事件，仍需要持久消息系统；

将事件处理设计为幂等操作，可以降低重复通知和重新同步带来的影响。

## 6. 结合长轮询与 Informer 分发变更

长轮询是一种模拟服务端推送的 HTTP 请求方式：客户端发起请求后，如果服务端暂时没有新数据，就先保持请求不返回；当数据发生变更或等待超时后，服务端才返回响应，客户端随后发起下一轮请求。

长轮询主要解决客户端需要及时获知变更，但不适合使用 WebSocket 等持久推送通道的问题。相比固定频率的短轮询，长轮询可以减少无效请求并缩短变更通知延迟，代价是服务端需要维护挂起请求及其连接资源。

Informer 可以接收 k8s 对象变更，HTTP 长轮询可以把变更转发给不具备 k8s API 访问权限的客户端。两者结合后，客户端无需直接连接集群 API，服务端也无需额外部署 Kafka、RabbitMQ 等消息中间件。

一次长轮询可以按照以下顺序处理（服务端视角）：

1. 为请求关注的对象注册本地变更等待者；
2. 读取当前状态及版本；
3. 如果客户端版本与服务端版本不同，立即返回最新状态；
4. 如果版本相同，等待本地 Informer 通知、超时或客户端断开；
5. 被唤醒后重新读取当前状态，再返回响应；

先注册等待者、再读取状态，可以缩小“读取完成后才注册”造成的通知丢失窗口。Informer 通知只负责唤醒等待者，响应内容仍来自最新状态，因此重复通知不会影响最终结果。

下面的处理函数保留了这一时序。`subscribe` 为每个请求注册独立的通知 channel，`readVersion` 和 `writeCurrent` 分别封装版本读取与最新状态的响应编码。

```go
import (
    "net/http"
    "time"
)

func handleWatch(w http.ResponseWriter, r *http.Request) {
    knownVersion := r.URL.Query().Get("version")
    changed, unsubscribe := subscribe("feature-flags")
    defer unsubscribe()

    currentVersion, err := readVersion(r.Context(), "feature-flags")
    if err != nil {
        // 当前状态读取失败，返回 500，客户端可稍后重试
        http.Error(w, "read state failed", http.StatusInternalServerError)
        return
    }
    if currentVersion != knownVersion {
        // 客户端持有版本与服务端不一致，立即返回最新状态
        writeCurrent(w, r)
        return
    }

    timer := time.NewTimer(60 * time.Second)
    defer timer.Stop()
    select {
    case <-changed:
        // 收到对象变更通知，重新读取并返回最新状态
        writeCurrent(w, r)
    case <-timer.C:
        // 等待期间没有变更，返回 204，客户端可发起下一轮长轮询
        w.WriteHeader(http.StatusNoContent)
    case <-r.Context().Done():
        // 客户端断开或请求被取消，直接退出，不再写入响应
    }
}
```

多副本部署时，每个副本都通过 Informer 监听同一对象。k8s Service 会按照负载均衡策略分配针对同一资源的写入请求和长轮询请求，它们可能落到不同副本。资源发生变更后，各副本都会收到通知，并唤醒连接到本副本的等待请求。因此，写入请求和长轮询请求不需要落在同一个副本上。

长轮询会占用连接和请求处理资源。服务端需要限制等待时长、设置代理超时、处理客户端断开，并监控每个副本的等待请求数量。需要高频双向通信时，WebSocket 或流式 RPC 可能更合适。

## 7. 使用 EndpointSlice 发现和聚合副本状态

[Service](https://kubernetes.io/docs/concepts/services-networking/service/#endpoints) 为客户端提供稳定访问入口，但负载均衡会隐藏具体副本。普通请求通常不需要关心副本位置；汇总每个副本的连接数、本地队列长度或运行状态时，则需要取得副本清单。

下面的 Service 选择带有 `app.kubernetes.io/name: config-service` 标签的 Pod，并将客户端发往 80 端口的请求转发到 Pod 的 8080 端口：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: config-service
  namespace: example
spec:
  selector:
    app.kubernetes.io/name: config-service
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

k8s 会为该 Service 创建 EndpointSlice，记录后端 Pod 的网络端点，并在 EndpointSlice 上设置 `kubernetes.io/service-name=config-service` 标签。应用可以读取 EndpointSlice，分别调用各副本的管理接口，再汇总结果。旧版 Endpoints 也能提供类似信息，但 k8s 官方文档已将 Endpoints 标记为弃用，并建议新客户端使用 EndpointSlice。

EndpointSlice 将 Service 的后端端点分片保存。k8s 默认以每个 slice 约 100 个端点作为分片控制目标，因此一个 Service 可能有多个 slice。以 201 个 Pod 为例，结构可能如下，实际分片由控制器决定：

```text
Service: config-service
  ├─ EndpointSlice: config-service-a
  │    ├─ endpoint: 10.244.1.11 → pod-001
  │    ├─ endpoint: 10.244.2.12 → pod-002
  │    └─ ... 共 100 个 endpoints
  ├─ EndpointSlice: config-service-b
  │    ├─ endpoint: 10.244.3.13 → pod-101
  │    └─ ... 共 100 个 endpoints
  └─ EndpointSlice: config-service-c
       └─ endpoint: 10.244.4.14 → pod-201
```

三副本 Service 通常只有一个 slice，其中包含三个 endpoints，可以看作同一结构在小规模下的子集。查询时需要遍历所有 slice，再遍历每个 slice 的 endpoints，不能假设只有一个 slice。

下面的示例通过 Service 名称筛选 EndpointSlice，排除明确标记为未就绪的端点，并读取名为 `http` 的端口，返回 `IP:port` 列表。取得地址后，可以并发查询各副本的管理接口。

```go
import (
    "context"
    "net"
    "strconv"

    discoveryv1 "k8s.io/api/discovery/v1"
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/client-go/kubernetes"
)

func readyPeers(ctx context.Context, client kubernetes.Interface) ([]string, error) {
    slices, err := client.DiscoveryV1().EndpointSlices("example").List(
        ctx,
        metav1.ListOptions{
            LabelSelector: discoveryv1.LabelServiceName + "=config-service",
        },
    )
    if err != nil {
        return nil, err
    }

    var peers []string
    for _, slice := range slices.Items {
        for _, port := range slice.Ports {
            if port.Name == nil || *port.Name != "http" || port.Port == nil {
                continue
            }
            for _, endpoint := range slice.Endpoints {
                if endpoint.Conditions.Ready != nil && !*endpoint.Conditions.Ready {
                    continue
                }
                for _, address := range endpoint.Addresses {
                    peers = append(peers, net.JoinHostPort(
                        address,
                        strconv.Itoa(int(*port.Port)),
                    ))
                }
            }
        }
    }
    return peers, nil
}
```

逐副本聚合需要处理以下问题：

- 为每个请求设置超时，避免单个副本阻塞整个聚合请求。
- 允许部分副本失败，并明确标记缺失数据。
- 根据就绪状态筛选端点，同时考虑滚动更新期间的短暂变化。
- 使用受保护的内部管理接口，避免将副本统计能力暴露给无关调用方。
- 控制聚合频率，副本较多时避免每次管理请求都产生大量内部调用。

这种方式适合低频管理查询。高频监控数据更适合由各副本主动上报到监控系统。

## 8. 使用 Service 和 NetworkPolicy 控制网络访问

后端服务通常同时提供两类接口：数据接口面向业务工作负载，提供状态读取等数据访问；管理接口面向少量运维调用方，提供写入、审计和状态管理。两类接口的调用方、访问频率和安全要求不同，将它们拆分为数据面和管理面，并分别监听端口，可以独立控制暴露范围和认证策略，避免管理接口跟随数据接口一起开放。

数据面和管理面监听不同端口后，还需要限制这些端口的网络可达范围。独立 Service 可以控制暴露方式，[NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) 可以控制访问来源。两者解决的问题不同，可以独立使用，也可以组合使用。

### 8.1 使用独立 Service 控制暴露方式

可以为同一组 Pod 的数据面和管理面分别创建 Service。数据面使用 ClusterIP，只在集群内部暴露；管理面根据运维访问需求选择 ClusterIP 或 NodePort：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: config-service
  namespace: example
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: config-service
  ports:
    - name: http
      port: 8080
      targetPort: http
---
apiVersion: v1
kind: Service
metadata:
  name: config-service-management
  namespace: example
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: config-service
  ports:
    - name: management
      port: 8081
      targetPort: management
```

两个 Service 选择同一组 Pod，但分别暴露不同端口。管理面只需要集群内访问时，也可以将第二个 Service 改为 ClusterIP；使用 NodePort 时，集群外能否访问还取决于节点网络、防火墙和安全组配置。

Pod 的容器端口需要分别命名为 `http` 和 `management`，与两个 Service 的 `targetPort` 对应。

这种方式简单，也不依赖 CNI 对 NetworkPolicy 的支持，但有几项局限：ClusterIP 默认面向整个集群开放，NodePort 不提供身份认证，Service 不提供按来源工作负载划分的白名单。

### 8.2 使用 NetworkPolicy 限制访问来源

需要按命名空间或工作负载限制访问时，可以添加 NetworkPolicy。下面的策略允许同一命名空间中的客户端 Pod 访问数据端口，只允许 `ops` 命名空间中的 Pod 访问管理端口：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: config-service-ingress
  namespace: example
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: config-service
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: config-client
      ports:
        - protocol: TCP
          port: 8080
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ops
      ports:
        - protocol: TCP
          port: 8081
```

未被规则允许的其他入站连接会被拒绝。该策略只包含 `Ingress`，因此不限制这些 Pod 的出站连接。NetworkPolicy 是否生效依赖 CNI 支持，多条策略的允许规则会叠加。

NetworkPolicy 可以限制 Pod、命名空间、IP 和端口，但不能识别 HTTP 路径、Bearer Token 或用户角色。Service 决定服务以什么方式暴露，NetworkPolicy 决定哪些来源可以连接；需要简单划分数据面和管理面时，可以先使用独立 Service，需要细粒度网络隔离时再叠加 NetworkPolicy。两者都不能替代 TokenReview、mTLS 和应用授权。

## 9. 评估适用场景

这种方案适合数据量小、写入频率低、以当前状态为主的服务。采用前可以检查以下几点：

- **数据与负载**：ConfigMap 和 Secret 的单个对象上限为 1 MiB，更新通常以整个对象为单位。对象数量、更新频率、Watch 数量和长轮询连接数也会增加 API Server 或应用的负载。
- **一致性**：`resourceVersion` 只提供单对象并发控制，跨对象事务、全局单调计数和多副本协调仍需自行设计。
- **可用性**：API Server 不可用时，对象写入、TokenReview 和 Watch 可能失败，需要明确拒绝请求或使用本地缓存提供只读服务等处理方式。
- **权限**：RBAC 应限制在必要的命名空间、资源和操作上。Informer 需要的 List 和 Watch 权限可能扩大服务可读取的数据范围，Secret 还需要结合静态加密使用。
- **运行环境**：服务会依赖 k8s API、身份模型和网络环境。需要在其他环境运行时，可以通过接口隔离这些依赖并保留替代实现。

需要复杂查询、多记录事务、高频写入、完整历史、严格审计或持久事件重放时，数据库和消息系统等专用组件更合适。

## 参考资料

- [k8s 官方文档：ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) —— 介绍 ConfigMap 的用途、数据限制和安全边界。
- [k8s 官方文档：Secret](https://kubernetes.io/docs/concepts/configuration/secret/) —— 介绍 Secret 的用途、大小限制、静态加密和访问控制要求。
- [k8s 官方文档：API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/#resource-versions) —— 说明 `resourceVersion`、乐观并发控制以及 List/Watch 的状态同步机制。
- [k8s 官方文档：TokenReview API](https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-review-v1/) —— 定义令牌认证请求及 audience 校验结果。
- [k8s 官方文档：Authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/) —— 介绍 ServiceAccount、客户端证书及用户身份模型。
- [k8s 官方文档：Service](https://kubernetes.io/docs/concepts/services-networking/service/#endpoints) —— 介绍服务发现、EndpointSlice，以及旧版 Endpoints 的弃用状态。
- [k8s 官方文档：NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) —— 介绍 Pod 入站和出站流量的网络访问控制及 CNI 要求。
- [client-go 文档：cache 包与 SharedInformer](https://pkg.go.dev/k8s.io/client-go/tools/cache#SharedInformer) —— 说明客户端缓存、Watch 和 Informer 事件处理机制。
- [Headlamp 官方文档：Authentication / Log-in](https://headlamp.dev/docs/latest/installation/#create-a-service-account-token) —— 介绍创建 ServiceAccount、配置 RBAC、生成令牌并登录 Headlamp 的流程。
