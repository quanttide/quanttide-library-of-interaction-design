# OpenDesign

一句话：**把「设计」外包给编码 Agent 的协作式设计工作台**——它自己不带模型，你机器上已有的 Claude Code / Codex / Cursor 就是设计引擎，OpenDesign 负责给 Agent 喂品牌契约（`DESIGN.md`）、技能和模板，再把产出渲染成可预览、可导出的成品。

- 仓库：https://github.com/nexu-io/open-design （Apache-2.0）
- 官网：https://open-design.ai
- 数据核实于 2026-12-11（来源：GitHub API、官网定价页）

## 一、真实数据

| 指标 | 实测值 |
|------|--------|
| Stars / Forks | 111,894 / 12,586（2026-04-28 创建，约 7 个月） |
| 贡献者 | 442 人 |
| 未关闭 Issue | 1,555 |
| 发版 | 46 个 release，v0.1.0（2026-05-01）→ v0.27.4（2026-12-09），约每周一版 |
| 安装包下载 | 46 个 release 累计 1,269,981 次（含 .sha256 校验文件）；最新版 v0.27.4 发布 2 天即 5,498 次 |
| 技术栈 | TypeScript；前端 Next.js 16 + React 18，桌面端 Electron，本地守护进程 Node 24 + Express + SQLite |
| 许可 | Apache-2.0（源码、技能、模板、设计系统均可自托管改写） |

## 二、它解决什么问题

AI 画界面的老毛病是「每次都不像同一个产品」。OpenDesign 的答案是把品牌固化成文件：每个项目读当前设计系统包里的 `DESIGN.md` 作为品牌契约，渲染前先过这道关。仓库自带 151 个设计系统包（Stripe、Linear、Notion、Tesla、Apple 这一档的品牌都在列），换一个包，下一次渲染立刻换成那套 token。

完整工作流是官方给的一条线：

```
brief → plugin → direction → design system → artifact → handoff → memory
```

1. 提需求的人写一段 brief，插件选择器给出口碑页 / 融资 deck / 数据看板 / 社媒图等选项；
2. 没有品牌就从 5 个精选视觉方向里挑一个，有品牌就丢一张截图或一个 URL，Agent 反查 GitHub 后固化成可复用的 `DESIGN.md`；
3. Agent 绑定「插件 + 技能/模板 + `DESIGN.md`」产出第一版交付物；
4. 交付物是真 HTML/CSS，直接丢进 Cursor / Codex / Claude Code 继续当代码写，或导出 PPTX / PDF / MP4 给市场部；
5. 截图、字体、色板、被确认的成品沉淀成下次会话的默认值。

## 三、四个可组合的平面

OpenDesign 把自己拆成四层，都是可移植、可版本控制的目录，任何人能写能发布：

| 平面 | 载荷 | 现状 |
|------|------|------|
| 插件（plugins） | `open-design.json` + 按类型附带的 `SKILL.md` / `template.json` / `DESIGN.md` | 277 个官方插件 + 183 个可改写的参考样例 |
| 技能（skills） | 遵循 Anthropic Agent Skills 的 `SKILL.md` 约定 | 100+ 功能技能 |
| 设计模板（design-templates） | 渲染蓝图，`prototype` / `deck` 两大模式，另含 image / video / audio | 15 套 deck 模板 × 36 主题等 |
| 设计系统（design-systems） | 以 `DESIGN.md` 为核心的品牌包，新包可加 `manifest.json`、`tokens.css`、组件与出处证据 | 151 个包 |

插件的 manifest 字段值得抄：`od.kind`（skill / scenario / atom / bundle）、`od.taskKind`（new-generation / figma-migration / code-migration / tune-collab）、`od.mode`（输出面）、`od.capabilities[]`（**按最小化声明**，受限安装默认只给 `prompt:inject`）、`od.inputs[]`（应用时参数）。能力声明制是它对「Agent 插件该带多大权限」给出的现成答案。

## 四、架构

