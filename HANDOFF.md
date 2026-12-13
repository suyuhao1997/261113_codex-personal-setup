# 个人技能与 MCP 迁移手册

更新日期：2026-12-14（北京时间）。仓库：`suyuhao1997/261113_codex-personal-setup`，私有仓库。

## 1. 备份包含什么

- `AGENTS.md` 是当前全局规则的直接阅读副本；压缩包内 `instructions/AGENTS.md` 为恢复脚本使用的同一版本。
- `skills/` 收录 11 个当前个人技能，包括 `prism-plot` 与 `scientific-illustrator-agent`；已卸载的 `cell_su7`、`cell_no_ai` 不收录。
- `mcp/` 收录 Illustrator、WPS、Prism 本地代码；Zotero 由恢复脚本按固定版本安装。Consensus 为远端 MCP，只有 URL 配置，授权需在目标客户端重新完成。
- `config/mcp.template.json` 提供 Zotero、Illustrator、WPS、Prism、Consensus 的脱敏启动示例。`manifest.json` 和 `checksums.json` 说明范围与校验值。
- 不包含 Codex 自带技能、应用托管插件与插件缓存；不包含密钥、登录信息、OAuth 令牌、虚拟环境、node_modules 或 Prism 运行结果。

## 2. 在另一台 Codex Windows 电脑恢复

1. 登录有权限的 GitHub 账号，下载 ZIP 和对应的 `.sha256.txt`，核对哈希后解压。
2. 安装 Codex、Python 3.11+、Node.js 22+，以及需要的 Zotero、Illustrator、WPS、Prism 本机软件。
3. 在解压目录运行 `py -3.13 restore_windows.py --check`；通过后运行 `py -3.13 restore_windows.py --restore-agents`。恢复脚本会备份已有全局规则和配置；同名技能默认跳过，确需替换时用 `--overwrite-skills`。
4. 核对新电脑 Prism 安装路径和 `mcp_servers.prism.env.PRISM_EXE`。重启 Codex；重新授权 Consensus、Zotero 等账号；分别进行只读连通测试。

## 3. 在豆包或其他客户端使用

仓库地址本身只是位置。私有仓库必须有 GitHub 访问授权；没有授权时，先下载 ZIP，再上传到目标客户端允许读取的位置。目标客户端还必须支持自定义技能或 MCP；仅粘贴 URL 不会自动安装。

豆包工作应使用工作模式与“本地电脑”；对话模式无法安装 Skill。官方安装指南说明豆包工作可以复制用户 Skills，但目标配置目录仍需在本机确认：<https://docs.volcengine.com/docs/agent-toolkit/agent-auto-install-guide?lang=zh>。先让豆包读取本手册和 `manifest.json`，确认实际加载目录、已有同名技能和覆盖范围，再从 ZIP 的 `skills/` 安装个人技能并在新任务验证。

如果豆包提供自定义指令，可把根目录 `AGENTS.md` 的适用规则复制进去。它不会自动遵循 Codex 的 `AGENTS.md` 约定。如果豆包提供本地 MCP 标准输入输出配置，可参考 `config/mcp.template.json`，将 `${USERPROFILE}` 换成本机路径并安装对应依赖；远端 Consensus MCP 需按豆包支持的远端 MCP/OAuth 流程重新授权。各客户端的配置格式和可用工具可能不同，不能直接把 Codex 的 `config.toml` 当成豆包配置导入。Prism、WPS、Illustrator 的本地 MCP 依赖 Windows 桌面软件。

## 4. 下次同步的固定流程

1. 从当前电脑读取最新 `~/.codex/AGENTS.md`，同时更新仓库根目录 `AGENTS.md` 和 ZIP 内 `instructions/AGENTS.md`，检查两份内容一致。
2. 重新盘点当前个人技能和非 Codex 自带 MCP；移除已卸载项，更新源码、依赖锁文件、脱敏配置模板及 `manifest.json`。排除 `.system`、应用插件缓存、虚拟环境、运行结果和凭据。
3. 更新本手册和 README，重新生成 `checksums.json`、ZIP 与 ZIP 的 SHA-256 文件。
4. 执行 `restore_windows.py --check`，检查压缩包名单及敏感信息，再提交到此仓库。恢复到新客户端时也应写入当前 `AGENTS.md`；若目标客户端不识别该文件，将规则转为其自定义指令。

本快照只在备份电脑完成完整性检查；另一台电脑和豆包的实际兼容性需要在目标环境验证。
