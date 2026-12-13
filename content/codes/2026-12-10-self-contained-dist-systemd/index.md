---
title: 把 systemd 当作容器运行时
url: "/codes/self-contained-dist-systemd/"
date: 2026-12-10T01:01:08+08:00
isCJKLanguage: true
draft: false
tags:
  - systemd
  - rootfs
  - self-contained
  - offline
  - deployment
  - linux
  - container
---

最近在做一个部署工具，它将一个 k8s 算力平台交付到客户环境。部署工具本身是用 docker 运行的，在真实的交付中，就会存在这样的问题：它用于部署容器环境，自己却要先有容器运行时才能跑——那它自己怎么上线？这就成了一个先有鸡还是先有蛋的问题，我需要让部署工具能够自举。

客户那边的环境通常是网络隔离的，而且发行版、CPU 架构五花八门，如果让部署工具先自己携带一份 docker 软件包，需要覆盖多种版本：`(ubuntu22/24 + oe22/24 + kylin v10/11)` x `(x86_64 + aarch64)` = 12。需要为 12 种组合各准备一份 docker 离线包，维护成本过高；我希望交付物至少与发行版无关。

之前我记录过一篇类似的自包含分发笔记《[检查工具的自包含分发](/codes/self-contained-dist-tools/)》，它一开始就考虑了避免容器依赖，没有采用容器打包，而是用 Python [zipapp](https://docs.python.org/zh-cn/3/library/zipapp.html) 打包，这种做法只适用于纯 Python 技术栈的项目。

这个部署工具选择了容器打包，因此也需要解决容器自身的自包含分发问题。

## 1. 想过的几种方式

**随身带一个 docker / [Podman](https://podman.io/)**。引擎和应用镜像一起打包。需要附带支持容器存储和容器网络的组件，其中一些无法静态分发，还与系统版本紧密耦合（网络规则要写入宿主 netfilter，iptables 的 legacy/nft 后端随发行版代际而不同；cgroup 用 v1 还是 v2 也由内核和发行版决定）；另外还需要考虑携带的容器运行时和将要部署的 k8s 平台的运行时之间的关系，以免引入预期外的冲突。

**只带底层运行时（[runc](https://github.com/opencontainers/runc) / [crun](https://github.com/containers/crun) / [youki](https://github.com/youki-dev/youki)）**。这些运行时比完整的 docker/podman 更精简，因此分发难度更低，但它们只负责按 [OCI 规范](https://opencontainers.org/)拉起容器进程，进程守护、自动重启、日志、cgroup 和挂载都要自行实现，等于手写一个迷你 [containerd](https://containerd.io/)。

**[Apptainer](https://apptainer.org/)**。无守护进程、单文件运行，使用自己的镜像格式约定（sif）。虽然我之前没有接触过它，但它的形态很符合我的预期，起初我很倾向于这个方案。不过 systemd 方案确定之后，这个选项就放弃了：它仍要在目标环境安装一个特权组件，并使用自己的 sif 镜像格式，而 systemd 方案不需要携带任何额外组件。

**[systemd-nspawn](https://www.freedesktop.org/software/systemd/man/latest/systemd-nspawn.html)**。systemd 自带的轻量容器，提供 PID 和 IPC 命名空间能力。但不少发行版上它位于单独的 systemd-container 软件包里，离线环境仍需要按发行版各备一份宿主包。

那么是否存在一种**无需额外携带任何容器运行时**的方案呢？有的兄弟，有的。

宿主机上唯一「肯定有」的服务管理器就是 [systemd](https://systemd.io/) 自己，而 systemd 早就内置了容器化的大部分原语——根文件系统切换、挂载管理、cgroup 生命周期、进程守护与自动重启、journald 日志。缺的只是将容器打包的内容作为 rootfs 提供给 systemd 启动，可以制作一个安装包来处理这个问题。

## 2. 自解压安装包

安装包是一个可执行的单文件 `.run`，由两部分内容组成：

- shell 自举脚本：打包时写入的版本、架构、内容物起始行号、内容物 SHA-256 checksum；
- gzip 压缩的 tar 内容物：里面是 rootfs 和真正的安装脚本，以字面二进制形式直接拼接在 `.run` 文件的尾部；

**自解压过程**：执行安装时通过 `tail -n +<起始行号> "$0"` 从脚本自身读出后半段，校验通过后解包。这是自解压文件的经典做法，不需要第三方打包工具。一些极简系统上甚至连 `tar` 都没有，所以这里会回退到 Python 3 标准库 `tarfile` 解包。

```sh
read_payload() {
    tail -n "+$payload_line" -- "$0"
}

verify_payload() {
    checksum=$(sha256sum)
    if [ "${checksum%% *}" != "$payload_sha256" ]; then
        return 1
    fi
}

read_payload > "$payload"
verify_payload < "$payload"

if command -v tar >/dev/null 2>&1; then
    tar -xzf "$payload"
else
    python3 -c '
import sys
import tarfile

with tarfile.open(fileobj=sys.stdin.buffer, mode="r|gz") as bundle:
    bundle.extractall(...)
' < "$payload"
fi

rm -f -- "$payload"
```

**从镜像中获取 rootfs**：为了避免依赖客户环境中并不存在的容器运行时，这一步是在开发构建阶段提前处理好的。镜像本身是 OCI 格式，先使用 `docker create` 创建容器但并不运行，然后使用 [`docker export`](https://docs.docker.com/reference/cli/docker/container/export/) 导出容器文件系统，导出的内容是被拍平的普通目录树。

```sh
container=$(docker create --platform "linux/$arch" "$image_id")
docker export --output "$work/payload/rootfs.tar" "$container"
```

```mermaid
flowchart TD
    IMG["容器镜像"] -->|导出文件系统| ROOTFS["rootfs tar<br/>拍平多层结构"]
    ROOTFS --> PAYLOAD["rootfs + 安装脚本"]
    HDR["自举脚本<br/>注入版本/架构/行号/校验和"] --> RUN[".run 自解压单文件"]
    PAYLOAD --> RUN
    RUN -->|tail 读出内容物| HOST["目标宿主<br/>systemd + Python 3 + 核心工具"]
```

## 3. 用 systemd unit 启动 rootfs 容器

unit 文件的核心内容如下：

```ini
[Service]
Type=exec
User=myapp
Group=myapp
RootDirectory=/opt/myapp/releases/<version>/rootfs
WorkingDirectory=/app
MountAPIVFS=yes
BindReadOnlyPaths=/opt/myapp/config/config.yaml:/app/config.yaml
BindPaths=/opt/myapp/state/db:/app/db
BindPaths=/opt/myapp/state/logs:/app/logs
TemporaryFileSystem=/tmp:mode=1777
NoNewPrivileges=yes
UMask=0077
Environment=HOME=/app/home
ExecStart=/usr/bin/python3 /app/server.py
Restart=on-failure
```

其中的一些关键配置项（参考 [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)）：

- `RootDirectory=`：指定服务进程启动后的 rootfs，让服务进程拥有独立的文件系统视图——应用以为自己独占一台机器，它的 `/usr`、`/lib` 全部来自交付物，与宿主隔离。
- `MountAPIVFS=yes`：在新根下挂载 `/proc`、`/sys`、`/dev` 等 API 文件系统。容器运行时默认自动完成这步。
- `BindPaths=` / `BindReadOnlyPaths=`：把宿主目录绑定挂载进根文件系统。
- `TemporaryFileSystem=/tmp`：给服务一个私有的 tmpfs `/tmp`，不依赖也不污染宿主 `/tmp`。
- `NoNewPrivileges=`：进程树内任何 `exec` 都无法再获得新特权（`setuid`、`setgid`、文件能力均失效），已有权限不受影响。
- `UMask=0077`：新建文件按`请求权限 & ~umask` 计算，组和其他人无任何权限——文件通常是 `600`、目录 `700`。
- `User=` / `Group=`：服务以专用系统账号运行——账号由安装时创建（系统号段、nologin shell、不拥有本服务以外的资源），进程权限因此收敛到该账号名下。
- `Environment=`：指定服务进程运行时的环境变量；
- `Restart=on-failure`：崩溃自愈；配合 journald，日志、资源管控、cgroup 清理全部交给 systemd。

整个方案没有引入任何容器运行时——systemd 本身就是运行时。

### 3.1 宿主与容器的 UID/GID 对齐

应用以专用系统账号运行，但它创建/写入的文件（数据库、日志）落在挂载进来的宿主目录里，这些文件的属主必须正确。

Linux 的访问控制只比较数字形式的 UID 和 GID，用户名只是 `/etc/passwd` 里按数字索引的注解，本身不参与权限判断。文件的属主不对时，会出现这几种情况：

- 文件写入磁盘时：如果这个数字在宿主机的用户库里没有对应条目，用 `ls` 查看就只能看到一串没有用户名的数字；如果这个数恰好对应已有的另一个账号，文件就归那个账号所有，服务写出的密钥、数据库也就对那个账号可见了。

- 进程运行并查询身份时：如果进程的数字 UID 在 rootfs 的用户库里没有条目，[`getpwuid`](https://man7.org/linux/man-pages/man3/getpwuid.3.html) 查不到记录，ssh 这类组件会直接以 `No user exists for uid` 为由拒绝启动，日志里也只能把这串数字当作用户名来记录。

- 进程读写文件时：如果文件的属主或权限位与运行身份不匹配，系统会直接返回 EACCES 权限错误。这一类问题与用户库无关，它由安装时的 `chown root:$gid` 和 `g+rX` 权限收敛来处理。

tar 解包默认保留归档里的数字 UID/GID，同一个数字在宿主上可能属于别人。因此在安装服务时要做一次身份对齐：解包后，通过 `chroot` 进入 rootfs，再用镜像自带的 `useradd` 创建与宿主同名、同 UID/GID 的组和用户，并使用 `chown` / `chmod` 收敛应用目录的属主与权限。

```sh
# $uid/$gid 来自宿主上已建好的同名系统账号（useradd --system）
# chroot 内的 useradd 是 rootfs 镜像自带的，路径是 chroot 之后的绝对路径
chroot "$rootfs" /usr/sbin/groupadd --gid "$gid" "$group"
chroot "$rootfs" /usr/sbin/useradd --no-create-home \
    --uid "$uid" --gid "$gid" --home-dir /app/home --shell /usr/sbin/nologin "$user"

# 代码归 root 所有，服务组只读：运行账号能读能执行就够了
chown -hR root:"$gid" "$rootfs/app"
chmod -R g+rX,go-w "$rootfs/app"
```

## 4. 与 docker 容器的差异

与 docker 容器相比，以这种方式运行的服务有这些差别：

- **镜像与分层**：docker 镜像按分层存储和分发，多个镜像可以复用相同的基础层；这里的发布物是拍平的完整 rootfs 目录，每次升级都是整个目录替换。

- **网络**：docker 默认给容器独立的网络命名空间，通过端口映射把服务暴露到宿主；这里的服务直接共享宿主的网络命名空间，没有端口映射这一层，需要靠默认绑定回环地址和安装时的端口探测来避免冲突。

- **用户命名空间**：docker 可以使用 [user namespace](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) 在容器内外做 UID 映射，容器内的 root 可以映射为宿主的普通用户；这里没有这层映射，服务在容器内外以同一个数字 UID 运行，隔离依靠 `RootDirectory=` 提供的独立文件系统视图、专用系统账号，以及 `NoNewPrivileges=`、`UMask=` 这些单元配置。

- **安全默认值**：docker 默认给容器加载一套 [seccomp](https://man7.org/linux/man-pages/man2/seccomp.2.html) 和 [AppArmor](https://apparmor.net/) 配置，限制容器内进程的系统调用和资源访问；这里默认没有这两层保护。

它适合离线交付、目标环境没有容器运行时的场景。如果以后需要更强的隔离，systemd 自带的 systemd-nspawn 可以提供独立的 PID 和 IPC 命名空间。

## 5. 参考

- [zipapp — Python 文档](https://docs.python.org/zh-cn/3/library/zipapp.html) —— 标准库 zipapp 模块，把 Python 程序打包为可执行归档。
- [Podman](https://podman.io/) —— 无守护进程的容器引擎，命令行与 docker 兼容。
- [runc](https://github.com/opencontainers/runc) / [crun](https://github.com/containers/crun) / [youki](https://github.com/youki-dev/youki) —— 三种 OCI 容器运行时。
- [Open Containers Initiative](https://opencontainers.org/) —— OCI 规范主页，定义镜像格式与容器运行时标准。
- [containerd](https://containerd.io/) —— 容器守护进程，管理镜像分发与容器生命周期。
- [Apptainer](https://apptainer.org/) —— 面向高性能计算场景的用户态容器，使用 sif 镜像格式。
- [systemd-nspawn(1)](https://www.freedesktop.org/software/systemd/man/latest/systemd-nspawn.html) —— systemd 自带轻量容器的手册页。
- [systemd](https://systemd.io/) —— systemd 项目主页。
- [docker export](https://docs.docker.com/reference/cli/docker/container/export/) —— Docker 官方文档，导出容器文件系统的命令。
- [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) —— systemd 单元指令手册，`RootDirectory=`、`NoNewPrivileges=` 等指令的定义。
- [getpwuid(3)](https://man7.org/linux/man-pages/man3/getpwuid.3.html) —— 按 UID 查询用户条目的 C 库函数手册页。
- [user_namespaces(7)](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) —— Linux 用户命名空间的手册页。
- [seccomp(2)](https://man7.org/linux/man-pages/man2/seccomp.2.html) —— Linux seccomp 系统调用的手册页。
- [AppArmor](https://apparmor.net/) —— AppArmor 项目主页。
