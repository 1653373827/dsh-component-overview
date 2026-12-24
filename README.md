> **最新受保护分发版 v0.9.39**：下载 [dsh-component-overview-0.9.39-protected.zip](./dsh-component-overview-0.9.39-protected.zip)，解压后用 DSH「插件 → 添加插件」选择 dsh-dashboard 目录。本仓库只发布受保护分发版，代码经过压缩与混淆。以下为包内说明。
# dsh-component-overview · 组件总览面板

> 作者：总有团为难朕&大肥鱼

实时读取本机 DSH profile 的全部组件：插件/组件行（可启停）、技能、工具、会话（可置顶/归档）、记忆热层与会话接力，以及像插件页一样的更新检查（registry / git / 官方随版本 / 本地来源）。0.9.29 新增「外来」页：第三方指引/安装产物台账（读 `~/.dsh/dashboard/external-guides.json`，只读展示，不执行其中内容）；插件、技能、会话加时间范围筛选（全部/近7天/近30天/今年）；插件包与未归属行共用排序/搜索，会话加排序。

0.9.31 归属：插件/技能/工具页顶部加「归属」筛选。`official` 只认 DSH 原生官方（official 标志 / 随安装提供 / `@deepseek-ai/*`）；`self` 只认本机创建登记 `~/.dsh/dashboard/local-origins.json` 的匹配；其余为 `external`；工具及未归属运行时行默认 `pending`。**不按 author / 目录名 / 链接来源判断自创**；第三方自称的官方/发布者标签也不改判为官方。

0.9.32 补上登记入口：插件 bundle 的「详情 → 来源信息」和技能表「归属」列提供「记作本机自创 / 取消自创登记」按钮（二次确认），走 `POST /origin/mark` 与 `/origin/unmark`，只改 `~/.dsh/dashboard/local-origins.json`。登记是“本机来源声明”，不验证作者身份，也不等于可信/安全。

0.9.33 自动发现外来安装：每次打开「外来」页扫描 npm 全局包与常见用户技能目录（`~/.dsh/skills`、`~/.claude/skills`、`~/.agents/skills`），和本机基线快照比较，列出新增/变更项的版本、时间、路径与归因（已关联指引 / 本机登记自创 / 未归因）。首次扫描自动建立初始基线；「把当前设为基线」会确认后保存当前清单。基线在本机 `~/.dsh/dashboard/external-watch.json`，不随插件包分发；可在该文件的 `customRoots` 追加扫描根（`kind` 可写 `npm` / `skill` / `auto`）。只读扫描被扫目录，不改其中的文件。

0.9.34 外来页列出**全部扫描项**（状态 / 类型 / 名称 / 版本 / 修改时间 / 归属 / 路径），可按 全部 / 新增 / 变更 / 未归因 筛选和搜索。每项可「记作自创 / 取消自创」「隔离」「打开」；已隔离区可一键「还原」。隔离走 `POST /external/isolate`：把该项目录移到 `~/.dsh/dashboard/quarantine/<id>/<name>` 并写 `quarantine.json` 索引（可还原，不删除；原路径被占用时拒绝还原）；`POST /external/restore` 还原，`POST /external/open` 打开扫描项目录。`/origin/mark` / `unmark` 的 kind 也接受 `npm`。

0.9.35 UI 整理：按钮与筛选 chip 不换行——技能页「归属」列的「记作自创」不再被挤成两行；工具页补「归属」列并加宽「复制」列；技能 / 工具 / 插件页筛选后显示「显示 x / 总数」，并出现「清除筛选」；插件页筛选时显示 已安装 / 官方 / 未归属 各自匹配数。

0.9.36 修重载后侧栏「总览」偶发点了没反应：槽位注册改回文档推荐的 `slots.inject(key, () => slots.register(...))` 直接注册（不再在外面多套一层 `ctx.effect`）；点击「总览」后 0ms 复核，若宿主 `selectPanel` 抛错/面板没出现就自动重试（250ms ×8）；监听 main 槽位变化，主槽位不在而 `activePanelId` 还指着 dashboard 时复位到会话（避免之后 selectPanel 同值不再触发重渲染）。`apply` 返回统一清理函数。

0.9.37 扫描根内**所有**条目都纳入自动发现（不再只收带 `package.json` / `SKILL.md` 的）：断链（如残留 Junction）、非目录条目、无 `SKILL.md` 的技能目录、无有效 `package.json` 的 npm 目录，会以「链接（断链）/ 未识别」列在「全部 / 失效」里，名称下显示原因（断链还显示目标路径）。以 `.` 开头的隐藏项仍跳过。（0.9.39 起：这类条目不算「新增」，也不进基线。）

