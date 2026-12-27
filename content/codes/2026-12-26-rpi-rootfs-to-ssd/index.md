---
title: "树莓派从 microSD 迁移到 SSD"
url: "/codes/rpi-rootfs-to-ssd/"
date: 2026-12-27T16:40:27+08:00
isCJKLanguage: true
draft: false
tags: ["raspberry-pi", "ssd", "microsd", "arch-linux-arm", "fio"]
cover:
    image: "asserts/cover.svg"
    alt: "从 microSD 卡迁移系统到 SATA SSD 示意图"
    relative: true
---

我手头有三台闲置的树莓派 4，运行 Arch Linux ARM，系统原本装在 microSD 卡上。计划将它们接入[已有的 3 节点 homelab k8s 集群](/codes/deploy-k8s-on-pve/)，作为 amd64 与 arm64 混合架构 k8s 集群的练手环境。但 k8s 节点的镜像解包与日志写入会带来大量随机 I/O，SD 卡在这类负载下延迟较高且有擦写寿命限制。因此在正式加入集群前，我先给每台机器外接了 SATA SSD，把根文件系统迁移到了 SSD，并用 [`fio`](https://fio.readthedocs.io/en/latest/fio_doc.html) 对比了迁移前后的读写性能。

三台树莓派和三块 SSD 目前的「机柜」形态如下（一个普通的鞋盒）：

![三台树莓派连接三块 SSD 的鞋盒机柜](asserts/rpi-ssd-shoebox.webp#center)

## 1. 系统引导方式

将系统放到 SSD 上有两种做法：

- **纯 SSD 启动**：在 SSD 上建 FAT32 引导分区和 ext4 根分区，修改 [`BOOT_ORDER`](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/eeprom-bootloader.adoc) 从 USB 启动，SD 卡可拔掉；该方案要求硬盘盒在 bootloader 阶段能被识别，部分 USB-SATA 桥接芯片冷启动枚举慢会导致引导失败。
- **SD 卡仅留引导分区**：把根文件系统复制到 SSD，将 [`root=`](https://docs.kernel.org/admin-guide/kernel-parameters.html) 指向 SSD 分区，内核仍从 SD 卡加载。

我选第二种：它不改 EEPROM、不依赖 USB 引导兼容性，`/boot` 挂载来源不变所以内核升级写入路径无需调整；SD 卡原根分区保留不动，回滚只需恢复 `cmdline.txt` 里的 `root=`。SD 卡留在机器里，仅在开机引导时读取一次。

## 2. 迁移步骤

以下在一台树莓派本机执行，假设 SSD 为 `/dev/sda`（执行前先 `lsblk` 核对盘符）。分区与格式化会清空 SSD 上的全部数据。

### 2.1 SSD 分区格式化与文件同步

安装 `parted` 后，在 `/dev/sda` 上新建 GPT 分区表和一个占满整盘的 ext4 分区，并获取新根分区的 UUID 供后续使用：

```bash
sudo pacman -Sy --needed parted

sudo parted -s /dev/sda mklabel gpt mkpart primary ext4 1MiB 100%
sudo mkfs.ext4 -L pi-root /dev/sda1

ROOT_UUID=$(sudo blkid -s UUID -o value /dev/sda1)
```

将 SSD 分区挂载到临时目录，用 `rsync` 把当前根文件系统同步过去：

```bash
sudo mkdir -p /mnt/ssd-root
sudo mount /dev/sda1 /mnt/ssd-root

sudo rsync -axHAX --numeric-ids / /mnt/ssd-root/
sync
```

rsync 参数说明：

- `-a`（归档模式）：保留权限、属主、时间戳、符号链接等属性并递归复制。
- `-x`（不跨文件系统边界）：遇到 `/boot`、`/dev`、`/proc`、`/sys`、`/run` 等独立挂载点时只保留空挂载点目录，不复制其内容。因此 SD 卡的引导分区内容不会被混入 SSD 根目录，虚拟文件系统也不会被复制。
- `-H`、`-A`、`-X`：分别保留硬链接关系、ACL 与扩展属性。
- `--numeric-ids`：按数字 UID/GID 复制属主，避免两侧用户或组名称解析差异。

### 2.2 配置 `fstab` 与 `cmdline.txt`

接下来修改两处配置：

- SSD 内的 `/etc/fstab`（挂载路径 `/mnt/ssd-root/etc/fstab`）；
- SD 卡上的 `/boot/cmdline.txt`。

调整 `/mnt/ssd-root/etc/fstab`，使根目录位于 SSD、`/boot` 位于 SD 卡：

```text
# SD 卡 boot 分区（UUID 避免设备名漂移）
UUID=<SD卡引导分区UUID>  /boot  vfat  defaults  0  0

# SSD 根分区；noatime 减少访问时间戳写入
UUID=<SSD根分区UUID>        /      ext4  defaults,noatime  0  1
```

修改 `/boot/cmdline.txt` 使内核引导时从 SSD 挂载根目录，修改前先备份原文件供回滚：

```bash
sudo cp /boot/cmdline.txt /boot/cmdline.txt.bak-sd
```

修改后的 `cmdline.txt`（`<SSD根分区UUID>` 替换为实际值）：

```text
# rootwait：保留此参数，内核等待根设备就绪再挂载，避免 panic
root=UUID=<SSD根分区UUID> rw rootwait console=serial0,115200 console=tty1 fsck.repair=yes
```

### 2.3 重启验证与回滚

同步完成后卸载临时挂载点并重启：

```bash
sudo umount /mnt/ssd-root
sync
sudo reboot
```

重启后用 `findmnt` 检查挂载状态，确认：

- `/` 挂载在 `/dev/sda1`，且挂载选项包含 `noatime`；
- `/boot` 仍挂载在 `/dev/mmcblk0p1`；
- `mmcblk0p2` 处于未挂载状态。

若新系统验证异常需要回滚：SD 卡上的 `mmcblk0p2` 原根分区在迁移中未做任何写入，回滚只需恢复引导参数指向它：

- 系统能正常 SSH 登录时，在节点上恢复备份文件并重启：

  ```bash
  sudo cp /boot/cmdline.txt.bak-sd /boot/cmdline.txt
  sudo reboot
  ```

- 若因 SSD 掉盘等原因无法进入系统，将 SD 卡取出通过读卡器插到电脑上，挂载第一个 FAT32 分区，用其中的 `cmdline.txt.bak-sd` 覆盖 `cmdline.txt`，再插回树莓派开机即可。

## 3. `cmdline.txt` 与 `fstab` 挂载根分区的流程与区别

`fstab` 位于根分区内，为什么不读 `fstab` 也能挂载根目录，而不形成循环依赖？因为首次挂载和读取 `fstab` 分属两个阶段：

1. **内核挂载 `/`**：内核按 `root=` 参数直接挂载根分区。`rootwait` 让它等到 USB 硬盘盒等存储设备枚举完成再挂载，这一步不读 `fstab`。
2. **systemd 处理其余挂载**：根目录挂上后，内核启动 `/sbin/init`（systemd），由它读取根分区里的 `/etc/fstab` 去挂 `/boot` 等分区，并由 [`systemd-remount-fs.service`](https://www.freedesktop.org/software/systemd/man/latest/systemd-remount-fs.service.html) 对 `/` 执行 remount，应用 `noatime` 这类额外选项。

所以 `cmdline.txt` 的 `root=` 决定首次挂载的根分区，`fstab` 中是否列出 `/` 只影响后续 remount。

## 4. fio 性能对比

```bash
sudo pacman -Sy --needed fio # 安装 fio
```

下面脚本依次执行顺序写、顺序读、4K 随机读、4K 随机写四项测试，每项测 `iodepth=1` 和 `iodepth=32` 两种队列深度，直接在终端输出结果：

```bash
dir=$1
file="$dir/fio-bench-test"

# 先完整写满 512MiB 测试文件，避免后续读测试读到未写入区域
fio --name=prefill --filename="$file" --size=512M --rw=write --bs=1M \
    --ioengine=libaio --direct=1 --numjobs=1

for rw in write read randread randwrite; do
    if [[ $rw == rand* ]]; then bs=4k; else bs=1M; fi
    for qd in 1 32; do
        echo "===== rw=$rw iodepth=$qd ====="
        fio --name="$rw-qd$qd" --filename="$file" --size=512M --rw="$rw" --bs="$bs" \
            --ioengine=libaio --direct=1 --numjobs=1 --iodepth="$qd" --runtime=15 --time_based=1
    done
done

rm -f "$file"
```

测试在挂载点内创建文件进行，避免直接读写裸盘破坏数据。将脚本保存为 `bench.sh` 后分别运行：

- **SSD**：在根目录 `/` 下创建测试文件，执行 `sudo bash bench.sh /`；
- **SD 卡**：将闲置原根分区 `/dev/mmcblk0p2` 临时挂载到 `/mnt/sd-bench`，在该目录下创建测试文件并执行 `sudo bash bench.sh /mnt/sd-bench`（测后 `umount`）。

参数说明：

- `--direct=1`：绕过内核页缓存，直接读写存储介质。
- `--ioengine`：指定 I/O 引擎；`libaio` 为异步引擎，同步引擎 `psync` 会阻塞等待单次 I/O 完成。
- `--iodepth`：指定队列深度（单任务最大在途请求数），需配合异步引擎才能形成并发。
- `--runtime`：每组测试运行的时长（秒）。
- `--time_based`：设为 `1` 时按指定时间运行并统计均值，不限制完成的数据量。
- `--bs`：单次 I/O 块大小，顺序测试用 `1M`，随机测试用 `4k`。

### 4.1 测试结果

SD 卡与 SSD 按同一流程跑完上述 16 组测试，下表每格两行的含义及终端输出对应关系：

- **第一行（吞吐）**：带宽或 IOPS，对应终端输出的 `BW` / `IOPS`；
- **第二行（平均完成延迟）**：[`clat`](https://fio.readthedocs.io/en/latest/fio_doc.html)（completion latency），对应终端输出的 `clat avg`，指 I/O 从提交到完成所经历的耗时，包含排队等待时间。

| 测试项 | `iodepth` | SD 卡 | SSD | 吞吐倍数（SSD / SD） |
|---|---:|---:|---:|---:|
| 顺序写（1MiB） | 1 | 16.48 MiB/s<br>28.55 ms | 184.83 MiB/s<br>2.83 ms | 11.2 倍 |
| 顺序写（1MiB） | 32 | 23.66 MiB/s<br>1238.55 ms | 292.77 MiB/s<br>105.84 ms | 12.4 倍 |
| 顺序读（1MiB） | 1 | 39.48 MiB/s<br>23.37 ms | 281.54 MiB/s<br>2.74 ms | 7.1 倍 |
| 顺序读（1MiB） | 32 | 43.56 MiB/s<br>694.86 ms | 373.90 MiB/s<br>82.77 ms | 8.6 倍 |
| 4K 随机读 | 1 | 1,869 IOPS<br>0.48 ms | 4,849 IOPS<br>0.14 ms | 2.6 倍 |
| 4K 随机读 | 32 | 2,177 IOPS<br>14.24 ms | 20,080 IOPS<br>1.55 ms | 9.2 倍 |
| 4K 随机写 | 1 | 575 IOPS<br>1.67 ms | 5,292 IOPS<br>0.12 ms | 9.2 倍 |
| 4K 随机写 | 32 | 337 IOPS<br>94.89 ms | 27,975 IOPS<br>1.11 ms | 83.1 倍 |

![SD 卡与 SSD 在不同队列深度下的 fio 吞吐对比](asserts/fio-benchmark.svg#center)

队列深度对两种介质的作用方向相反：

- **SSD 受益于队列深度**：`iodepth` 升到 32 后四项吞吐全面提升，随机项吞吐放大 4 倍以上而平均延迟仍保持在约 1.1–1.6 ms，说明 SSD 能通过并发队列消化在途请求。
- **SD 卡难以利用队列深度**：`iodepth` 升到 32 后带宽只有小幅波动甚至下降，但延迟成倍上涨（如顺序写 `clat` 从约 29 ms 升至约 1239 ms）。SD 卡协议与主控以串行命令方式处理请求，主机端多出的在途请求无法并行执行，只能在队列里等待并计入 `clat`。

4K 随机读写的差距因读写类型而异：

- **4K 随机写 SSD 大幅领先**：`iodepth=32` 下吞吐约为 SD 卡的 83 倍（约 27,975 vs 337 IOPS）且平均延迟仅约 1.1 ms；即便对比 SD 卡最好的单流成绩（约 575 IOPS）仍领先近 50 倍。SD 卡在并发下吞吐下滑、排队延迟升至约 95 ms，这也是多任务随机写场景容易卡顿的主因。
- **4K 随机读差距随并发拉开**：`iodepth=1` 时差距约 2.6 倍，此时主要受主控单次命令固定开销限制（SD 卡单流读延迟约 0.48 ms）；`iodepth=32` 后 SSD 能并发处理读请求而 SD 卡仍串行执行，差距扩大到约 9.2 倍。

品牌标称速度与协议链路的预期对照：N550S 256GB 裸盘官方标称读 550 MB/s、写 450 MB/s，对应直连主板 SATA III（6 Gbps）的指标；装进 WH12S 硬盘盒后走 USB 5 Gbps 链路（sysfs 协商速率为 `5000Mbps`），扣除编码与 USB 协议开销后文件系统层面的实际上限约为 400–430 MB/s。对照这一上限，读写表现如下：

- **顺序读达到链路上限预期**：`iodepth=32` 下实测约 392 MB/s（373.90 MiB/s），已接近上述 400–430 MB/s 的实际上限，读性能基本发挥出了这条链路的带宽能力。
- **顺序写未跑满链路带宽**：实测 292.77 MiB/s（约 307 MB/s），与上述 USB 链路约 400–430 MB/s 的上限仍有约 100 MB/s 的差距，尚未跑满这条链路的传输能力，但已触及硬盘盒或硬盘本身的写入瓶颈。

### 4.2 测试注意事项

以下两点直接影响测试结果的有效性，其中第一条是本次实际遇到的偏差：

- **`time_based` 未写满文件会导致读测试读到“空数据”而虚高**：`--time_based=1` 到时即停止写入，不保证写满 `--size`。早期测试给 SD 卡设 `size=1G` 限时写 15 秒，按约 20 MiB/s 写速实际只写了约 300 MB；后续读测试读到剩余未写入区域时内核直接返回全零数据而不访问闪存，曾把平均读速推高至虚高的约 136 MiB/s，超出该卡 DDR50 总线约 50 MB/s 的物理上限。因此应先不带 `time_based` 完整预写测试文件（如上方脚本），或全程不使用 `time_based`。
- **使用 `dd` 交叉核对异常带宽**：若测得超出物理上限的异常读速，可用 `dd if=<测试文件> of=/dev/null bs=4M iflag=direct` 独立读取验证，排查缓存或未写入区域的影响。

## 参考资料

- [Linux kernel parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) —— Linux 内核官方文档，定义了 `root=`、`rootwait` 等启动参数的行为。
- [Raspberry Pi EEPROM bootloader configuration](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/eeprom-bootloader.adoc) —— 树莓派官方文档仓库中的 bootloader 配置说明，包含 `BOOT_ORDER` 字段与启动优先级规则。
- [USB Mass Storage Boot](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/boot-msd.adoc) —— 树莓派官方文档中关于 USB 大容量存储启动的说明，解释 USB 启动对 `BOOT_ORDER` 配置的依赖及外接硬盘供电注意事项。
- [EEPROM Boot Flow](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/bootflow-eeprom.adoc) —— 树莓派官方文档中带 EEPROM 机型的启动流程图说明，描述 bootloader 按 `BOOT_ORDER` 依次尝试启动介质的循环逻辑。
- [rpi-eeprom 官方仓库](https://github.com/raspberrypi/rpi-eeprom) —— 树莓派官方 EEPROM 刷写工具仓库，README 说明 `rpi-eeprom-config` 提取和修改 `bootconf.txt` 配置块及 `rpi-eeprom-update` 重启刷写的方法。
- [fio Documentation](https://fio.readthedocs.io/en/latest/fio_doc.html) —— fio 官方文档，说明 `direct`、`ioengine`、`iodepth`、`time_based`、`clat_ns` 等测试参数的含义。
- [fstab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/fstab.5.html) —— Linux `fstab` 文件格式的 man 手册，说明各字段含义及 `noatime` 等挂载选项的行为。
- [systemd-remount-fs.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-remount-fs.service.html) —— systemd 官方手册，说明该早期启动服务如何把 `fstab` 中的挂载选项应用到内核已预先挂载的根目录（`/`）与 `/usr` 上。
