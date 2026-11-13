> 完整快照保存在 `261113_codex-personal-setup.zip`。下载该文件并解压，进入解压后的 `261113_codex-personal-setup` 文件夹，再运行下面的恢复命令。ZIP内包含430个文件，含技能、MCP、清单和恢复脚本。
>
> ZIP SHA-256为 `49bb10d4829624d46dff195d1772bb3a61e95382f9c208c7c1adcf506a21fbb7`。
# 261113 Codex personal setup

2026年11月13日备份，时区 Asia/Shanghai，所有者 SYH。

## 备份内容

- `skills/` 保存11个用户目录技能，包括个人PPT风格、图片转可编辑PPT、cell_su7、cell_no_ai及生物数据库技能的完整可用文件。
- `instructions/AGENTS.md` 保存个人全局规则。
- `mcp/` 保存Illustrator和WPS的本地修订版、依赖锁文件及来源记录。Zotero记录固定安装版本1.0.2。
- `config/` 保存脱敏启动配置、插件开关、缓存插件清单及部分偏好。
- `manifest.json` 说明备份范围，`checksums.json` 记录每个交付文件的SHA-256。

插件清单中的“cached”只表示本机有缓存。实际已安装、账号可用及目标电脑支持情况，需要在新电脑的插件设置中确认。官方插件通过Codex重新安装和更新，清单不包含其受应用管理的运行时二进制。

## Windows恢复

先安装并登录Codex，安装Python 3.13和Node.js 22或更新的受支持版本。Zotero、WPS及Illustrator分别需要安装相应桌面软件。Zotero需开启允许本机其他应用通信，写入授权在新电脑重新确认。

下载并解压此仓库后，在该目录运行完整Python路径或以下命令。

```powershell
py -3.13 restore_windows.py --check
py -3.13 restore_windows.py --restore-agents
```

脚本会检查文件完整性、安装锁定依赖、复制技能与MCP文件，并自动按新电脑路径生成三个MCP配置。已有同名技能默认跳过，若确需采用备份版本，添加 `--overwrite-skills`，脚本会先保存旧版本。修改配置和全局规则前也会生成本机备份。

若希望恢复备份中的模型及个性偏好，添加 `--apply-preferences`。运行前确认新电脑账号支持该模型。默认保留新电脑的模型选择、登录、批准策略和应用管理配置。`node_repl`及浏览器通信管道由目标电脑的Codex生成。

此脚本为Windows迁移准备。macOS/Linux需要另行适配COM相关MCP和依赖，不能直接获得等同的Illustrator/WPS支持。

## 插件与账号

按 `config/plugin-switches.json` 和 `config/plugin-inventory.json` 在Codex插件界面恢复相应插件。电脑端浏览器扩展需重新启用。GitHub等账号连接、OAuth授权、cell_su7的小描密钥需要在新电脑重新配置。

本仓库排除了 `auth.json`、`secrets/`、API密钥、OAuth令牌、DPAPI密文、聊天数据库、日志、运行缓存及虚拟环境。实际上传前进行凭据模式扫描和文件清单核验。保存的脚本可能包含“读取密钥”的代码及环境变量名称，这些属于工具实现。

## 验收范围

备份端执行文件哈希、配置解析和恢复脚本的只读检查。恢复脚本未在另一台干净Windows电脑端到端实测。恢复后应分别调用Zotero状态及只读检索、Illustrator只读应用检查和WPS连接诊断确认实际可用性。

## 来源与许可证

- cell_su7来自 https://github.com/yrui-cmd/cell_su7 ，cell_no_ai来自 https://github.com/yrui-cmd/cell_no_ai 。
- Illustrator MCP来自 https://github.com/ie3jp/illustrator-mcp-server ，本快照包含本地修订版。
- WPS MCP来自 https://github.com/ELDment/wps-mcp ，本快照保留本地修订及上游许可证。
- Zotero MCP来自 https://github.com/dvdsosa/zotero-native-mcp ，由恢复脚本安装1.0.2。

第三方代码遵循各自上游许可证。本仓库作为个人私有配置备份使用，不将第三方项目统一重新授权。

## 后续更新

此仓库是指定日期的快照。后续备份可另建日期仓库，或在本仓库保留新提交并打日期标签。本次未配置自动备份。