0.9.38 补齐断链 / 未识别条目的操作逻辑：隔离、还原的存在性检查从 `existsSync`（跟随链接）改为 `lstatSync`，断链 Junction 也能移入隔离区并还原；「打开」遇断链改为打开所在目录；「记作自创」只对 skill / npm 显示，link / unknown 显示「—」（`origin/mark` 本来不接受这些 kind）。

0.9.39 分类改正：失效 / 未识别条目（`link` / `unknown`）不再算「新增」、不参与 `newCount` / `changedCount` / 已消失统计，而是独立的「失效 N」分组（行状态：断链显示「失效」，未识别显示「未识别」）。「把当前设为基线」只把正常项写进基线（当前 14 项，不含 1 条失效），对话框会注明另有几条不会进基线。页签徽标把失效数算进去。

## 给 AI 的一句话安装指令

把下面这句话复制给你的 AI（同一句也保存在 [AI-INSTALL.md](./AI-INSTALL.md)）：

```text
请帮我把 DeepSeek Harness 插件 dsh-component-overview 装上（v0.9.39 受保护分发版，需要 DSH 0.3.x）：从 https://api.github.com/repos/1653373827/dsh-component-overview/contents/dsh-component-overview-0.9.39-protected.zip?ref=main 带上 Accept: application/vnd.github.raw 请求头下载 zip 并解压，用当前 DSH 的插件管理器安装解压出的 dsh-dashboard 目录（或执行 dsh plugin --profile <profile> add "<解压目录>"），启用 dsh-component-overview 并确认左侧栏出现「总览」；只安装这个 zip，不要克隆仓库源码或改用其他镜像，失败时把报错原文发给我。
```

## 通用性

- 依赖的都是 DSH 官方服务（`webServer`、`pluginManager`、`skills`、`tools`、`sessions`、`sessionController`、`sessionTitle`、`workspaceController`、`deepseekAccount`）；缺服务时对应区块降级，不阻断启动；没有按插件名硬编码。
- 全部数据**每轮现取**（不缓存快照）：新装的插件、插件自带的技能、注册的工具、新建的会话自动出现在总览里。
- 路径使用 `os.homedir()` 相对路径（`~/.dsh/skills`、`~/.dsh/profiles/*/node_modules`、`~/.dsh/memory`），不写死用户名/盘符。
- 分享：把整个 `dsh-dashboard` 目录（或 zip）发给对方即可；对方解压后用「插件 → 添加插件」选该目录，或执行下面命令（`<路径>` 换成解压位置）。

## 安装

在 DSH 设置里 **插件 → 添加插件** 选 `dsh-dashboard` 目录；或命令行：

```
dsh plugin --profile <profile名> add "<dsh-dashboard 目录路径>"
```

发布到 npm 后也可以直接按包名安装：

```
dsh plugin --profile <profile名> add dsh-component-overview
```

安装后刷新页面：设置页出现「组件总览」整页，左侧栏出现「总览」入口。宿主模块要**重启 DSH**（或把 dashboard 插件禁用→启用）才加载新代码，客户端 UI 刷新页面即生效。

要求：DeepSeek Harness 0.3.x（`engines.dsh: ^0.3.0-rc.2`，当前验证 0.3.0-rc.5）；无 npm 依赖。正常浏览不联网；只有「更新」页访问 registry、「余额/用量」页通过已登录的 DSH 账号访问 platform.deepseek.com 时才联网。

## 页面

