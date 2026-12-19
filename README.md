# Antigravity 简体中文汉化

给 **Windows / macOS** 桌面端 **Antigravity**（Windows 默认路径 `%LOCALAPPDATA%\Programs\antigravity`，macOS 默认路径 `/Applications/Antigravity.app`，当前适配 **2.42.0**）提供**一键简体中文部署**，免重打包 `app.asar`，一次执行同时完成：

1. **客户端界面简体中文汉化**：覆盖主界面（6,487 条）与主进程菜单/托盘/弹窗（223 条）；
2. **全局简体中文交互规则插件（`zh-cn-language`）**：自动安装到 `~/.gemini/config/plugins/zh-cn-language`（Windows 为 `%USERPROFILE%\.gemini\config\plugins\zh-cn-language`），约束 Agent 的日常回复、`ask_question` 提问卡片、`run_command` 授权摘要（`toolSummary`）与 Artifacts 文档统一使用简体中文。

应用自动更新后重新运行一次脚本即可恢复界面中文。

## 适用环境

- Windows 10 / 11 或 macOS（Apple Silicon / Intel）
- [Node.js](https://nodejs.org/) 18 及以上版本

## 快速开始

1. 克隆仓库或下载 ZIP 并解压到本地目录。
2. 运行一键脚本（同时部署**界面汉化**与**全局简体中文规则插件**）：
   - **Windows**：双击根目录下的 `apply.cmd`（或运行 `node scripts\apply.mjs`）。若 Antigravity 正在运行并锁定了 `app.asar`，`apply.cmd` 会先生成汉化目录、部署好插件并等待你关闭所有窗口，关闭后自动完成切换。
   - **macOS**：双击根目录下的 `apply.command`（或在终端运行 `./apply.command` / `node scripts/apply.mjs`）。
3. 重启 Antigravity 即可看到完整的简体中文体验（全局中文规则插件可在左侧 **自定义（Customizations）** 面板中随时开关）。

## 常用操作

| 操作 | Windows | macOS | 命令行 / `npm` |
| --- | --- | --- | --- |
| 一键部署（界面 + 全局中文规则插件） | `apply.cmd` | `apply.command` | `npm run apply` |
| 仅部署界面汉化（不装规则插件） | — | — | `node scripts/apply.mjs --no-plugin` |
| 检查汉化与插件状态 | `check.cmd` | `check.command` | `npm run check` |
| 还原英文原版（同步移除托管插件） | `restore.cmd` | `restore.command` | `npm run restore` |
| 仅还原英文界面（保留中文规则插件） | — | — | `node scripts/restore.mjs --keep-plugin` |
| 预演构建（不改动安装目录与 `.gemini`） | — | — | `npm run dry-run` |
| 翻译引擎回归测试 | — | — | `npm test` |

- 安装在其他路径时可加 `--install <安装目录>`（macOS 支持传 `.app` 路径，或设置环境变量 `ANTIGRAVITY_DIR`）。
- 自定义 `.gemini` 配置根目录时可加 `--gemini-dir <目录>`（或设置环境变量 `GEMINI_DIR`）。
- 汉化与还原操作均可重复执行。

## 目录结构

```text
antigravity-zh/
├── apply.cmd / check.cmd / restore.cmd              # Windows 一键入口
├── apply.command / check.command / restore.command  # macOS 一键入口
├── scripts/
│   ├── apply.mjs                                    # 解包、主进程替换、注入翻译层、部署插件与切换
│   ├── restore.mjs                                  # 删除解压目录、恢复 app.asar 并移除托管插件
│   └── lib.mjs                                      # 跨平台路径解析、asar 解包、插件管理与状态检测
├── src/
│   ├── hub-i18n.js                                  # 注入 preload.js 的主界面 DOM/菜单/通知翻译层
│   ├── swarm-i18n.js                                # Swarm 侧边协作面板 iframe 翻译层
│   ├── zh-swarm.js                                  # 主进程钩子：仅向 Swarm 面板 iframe 注入翻译层
│   └── zh-guard.js                                  # 版本保护：防止新版更新后误加载旧版解压目录
├── plugins/
│   └── zh-cn-language/                              # 全局简体中文交互规则插件（一键部署到 ~/.gemini/config/plugins/）
│       ├── plugin.json
│       ├── README.md
│       └── rules/AGENTS.md
├── dict/
│   ├── hub.json                                     # 主界面词典（6,487 条）
│   ├── main.json                                    # 主进程替换规则（223 条）
│   ├── swarm.json                                   # Swarm 协作面板词典（243 条）
│   └── glossary.md                                  # 术语统一约定
├── tools/
│   ├── extract-from-ls.mjs                          # 从 language_server 提取最新前端 main.js
│   ├── extract-hub-strings.mjs                      # AST 提取候选界面英文字符串
│   ├── refine-hub-strings.mjs                       # 过滤与对比生成待翻译清单（--missing）
│   ├── add-entries.mjs                              # 合并新词条并按字母序写回 dict/hub.json
│   ├── test-hub-i18n.cjs                            # 模板匹配、富文本与 DOM 隔离回归测试
│   ├── launch-sandbox.ps1 / launch-sandbox.sh       # 使用独立用户目录启动带 CDP 端口的测试实例
│   ├── cdp.mjs / ui.mjs / harvest.js                # CDP 界面抓取与漏翻收集辅助脚本
├── package.json
├── .gitignore / .gitattributes
├── LICENSE
└── README.md
```

## 实现原理

1. **主进程文案**：从原始 `app.asar` 解包到 `app` 目录（Windows 为 `resources\app`，macOS 为 `Contents/Resources/app`），按 [dict/main.json](dict/main.json) 替换应用菜单、托盘、对话框与内置页面文本，并对所有改动文件执行 `node --check` 语法校验。
2. **主界面翻译层**：主界面由 `language_server` 在本地端口 `https://127.0.0.1:<端口>/` 提供，无法直接改磁盘静态资源，因此将 [src/hub-i18n.js](src/hub-i18n.js) 连同内联词典追加到 `dist/preload.js`。页面渲染后仅在显示层替换文本节点、输入框提示、悬停提示、原生右键菜单与系统通知文字，不修改应用数据与消息内容。
3. **全局中文规则插件**：将 [plugins/zh-cn-language](plugins/zh-cn-language) 复制到 `~/.gemini/config/plugins/zh-cn-language` 并写入托管标记，Antigravity 会自动发现并启用其中的 `rules/AGENTS.md`，无需改动 `config.json`。
4. **加载切换**：Electron 优先加载 `app.asar`，因此脚本会将原 `app.asar` 备份至 `tmp/backup/<版本>/app.asar` 并改名为 `app.asar.bak`，使解包目录生效。还原时删除解包目录、把 `app.asar.bak` 改回并清理托管插件即可。

## 应用更新后

Antigravity 自动更新会写回新的 `app.asar` 并覆盖加载优先级，使客户端界面恢复为新版英文（全局中文规则插件位于 `~/.gemini`，不受更新影响）。此时只需：

1. 运行 `check.cmd`（macOS 为 `check.command`）确认新版本状态；
2. 运行 `apply.cmd`（macOS 为 `apply.command`）基于新版 `app.asar` 重新生成汉化。

词典按英文原文匹配，绝大多数旧词条可跨版本复用；新版本新增文案会显示为英文，可按下方步骤补全。

## 覆盖范围

- **主界面（`dict/hub.json`，6,487 条）**：对照 `2.42.0` 全量官方词库补齐覆盖缺口并统一简体中文术语，涵盖侧栏与自定义侧边栏/筛选排序（含收件箱/已处理模式、对话推迟与唤醒、项目邀请审核、运行中分组与移动对话）、动态流（Feeds）与交付物分屏、智能话题路由与进行中话题、首页、输入区、消息排队/重排/停止并发送/表情回应/附件预览/对话回退/检查点/话题链接、上下文窗口用量条、对话内搜索与话题回复、标题栏菜单、命令面板、对话内联权限与敏感操作确认卡片、电脑操作应用权限与电脑视图/实时操作状态条、工作区信任与受限模式、实时浏览器与接管控制/标签页静音、浏览器证书/网络错误与外设授权提示、Chrome Cookie 导入与已批准网站、远程控制设备配对（10 位配对码 / 二维码链接 / 取消配对）、云端对话与环境暂停恢复加载、智能体创建、远程项目克隆与工作树派生、远程个人技能上传与替换、环境变量与网络密钥、Gemini API 密钥/预留重置库/企业 SSO 与方案选择/组织策略提示、语音听写报错与网络诊断/通话反馈、智能体表情动效、节日装饰与隐私隐藏开关、设置搜索与设置各页（常规、应用、外观、快捷键、引导式模型选择与思考强度、Orchestrator 设置与模型选择、通知、模型、内置浏览器与站点数据、账户、反馈）、自定义（默认插件、自动更新与钩子审阅、远程 MCP 服务器配置、插件市场、插件包、插件面板、MCP 应用视图、OAuth 服务器配置、插件权限撤销与管理）、自动化（含同对话续跑与对话内配置远程自动化）及筛选校验、权限、语音听写语言、终端、审查与浏览器等文案。支持 `{0}` 动态占位模板及 `<0>` 内联子元素整句模板。
- **主进程（`dict/main.json`，223 条）**：应用菜单（含切换开发者工具）、托盘菜单（含电脑操作智能体状态、停止/拒绝并停止与系统通知）、自定义窗口控制按钮提示、内置浏览器剪贴板访问确认弹窗、退出确认、启动错误、文件选择框、检查更新、设备与通行密钥选择、SSH 远程连接流程与加载失败提示、WSL 提示及欢迎向导。
- **Swarm 协作面板（`dict/swarm.json`，243 条）**：概览启动引导、看板筛选与消息操作、成员与工作线状态（含已停止/停滞/配额用尽）、旁白视图状态与协调者反馈提示、关系图/蜂巢视图回放、GIF 导出与原始数据工具栏（通过主进程 `did-frame-finish-load` 仅注入 Swarm iframe，不改动 `builtin/` 文件与校验和）。
- **Agent 对话与卡片（`plugins/zh-cn-language`）**：日常回复、`ask_question` 提问卡片、`run_command` 授权摘要（`toolSummary`）、Artifacts 工件及子代理角色名统一使用简体中文，同时保留代码标识符、路径、命令与通用英文专有名词。

### 刻意保留英文的部分

- 产品名、模型名、档位与专用模式/徽章（如 `Antigravity`、`Gemini`、`High`、`Orchestrator`、`New` 徽章）以及按键名（`Ctrl`、`Cmd`、`Shift`、`Enter` 等）。
- 用户自定名称（项目目录名、对话标题、自定义分组、定时任务、自定义智能体、插件与主机名等）、智能体回复、代码与终端输出。
- 第三方插件目录动态数据与系统原生标准角色菜单（macOS 会随系统语言自动显示中文）。

## 维护：补充新版本词条

1. 安装提取工具依赖（仅需 `acorn` 与 `acorn-walk`）：
   ```bash
   npm install
   ```
2. 提取最新前端脚本并筛选缺失词条：
   ```bash
   node tools/extract-from-ls.mjs
   node tools/extract-hub-strings.mjs tmp/main-latest.js tmp/cand.json
   node tools/refine-hub-strings.mjs tmp/cand.json tmp/missing.json --missing
   ```
   （也可使用 `tools/launch-sandbox.ps1` / `tools/launch-sandbox.sh` 启动带 9333 调试端口的隔离实例，配合 `tools/cdp.mjs` 或 `tools/ui.mjs` 在真实界面上抓取。）
3. 将补充译文保存为 `{ "English": "中文" }` JSON 后合并并校验：
   ```bash
   node tools/add-entries.mjs tmp/new-entries.json
   npm test
   npm run dry-run
   ```

## 免责声明

本项目为非官方社区维护的本地显示层汉化脚本、词典与规则插件，与 Google 或 Antigravity 官方无任何从属或关联关系；所有操作均基于本地安装目录与用户配置目录进行，请保留备份并谨慎确认版本兼容性。
