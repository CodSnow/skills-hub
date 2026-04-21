---
name: remote-pve-troubleshooter
description: "提供通过 expect 脚本远程排查和配置 PVE (Proxmox VE) 及 Ubuntu/Linux 宿主机的指南和模板，涵盖虚拟机管理、LVM存储扩展、显卡直通、网络桥接修复等高级操作。"
---

# 远程 PVE 与 Linux 排障助手

本技能提供了一套系统化的方法，用于通过自动化的 `expect` 脚本经由 SSH 对远程 Proxmox VE (PVE) 和 Ubuntu/Linux 机器进行诊断、故障排查和修复。

## 核心方法论

在没有交互式终端直接访问权限的情况下诊断远程机器时，**务必将诊断命令封装在非交互式的 `expect` 脚本中**。这可以防止代理（Agent）因密码提示或 SSH 主机密钥验证而卡死。

1. **编写脚本**：在本地创建 `expect` 脚本。
2. **执行**：运行 `chmod +x` 并执行该脚本。
3. **分析**：阅读输出日志并确定下一步的修复方案。
4. **迭代**：针对修复操作编写新的脚本。

## 1. 使用 Expect 脚本

每个远程操作都应参考 `scripts/remote_ssh_exec.exp.template` 进行模板化。

**模板的核心特性：**
- 使用 `-o StrictHostKeyChecking=no` 绕过指纹确认提示。
- 通过 `exp_continue` 自动处理 `password:` 提示。
- 在每个 `send` 命令后使用 `expect "root@*"`（或适当的提示符匹配）以确保前一个命令执行完毕后再执行下一个。

## 2. 常见排障工作流

### A. 虚拟机启动失败 (PVE)

如果虚拟机无法启动（例如 `qm start 101` 失败或显示 `io-error`），请检查以下几个方面：

1. **存储池耗尽 (io-error)**：
   - 在宿主机上运行 `lvs` 和 `vgs`，检查精简池（如 `pve/data`）。
   - 如果 `Data%` 达到 100%，所有依赖该池的虚拟机都会冻结。
   - **修复**：删除未使用的磁盘（`qm set <VMID> --delete unused0` 或 `lvremove`）或删除废弃的模板/虚拟机。

2. **LVM 名称冲突**：
   - 如果 `vgs` 警告存在重复的 VG 名称（例如，插入了另一块带有 `pve` 卷组的磁盘），PVE 将无法激活逻辑卷。
   - **修复**：使用 `vgrename <UUID> <新名称>` 重命名冲突的 VG。如果损坏的 VG 丢失了物理卷，可能需要先运行 `vgreduce --removemissing <VG> --force` 才能重命名。
   - 运行 `vgchange -ay` 激活修复后的 VG。

3. **ISO 镜像缺失**：
   - 检查 `qm config <VMID>`。如果 CD-ROM 指向一个不存在的 ISO，虚拟机将无法启动。
   - **修复**：`qm set <VMID> --delete ide2`（将 `ide2` 替换为实际的驱动器名）。

4. **显示/引导卡死 (黑屏)**：
   - 针对 Windows 虚拟机卡在引导阶段：
     - 将 VGA 设置为 `qxl`：`qm set <VMID> --vga qxl`
     - 将 CPU 设置为 `host`：`qm set <VMID> --cpu host`
     - 将磁盘 AIO 设置为 `threads`（解决部分 `io_uring` 相关的 bug）：`qm set <VMID> --ide0 local-lvm:vm-101-disk-0,aio=threads`

### B. 存储与分区扩展 (Linux)

如果 Linux 宿主机空间不足，但物理磁盘还有容量：

1. **检查布局**：运行 `lsblk` 和 `df -h`。
2. **修复 GPT 表**：如果未分配的空间在当前 GPT 表之外，运行 `sgdisk -e /dev/sda`。
3. **扩展分区**：使用 `growpart /dev/sda 3`（需要安装 `cloud-guest-utils` 软件包）。
4. **调整文件系统大小**：运行 `resize2fs /dev/sda3`（适用于 ext4）或 `xfs_growfs`（适用于 xfs）。

### C. 网络与网桥配置 (PVE)

如果虚拟机无法连接网络：

1. **检查宿主机接口**：`ip -br link show`
2. **检查网桥配置**：`cat /etc/network/interfaces`
3. **创建/更新网桥**：
   - 追加配置到 `/etc/network/interfaces`（例如：`auto vmbr1`, `iface vmbr1 inet manual`, `bridge-ports enp3s0`）。
   - 应用更改：`ifreload -a`（PVE 推荐）或 `ifup vmbr1`。

### D. 系统精简 (制作模板前)

在将机器转换为模板之前：
- `apt-get clean && apt-get autoclean`
- `find /var/log -type f -name "*.gz" -delete`
- `truncate -s 0 /var/log/*.log /var/log/syslog`
- `rm -rf /tmp/* /var/tmp/*`
- **关键操作**：清除 Machine ID，以便克隆的机器通过 DHCP 获取不同的 IP：
  - `truncate -s 0 /etc/machine-id`
  - `rm -f /var/lib/dbus/machine-id && ln -s /etc/machine-id /var/lib/dbus/machine-id`