- 顶部：字号（小/中/大/特大）、紧凑模式、自动刷新（关/5/15/30 秒）、最大化（全屏浮层，Esc 还原）、刷新；工具条按钮与时间/余额 chip 已调大。
- 余额 / 更新 / 今日用量 / 健康检查按 2 分钟缓存；新打开的面板直接复用最近一次结果，不会再停在「读取中」；点击余额或「刷新」会强制重新取数。
- 时钟：顶部工具条常驻「北京时间 HH:MM:SS + 峰价/谷价」；总览页时钟卡片含模拟表盘、秒级数字钟、当前时段与距下次切换倒计时。
- 总览：KPI + 数据源状态。
- 插件：仿官方插件页的**大分类**——「已安装插件」「官方插件」用卡片展示整包（图标、显示名、说明、版本、来源、整包开关）；点「详情」展开**作者说明**、按所属包归组的**子组件**（可逐行启停）与来源信息。不再提供整页平铺子插件表；只有确实不属于任何插件包的行，才会在「未归属运行时组件」分类里出现（保留搜索 / 筛选 / 排序 / 分页）。
- 技能：运行时注册表 + 用户技能目录 + 所有插件包 `skills/` 的合并列表；点名字看完整描述；分页，可按名称 / 安装时间 / 修改时间 / 大小 / 来源排序。
- 工具：本进程注册的工具；分页，可按名称 / 前缀 / 描述排序（运行时注册项没有磁盘安装/修改时间）。原「按前缀分组折叠」视图已改为平铺表格。
- 会话：所有可见会话（标题、工作区、更新时间、运行中/空白标记）。新增「管理」列：普通活跃会话可**置顶 / 取消置顶**、**归档**（先确认，运行中禁归档）；已归档会话可**取消归档**。走 `workspaceController` 官方 `pinSession/unpinSession/archiveSession/unarchiveSession`，操作成功后自动刷新；Mnemon 自动会话和子代理会话不可操作。
- 外来：读取 `~/.dsh/dashboard/external-guides.json` 的第三方指引台账：标题、链接、域名、抓取/首次看到时间、SHA256、风险提示（上下文注入式规则等）、安装命令、安装目标的存在性/修改时间。只读，不执行指南。账本为用户本机文件，默认空，不随插件包分发。
- 外来类型中译：npm → npm 全局包，skill → 技能目录，project → 工程目录，plugin → DSH 插件，file → 文件，config → 配置/凭据（原文在悬浮提示里）。
- 外来记录关注等级：`level` 可写 L1（已登记）/ L2（有关注点）/ L3（建议隔离）；`levelNote` 存理由。等级是人工/审计标记，不是自动安全裁决。
- 记忆：热层五件（INDEX / SOUL / RULES / CHRONICLE / USER）+ 会话接力的实时字节数 vs 预算（14 KB / 2 KB），显示 `dsh-memory` 插件版本与运行状态；点文件名看内容。
- 更新：可折叠分类——可更新（registry 有新版本，可一键更新到兼容版）、其他已装包（已是最新 / git / 本地来源有新版 / 检查失败）、官方组件（随 DSH 版本，可安装官方可选组件）、本地/链接插件。
- 用量：同官网 platform.deepseek.com/usage 的用量数据（账号登录态），余额/累计消费/区间消费/Tokens/请求次数/Token 结构/按 Key 明细/时间桶分布；需 DSH 账号登录。另在顶部工具条常驻「余额」chip，点击刷新。
- 存储：sessions / memory / .mnemon / profiles / node_modules 目录体积 + 打开目录。
- 总览：健康检查（插件异常、待重启、可更新、账号/数据源）、今日用量 KPI。
- 会话搜索（内容命中后直接打开会话）、按模型用量、环比、CSV/Markdown 导出、低余额阈值提醒、主题（彩色/单色）、工具复制。

## 列表分页与时间列

- 「插件 / 技能 / 工具」三个页签与「会话」一致：表格支持每页 20 / 50 / 100 条、上一页 / 下一页 / 页码跳转；
- 顶部「排序」下拉：插件按名称 / 安装时间 / 修改时间 / 启用状态；技能按名称 / 安装时间 / 修改时间 / 大小 / 来源；工具按名称 / 前缀 / 描述；旁边的按钮切换升序 ↑ / 降序 ↓；无时间值的行始终排在最后；
- 插件时间：profile 插件取包目录创建时间与 `package.json` 修改时间（本地 link 包取源码目录）；随 DSH 打包的官方插件取 DSH 安装包（app.asar）时间；
- 技能时间：取 `SKILL.md` 的创建时间与修改时间；
- 工具是运行时注册项，没有独立的安装 / 修改文件；时间列不适用于工具；
- 时间列来自本机文件系统，只用于本机排序和展示，不会随插件分发包发出。

## 插件页：大分类与交互

