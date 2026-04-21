# Skills Hub

欢迎来到 **Skills Hub**！这是一个集中存放各种针对 Gemini CLI 和类似 AI Agent 环境设计的自定义复用技能（Skills）和工作流的仓库。

仓库中的每一个独立目录代表一个独立的技能包，其中包含了专门的指令 (`SKILL.md`)、脚本以及相关参考资料。

## 可用技能

### 1. 远程 PVE 与 Linux 排障助手 (`remote-pve-troubleshooter`)
- **描述:** 该专门技能用于通过自动化的 `expect` 脚本经由 SSH 对远程 Proxmox VE (PVE) 和 Ubuntu/Linux 机器进行诊断、故障排查和修复。其支持处理 LVM 存储耗尽/冲突、扩容分区、虚拟机状态挂起修复（`io-error`）、显卡直通以及网络桥接配置等高级操作，无需人工交互密码即可自动化执行。
- **源码位置:** `./remote-pve-troubleshooter`
- **技能包:** `./remote-pve-troubleshooter.skill`

## 如何使用

要使用本仓库中的技能：

1. 下载对应文件夹中的 `.skill` 技能包文件。
2. 使用 Gemini CLI 安装：
   ```bash
   gemini skills install <skill-name>.skill --scope user
   ```
3. 在您的交互式 Gemini CLI 会话中，重新加载技能：
   ```text
   /skills reload
   ```

## 贡献
在您创建了新的技能（利用 `node init_skill.cjs` 初始化）后，您可以随时将新的技能目录及其 `.skill` 包推送到这个仓库中，以保持集中管理和复用。