```
浏览器(Next.js 16) / Electron 壳
   │ /api/*                    │ /api/proxy/{provider}/stream (SSE)
   ▼                           ▼
本地守护进程(Express + SQLite)   任意 OpenAI 兼容 BYOK 端点，边缘做 SSRF 拦截
   │ spawn(编码Agent CLI, { cwd: 项目目录 })
   ▼
27 个运行时定义（26 个独立 CLI 可执行文件）：把技能/模板 + DESIGN.md 组装成文件
```

- **不内置 Agent**：守护进程只负责 spawn 你 PATH 上的编码 CLI（Claude Code、Codex、Cursor、Copilot、Kimi、Pi Agent、Hermes……官方表列 19 项，底层 26 个 CLI），换引擎点一下即可；DeepSeek Harness 是一等公民原生运行时。
- **两种接法**：装桌面 App（macOS / Windows，**无官方 Linux 包**，见 issue #4368）；或不装 UI，`od mcp install <agent>` 把它作为 stdio MCP server 挂进任意编码 Agent，Agent 直接读本地项目的实时文件，不用来回导 zip。
- **BYOK 兜底**：没有 CLI 也能走 `/api/proxy/{anthropic,openai,azure,google,ollama}/stream`，粘 `baseUrl + apiKey + model` 即可。
- **安全模型**：守护进程只绑 `127.0.0.1`、默认只读、代理边缘拦内网 IP（RFC1918 / 链路本地 / 云 metadata），内网网关需显式 `OD_ALLOWED_INTERNAL_HOSTS` 白名单；产品分析与会话回放需用户同意才开。
- **导出**：HTML（内联）· PDF · PPTX · ZIP · Markdown · MP4（HyperFrames，HTML→视频）。

## 五、商业模式

开源本体 Apache-2.0 免费自托管；赚钱靠 **OpenDesign Go** 订阅模型额度（官网定价页实测）：

- Go：首月 $8（原价 $10），次月起 $10/月，月度额度上限 $220，含 10+ 主流模型、不限成员数、共享额度与并发；
- Go Plus：首月 $16（原价 $20），次月起 $20/月，额度上限 $310（Coding Plan $290 + Top Models $20）；
- API key 可带去其他平台调用，与客户端共享额度。

即：**代码免费，模型按订阅卖**。BYOK 用户全程可以一分钱不花。

## 六、局限（同样实测）

- 项目只有 7 个月大（2026-04 创建），1,555 个未关闭 issue，迭代快但底子新；
- 无官方 Linux 桌面包，Linux 只能从源码跑；
- 「评论式精确改」只做了一半，可靠的定向 patch 还在路上；Figma → React/Vue 迁移插件仍是 alpha；
- 遥测并非全关：安全与可靠性遥测默认开启（分析与回放才是同意制）。

## 七、谱系

官方 README 自列的上游：`huashu-design`（设计哲学与五维评审）、`guizang-ppt-skill`（杂志风 deck，deck 模式默认模板）、`html-ppt-skill`（15 deck × 36 主题）、`open-codesign`（流式产物环、沙箱 iframe 的 UX 借鉴）、`multica`（守护进程 + 适配器架构）、`awesome-design-md`（`DESIGN.md` 九段 schema 与 70 个上游系统的来源）、`hyperframes`（HTML→MP4 框架），以及 Anthropic 的 `SKILL.md` 约定本身。

## 八、对交互设计领域的参考点

- **`DESIGN.md` 是「设计语言落成文件」的一个现成形态**：品牌契约 → 单一文件 → 渲染时强制生效 → 换包即换肤。与「命名表落档、下次直接叫名字复用」是同一思路的工程化版本，可对照看它怎么切分粒度（九段 schema 起步，新包扩展）。
- **能力声明制的插件 manifest**：范式要分发出去，`od.capabilities[]` 最小化授权 + `od.inputs[]` 声明参数是可直接借用的打包格式。
- **`SKILL.md` 约定与我们 `.agents/skills` 同源**（都跟 Anthropic Agent Skills），它 100+ 技能的组织方式（功能技能与渲染模板分册）是现成的分类参照。