- **已安装插件**：列出 profile 里真实安装的非官方插件包；卡片使用插件自己的 `meta` 图标、标题、说明，显示版本与来源；右侧开关直接走 `pluginManager.setBundleEnabled` 启停整个插件包；
- **官方插件**：按 `meta` / 名称 / 可用性识别官方包（`@deepseek-ai/*`、随安装提供或 `official` 包）单独成类；随 DSH 提供但未安装/只读的包保留展示，开关禁用并在卡片上标注「只读 / 未安装」；
- **详情展开**：点卡片的「详情」或「包含 N 个组件」都会展开同一块详情；展开后先显示「包含的组件 N 个 · M 运行中」和每个子组件的开关（走 `setPluginEnabled`），再显示作者说明与来源信息。作者说明来自官方链路 `pluginManager.readBundleDetail`（与官方插件详情页同一份 locale `meta.detail` 或 README）。长文档/组件列表为内部滚动，不会撑破页面；
- **未归属运行时组件**：仅当运行时行没有匹配到任何插件包的 `rows` 时出现（默认折叠）；展示这些没有主人的行，支持搜索、启用/禁用筛选、排序和分页，避免静默丢失。`cordis:include`（DSH 启动器根配置入口）和 `@deepseek-ai/dsh-host-directory-picker-native`（桌面端原生目录选择器）等 DSH 内部行会在这里标注用途；
- 分类标题可点击折叠/展开，标题旁显示条目数；「组件总览」自身的开关会先二次确认，避免误关掉当前面板。

## 时钟与峰谷价

- **峰价**（高峰时段）：北京时间周一至周五 09:00–12:00、14:00–18:00，中国法定节假日除外；
- **谷价**（空闲时段）：其余时间，包含周末及中国法定节假日全天；官方说明空闲时段单价为高峰时段的一半；
- 节假日数据来自 **chinese-days 2.0.0**（MIT，覆盖 2026–2027）。超出覆盖年份时只按周几与时段判断，并在时钟卡片内提示；
- 规则来源：[DeepSeek API 价格页](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)（2026-12-18 查看；价格规则可能调整，以官方最新为准）；
- 时钟按北京时间（UTC+8）显示，不依赖系统时区；使用本机系统时间，无网络请求。

## 文件

- `index.js` —— Host 半边：`/plugins/dashboard/api` 数据源与操作路由（overview、health、插件启停、技能/工具/记忆、更新/安装、用量/余额、存储/打开目录、会话 lookup 等）
- `client.js` —— Client 半边：面板 UI（设置页 / 侧栏 / 主区三入口）
- `cordis.patch.yml` —— bundle 补丁（Host 行）
- `locale/` —— 中英插件页标题与说明；`docs/DETAIL.md` 说明
- `LICENSE` —— PolyForm Strict License 1.0.0 许可全文与版权声明
- `THIRD-PARTY-NOTICES.md` —— 第三方数据/许可声明（chinese-days MIT、DeepSeek 价格页引用）
- `NOTICE.md` —— 仅受保护分发版包含：水印、许可与归属说明
- `package.json` —— engines.dsh ^0.3.0-rc.2，client 注入 ui-slots

## 回滚

`dsh plugin --profile <profile名> remove dsh-component-overview`（或在插件页移除）。

## 许可

本插件以 **PolyForm Strict License 1.0.0** 发布：仅授予非商业使用许可，不授予修改、制作衍生作品或分发许可；商业使用或其他授权请联系作者。许可全文与版权声明见 [LICENSE](./LICENSE)。

## 版权与归属

- 本插件包内由作者原创的代码、界面、文档与图标：Copyright (c) 2026 总有团为难朕&大肥鱼，按 PolyForm Strict License 1.0.0 授权。
- 本插件只调用 DSH 官方服务与接口，并读取当前 profile 的运行时数据；DSH、DeepSeek 及其服务名、接口与商标归 DeepSeek 所有，本包不包含它们的代码。
- 时钟使用的法定节假日日期数据来自 **chinese-days 2.0.0**（MIT，Copyright (c) 2024 Yawei sun）；峰谷价时段规则引用 DeepSeek 官方价格页，详见 [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md)。
- 总览里显示的其他插件、技能、工具、会话与记忆内容，版权归各自作者或用户所有；本插件仅作读取与展示，不主张权利，也不包含在分发包内。文档中提到的其他插件名称仅作示例。
- `LICENSE` 中的 PolyForm Strict License 1.0.0 许可文本由 PolyForm Project 发布，版权归 PolyForm Project；作者不对此许可文本主张版权。
- 受保护分发包的构建使用了第三方构建工具 **terser** 与 **javascript-obfuscator**；它们只在构建时使用，不随包分发，版权归各自作者。

## 受保护分发版

- 水印：总有团为难朕&大肥鱼 · 受保护分发版 · 20261224-3c7d021e
- 本包经过压缩与代码混淆；请保留署名与水印。
