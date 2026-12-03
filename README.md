# ke-game-ui & ke-game-ui-impl

双 Skill 协同流水线：由设计线 **`ke-game-ui` (v1.7)** 产出统一画风设计图、全游戏 HUD 组件总表与 `ui-spec.json`，再由实现线 **`ke-game-ui-impl` (v1.1)** 严格按图切件、量测 `bbox` 并做运行截图逐区对账，彻底解决“设计图好看但实现走样”问题。

**当前规则版本：`ke-game-ui` v1.7 · `ke-game-ui-impl` v1.1。** 适用于 Cocos、Unity、Web 游戏的首页、HUD、按钮、图标、说明、教程、弹窗、设置、关卡、商店、背包与结算界面。

本仓库包含两个独立可安装的 Agent Skill：具体画风可以来自文字、参考图、已有项目档案，也可以由用户委托 AI 选择。包内没有特定游戏的设计示例图片、固定色板或项目档案。

**四个默认要求：** 未指定色系时采用轻柔克制的配色，先收敛背景和次要操作，再适度突出本屏主操作并检查整屏平衡；按钮与 icon 按家族成套设计；所有 UI 输出前，将表面纹理细节相对固定基准降低 35%；首次／整屏／换风格生成设计图时，必须同步产出无动态文字可净切的全游戏 HUD 组件总表（已有确认总表时增量补件），实现阶段由 `ke-game-ui-impl` 100% 切图落地并截运行图对账。

[安装](#安装) · [使用示例](#使用示例) · [核心规则](#核心规则) · [每次-ui-任务都加载](#每次-ui-任务都加载) · [规范索引](#规范索引)

## 适用场景

| 场景 | Skill 如何开始 |
| --- | --- |
| 新游戏，还没有界面 | 从玩法、功能清单和玩家目标开始；接受文字方向、参考图或“你来定”，无需先准备旧 UI |
| 只觉得“整体不对”，说不清设计问题 | 主动诊断实际界面，识别主色与层级问题，自主搭配未锁定的辅助颜色和控件 |
| 修改现有页面的一部分 | 继承有效的组件家族，保留本次未授权改变的功能、内容与视觉项 |
| 旧游戏整体或局部换风格 | 保留业务与内容，按新方向重设授权范围内的配色、字体、材料和形体；旧皮肤不自动成为限制 |

如果没有可用方向、没有可诊断的现有界面，用户也未委托选择，先完成可确定的功能与布局梳理，再提供 2–3 个具体方向，询问一个关键选择。已有足够信息或用户说“先出一版”时继续执行。

## 安装

仓库中包含两个独立安装单元：设计线 **[skills/ke-game-ui/](skills/ke-game-ui/)** 与实现线 **[skills/ke-game-ui-impl/](skills/ke-game-ui-impl/)**。请分别保留各自完整目录（含 `SKILL.md` 及引用的 `references/`、`assets/` 和 `agents/`）。

### Codex

可以在 Codex 中让内置安装器处理：

```text
$skill-installer
请从 https://github.com/kelicblan/ke-game-ui 安装 skills/ke-game-ui 和 skills/ke-game-ui-impl 目录中的技能。
```

也可以下载仓库 ZIP，或先克隆：

```bash
git clone https://github.com/kelicblan/ke-game-ui.git ke-game-ui-source
```

然后把 `ke-game-ui-source/skills/ke-game-ui/` 和 `ke-game-ui-source/skills/ke-game-ui-impl/` 两个目录复制到所需位置：

| 安装范围 | 最终入口路径 |
| --- | --- |
| 当前游戏项目 | `<游戏项目根目录>/.agents/skills/ke-game-ui/SKILL.md` 与 `ke-game-ui-impl/SKILL.md` |
| 当前用户的多个项目 | `~/.agents/skills/ke-game-ui/SKILL.md` 与 `ke-game-ui-impl/SKILL.md` |

在 `/skills` 中检查是否可见，设计阶段用 `$ke-game-ui`，按图施工实现阶段用 `$ke-game-ui-impl` 显式调用。如果安装或更新后没有出现，重启 Codex。安装目录与调用方式依据 [OpenAI 官方 Skill 文档](https://learn.chatgpt.com/docs/build-skills)。

### 其他开发工具与模型宿主

将完整的 `skills/ke-game-ui/` 放入该工具实际支持的 Skill 目录，并采用其支持的调用方式。没有原生 Skill 加载能力时，可把它作为项目内规范目录，让项目规则或任务路由先读取 `SKILL.md`，再按任务读取相关文件。

如果开发工具会把任务交给另一个模型或图像工具，需要实际传递相关规则正文、具体配色与组件参数，以及目标图片和参考图片；仅传一个文件路径不能保证下游获得这些内容。详见 [生成交接](skills/ke-game-ui/references/generator-handoff.md)。

### 更新已有安装

更新仓库后，用最新 `skills/ke-game-ui/` **替换旧的整个 Skill 目录**，避免只更新入口而遗漏分类规则，也避免复制出 `ke-game-ui/ke-game-ui/` 的重复层级。具体游戏的配色、母版和参考记录应保存在游戏项目内，按需保留。

## 使用示例

以下示例采用 Codex 的 `$ke-game-ui` 调用语法；其他宿主请使用对应的技能选择或调用方式。

### 新游戏，没有现成 UI

```text
$ke-game-ui
我要做一款竖屏休闲经营游戏，目前没有界面。
首页需要开始游戏、关卡入口、金币显示和设置。
风格你来定，先出一版适合长期观看的游戏 UI。
请建立配色、按钮和 icon 家族，并说明采用的方向。
```

### 用户不懂设计，只觉得整体不对

```text
$ke-game-ui
这是当前游戏界面，整体看起来不协调，我说不清具体原因。
请主动识别主色和问题，保留功能与内容，自主搭配其余颜色，
统一按钮、icon 和说明层级，然后给出改版。
```

### 局部修改，保留功能和颜色

```text
$ke-game-ui
修改附图的返回、上一页和下一页 icon。
功能、颜色体系和页面布局不变，保持整页的规整方向。
三枚 icon 要属于同一家族，并保留下一页当前不可用的状态。
```

### 整体过艳，希望重点按钮更清楚

```text
$ke-game-ui
当前结算界面饱和度太高，所有区域都很抢眼。
本屏希望玩家优先点击“看广告领取奖励”，也保留原有普通领取和关闭入口。
请保留游戏的主色身份，先收敛背景、面板、次按钮与装饰，
再让广告按钮相对鲜明，但不要过艳、持续闪烁或破坏整屏平衡。
给出具体颜色令牌与主次变体，保留广告标识、奖励条件及真实可用状态。
```

### 旧游戏彻底换风格

```text
$ke-game-ui
将现有游戏改成轻柔的手绘冒险风格。
旧截图只用于读取功能、文案、数据和状态；原有配色与材质可以替换。
先确定新的美术语言与组件母版，再修改首页和设置弹窗。
```

### 按已有风格继续制作

```text
$ke-game-ui
读取本项目有效的 UI 规范，为新弹窗补齐确认、取消与关闭控件。
继承已确认的按钮和 icon 家族；纹理母版已经按原始基准降低 35%，
本次维持同一目标，不再追加削减。
```

## 核心规则

### 1. 用游戏对象与玩家行动组织层级

先明确玩家正在面对什么、先看什么、理解什么、下一步做什么，再分配主体、状态、说明与操作的视觉权重。

重要入口和信息组使用有语义的图形或符合项目风格的承托；静态信息与可操作控件有明确区别。容器需要承担分组、可读性、材质、边界或输入范围等实际用途。允许圆角、平面控件、列表与安静的说明页，具体形式服从游戏本身。

### 2. 主动建立轻柔、清楚的配色系统

- 用户指定颜色或锁定色系时，按锁定范围执行；未指定时，让大面积颜色收敛，把鲜明色留给必要焦点。
- 现有 UI 只被评价为“不好看”时，从反复出现的关键控件、标题、选中态和题材中判断主色身份，自主搭配未锁定的背景、承托、文本、操作、状态、描边和阴影色。
- 不把最大像素区域直接当主色，也不把系统栏、标注框、鼠标指针、遮罩和临时特效混进项目色板。
- 输出具体色值或颜色令牌，检查文字、关键图形与状态的可读性；不能只写“降低饱和度”。
- 轻柔配色可以用于浅色或暗色游戏，不限定为粉彩、奶油色或某一种主色。持续观看的舒适感是设计目标，需要结合实际画面检查，不承诺人人长期无疲劳。

**操作饱和度层级：先定主操作 → 收敛竞争区域 → 适度突出主按钮 → 放回整屏检查。**

| 角色 | 默认处理 |
| --- | --- |
| 背景、面板与重复装饰 | 收敛过高色度与无关光效，保留题材、明暗层次和阅读对比 |
| 次要操作与常驻工具 | 使用同家族更克制的变体，仍清楚可找 |
| 本屏当前可执行的主操作 | 使用相对周围适度鲜明的颜色，联合位置、形体和明暗建立重点 |
| 玩法目标、危险与必要状态 | 保留辨识与真实语义，不能为突出按钮而统一淡化 |

主按钮的突出是相对关系：周围收敛后已经清楚，就无须继续提高绝对饱和度。联合检查面积、相邻色、明暗和持续光效，避免大面积高彩按钮同时叠加强发光和循环跳动。不规定所有主色共用一个饱和度百分比，已达到目标的色板也不在每轮迭代中继续加艳或调灰。

“看广告领奖”只有在当前屏幕被指定为重点且可执行时，才使用主操作的强调变体；广告不可用、处理中或已领取时按真实状态反馈。广告身份、奖励与领取条件保持清楚，普通领取、返回和关闭仍可辨认。具体色值已锁定时，保留锁定值，在本次授权范围内调整周围颜色、面积或其他层级线索。

饱和度分层与下面的纹理降低 35% 是两条独立规则，不能把 35% 自动套用到颜色或文字对比。

详见 [配色系统](skills/ke-game-ui/references/color-system.md)与[风格输入](skills/ke-game-ui/references/style-intake.md)。

### 3. 按钮与 icon 先统一，再展开

先列功能与状态，定义共同的轮廓、方向、视角、描边、材质、光源、厚度、阴影与图文关系，制作少量代表母版，再扩展整套成员。不同职责的控件可以有不同形状和权重。

正式 icon 采用项目专属造型，不直接使用 Web/App 默认图库成品、emoji 或临时字符作为完成稿。SVG、矢量、程序化绘制和位图都可以使用；官方渠道标识与通用功能的识别语义仍需准确。

局部修改继承现有家族。规整页面中的 icon 保持相同方向，不突然引入倾斜或另一套透视；左右配对可以镜像几何，光源保持一致。

详见 [按钮与控件](skills/ke-game-ui/references/buttons.md)与[图标系统](skills/ke-game-ui/references/icons-and-surfaces.md)。

### 4. 所有 UI 输出前，纹理细节降低 35%

**目标是相对固定基准保留约 65% 的表面纹理细节。** 本次授权范围中的 UI 背景、面板、弹窗、按钮、icon、标签、槽位、边框和装饰都需要处理并检查。

| 要减少 | 要保留 |
| --- | --- |
| 颗粒、噪点、细小斑点、脏污 | 文字、数字、标识与必要对比 |
| 细密木纹、纸纤维、拉丝与碎裂纹 | 主体轮廓、主要纹路方向与材质身份 |
| 重复刻线、碎小划痕与微小起伏 | 图标语义、主要形体与状态标记 |
| 密集细高光、碎反射与无关小亮点 | 大块明暗、统一光源、必要厚度与投影 |

基准与执行边界：

- **已有稿件：** 对照本次简化前的有效原稿或参考。
- **新建无原图：** 先定义材质细节预算，直接按 65% 目标制作，无需先生成繁杂初稿。
- **已经简化：** 后续成员、状态与修订继续使用同一基准，不能每次再乘 0.65。只有用户明确要求“再降低 35%”时，才建立追加调整基准。
- **原本无纹理：** 保持无纹理，不为了比例先添加细节。
- **不能替代：** 整图模糊、降分辨率、缩小文字、全图调灰或整体透明度变成 65%，都不等于纹理减量。
- **如实验收：** 能计量的密度或数量记录实际参数；生成图和手绘图以同尺度对照检查设计目标，不宣称精确测得整图复杂度下降 35%。

完整要求见 [纹理细节规则](skills/ke-game-ui/references/texture-detail.md)。

### 5. 保留业务，按交付阶段验证

改版前记录功能、文案、数据、状态、渠道、退出路径和视觉锁定项；参考其他游戏时，只借鉴明确选取的视觉处理，不带入其货币、奖励或玩法条件。

文字设计核对字体来源、单位、字号、行高、断行与真实显示尺度。实现阶段继续检查输入、热区、状态转换、遮罩、保存、返回与业务回调。静态检查、用户视觉确认、运行验证分别记录。

### 6. 结构化规格、多屏闭环与外部参考协同

- **渐进上下文纪律（共识 → 规格 → 按需看图）**：参考多张截图或外部参考库时，先提炼结构／流程共识摘要并沉淀结构化规格，仅在需要判断材质、造型或视觉验收时按需看图，避免无关截图稀释当前风格。
- **机器可读规格（`ui-spec.json`）**：整屏新建、大改版或跨 Agent 工程交接时，可按需输出包含 `designTokens`、`uiTree`（区分全屏／覆盖层、拇指热区与显式 `N/A` 留空槽位）、`nineSlice` 与 `stateMachine` 的结构化规格；局部小改无须填写完整 JSON。
- **多屏闭环节拍（`screen-flow.md`）**：跨屏路径按节拍记录所在屏幕／覆盖层、玩家意图、当前主操作与可用条件、异常分支与关闭／暂停契约，确保主焦点随当前可执行拍正确切换。
- **可选外部 UI 参考 MCP 净化**：若宿主已接入 GamRef 等游戏 UI 参考 MCP，先拉取结构共识与流程规格，强制归类为“其他游戏结构参考”，剥离外部配色、货币与文案后再按本 Skill 规则重建（非强依赖，未配置时照常工作）。

详见 [结构化规格与多屏流程](skills/ke-game-ui/references/structured-specs-and-flows.md)。

### 7. 设计线出 HUD 总表，实现线 100% 切图对账落地

- **设计线必出 HUD 总表**：调用 `ke-game-ui` 生成设计图时，首次／整屏／换风格或尚无确认总表时默认必须同时输出“目标效果图 + 无动态文字可净切的全游戏 HUD 组件总表 + 含 `bbox` 与 `hudKit` 的 `ui-spec.json`”；已有确认总表时局部改图只增量补件。详见 [HUD 组件总表规范](skills/ke-game-ui/references/hud-kit-sheet.md)。
- **实现线零自由发挥**：工程还原阶段调用 `ke-game-ui-impl`（[SKILL.md](skills/ke-game-ui-impl/SKILL.md)），禁止退化成纯色矩形或 emoji，先拆透明净件并配置九宫格／三宫格，再用脚本量测 `bbox` 与色值还原布局，最后强制截取同比例运行图与设计图做 6 维并排对账，未通过前禁止交付。

## 每次 UI 任务都加载

把下面片段加入游戏项目实际使用的 `AGENTS.md` 或等价规则入口，并保留原有项目要求。若工具需要明确路径，补充本机真实的 Skill 位置。

```text
设计或改版游戏 UI 时，调用 ke-game-ui 并读取其 SKILL.md；按设计图编写运行界面代码时，调用 ke-game-ui-impl。
先判断新建、主动诊断、延续修改或换风格，再读取实际存在且仍有效的项目档案。
没有现成 UI 或档案时，从玩法、需求和风格输入开始，不要求用户先补齐文档。
用户只觉得整体不对时，主动识别主色与问题，自主重配未锁定颜色。
未指定色系时采用轻柔克制的配色，让大面积颜色安静，关键信息清楚。
先明确本屏主操作与可用条件，收敛背景和次要操作，再适度突出主按钮的相对饱和感。
联合面积、明暗、周围颜色与状态检查整屏平衡；不把广告等某类功能永久设为最艳。
记录功能、内容、状态、视觉锁定项与可改项，按当前授权范围执行。
按钮与 icon 按家族设计；局部任务继承有效母版，不直接使用 Web/App 默认图库成品。
所有 UI 输出前，纹理细节相对固定基准降低 35%，保护文字、语义和必要明暗。
已经简化的母版维持原目标，不重复连乘；无纹理区域保持无纹理。
首次／整屏／换风格生成设计图时必须同步产出无动态文字可净切的全游戏 HUD 组件总表（已有确认总表时仅增量补件），并输出含 bbox 与 hudKit 的 ui-spec.json。
实现阶段使用 ke-game-ui-impl 严禁纯色块／emoji 替代美术原稿，必须挂载透明切件并执行运行截图逐区并排对账。
多参考或外部 UI 参考 MCP 遵循“共识 → 规格 → 按需看图”，剥离外部画风与业务数据后按本项目规格落地；整屏或多屏任务可按需沉淀结构化规格与节拍流程。
给下游实际传递相关规则、具体参数、目标图和参考图及其用途。
按本次阶段验收；工程或规范任务完成后更新相应项目档案。
```

安装 Skill 和写入项目规则会提供调用依据，但不保证每个宿主、每次模型调用都会自动执行。需要稳定加载时，由开发工具的任务路由显式读取；检查读取记录、传递内容和实际产物。

## 规范索引

仓库根目录的 README 是安装与使用说明；设计线 `skills/ke-game-ui/` 共 22 个文件，实现线 `skills/ke-game-ui-impl/` 共 9 个文件。

### 设计线：`skills/ke-game-ui/`（22 个文件）

| 文件 | 职责 |
| --- | --- |
| [SKILL.md](skills/ke-game-ui/SKILL.md) | 总入口、模式判断、按需加载、执行与验收流程 |
| [style-intake.md](skills/ke-game-ui/references/style-intake.md) | 新建、主动诊断、改版、换风格与参考图角色 |
| [color-system.md](skills/ke-game-ui/references/color-system.md) | 主色提取、克制配色、操作饱和度层级、整屏平衡与可读性 |
| [texture-detail.md](skills/ke-game-ui/references/texture-detail.md) | 纹理细节降低 35% 的基准、范围和验收 |
| [layout.md](skills/ke-game-ui/references/layout.md) | 整体布局、关注顺序、HUD、拇指热区、显式 `N/A` 空槽位与容器 |
| [buttons.md](skills/ke-game-ui/references/buttons.md) | 按钮家族、入口、工具、渠道和状态控件 |
| [icons-and-surfaces.md](skills/ke-game-ui/references/icons-and-surfaces.md) | 专属 icon、承托、方向、视角与材质一致性 |
| [information.md](skills/ke-game-ui/references/information.md) | 状态、数值、说明与图解教程 |
| [popups.md](skills/ke-game-ui/references/popups.md) | 弹窗类型、结构、遮罩与退出行为 |
| [typography.md](skills/ke-game-ui/references/typography.md) | 字体、字号、单位、行高、断行和小屏验证 |
| [hud-kit-sheet.md](skills/ke-game-ui/references/hud-kit-sheet.md) | 首次／整屏／换风格必出全游戏 HUD 组件总表与增量补件规范 |
| [generator-handoff.md](skills/ke-game-ui/references/generator-handoff.md) | 向图像工具或下游模型传递完整设计任务与 HUD 总表要求 |
| [runtime-handoff.md](skills/ke-game-ui/references/runtime-handoff.md) | 可交互实现、资源拆分、组件与工程交接 |
| [structured-specs-and-flows.md](skills/ke-game-ui/references/structured-specs-and-flows.md) | 渐进上下文纪律、机器可读规格、多屏节拍流程与外部参考 MCP 协同 |
| [project-integration.md](skills/ke-game-ui/references/project-integration.md) | 开发工具接入、项目事实与通用规则的维护 |
| [project-style.md](skills/ke-game-ui/assets/templates/project-style.md) | 项目风格记录模板 |
| [screen-brief.md](skills/ke-game-ui/assets/templates/screen-brief.md) | 单屏或复杂改版简报模板 |
| [screen-flow.md](skills/ke-game-ui/assets/templates/screen-flow.md) | 多屏闭环流转节拍模板 |
| [ui-spec.json](skills/ke-game-ui/assets/templates/ui-spec.json) | 机器可读 UI 规格模板（含 `bbox`、`hudKit`、令牌、UI 树、九宫格、状态机） |
| [review-checklist.md](skills/ke-game-ui/assets/templates/review-checklist.md) | 按交付阶段选择的验收模板 |
| [openai.yaml](skills/ke-game-ui/agents/openai.yaml) | 适用宿主的展示与调用元数据 |
| [icon.svg](skills/ke-game-ui/assets/icon.svg) | Skill 展示图标，不是游戏项目的 icon 套件 |

### 实现线：`skills/ke-game-ui-impl/`（9 个文件）

| 文件 | 职责 |
| --- | --- |
| [SKILL.md](skills/ke-game-ui-impl/SKILL.md) | 实现线总入口、四条施工铁律与 5 步还原流水线 |
| [asset-slicing-and-nineslice.md](skills/ke-game-ui-impl/references/asset-slicing-and-nineslice.md) | HUD 总表拆图、去底防白边、九宫格／三宫格／等比模式校验 |
| [layout-fidelity.md](skills/ke-game-ui-impl/references/layout-fidelity.md) | 归一化 `bbox` 量测、锚点比例、采样字色描边与 `N/A` 留空保护 |
| [engine-binding.md](skills/ke-game-ui-impl/references/engine-binding.md) | Cocos Creator 3.x / Unity UGUI / Web & PixiJS 真实挂载与业务数据绑定 |
| [visual-diff-gate.md](skills/ke-game-ui-impl/references/visual-diff-gate.md) | 运行截图 vs 原设计图 6 维并排对账门禁与强制返工闭环 |
| [impl-handoff-checklist.md](skills/ke-game-ui-impl/assets/templates/impl-handoff-checklist.md) | 施工前 `bbox` 与切件映射核对表 |
| [impl-diff-report.md](skills/ke-game-ui-impl/assets/templates/impl-diff-report.md) | 逐轮截图并排视觉对账与返工报告模板 |
| [openai.yaml](skills/ke-game-ui-impl/agents/openai.yaml) | 实现线 Skill 展示与调用元数据 |
| [icon.svg](skills/ke-game-ui-impl/assets/icon.svg) | 实现线 Skill 展示图标 |

## 项目档案放在哪里

Skill 保存通用执行方法，具体游戏的事实保存在项目中。项目已有等价目录时沿用现有结构；新项目从当前任务建立首份记录即可。

| 建议位置 | 内容 |
| --- | --- |
| `docs/ui/PROJECT_STYLE.md` | 项目身份、配色职责、造型、材质、字体与确认范围 |
| `docs/ui/REFERENCES.md` | 图片位置、来源、用途、借鉴点和确认状态 |
| `docs/ui/TYPOGRAPHY.md` 或已有令牌文件 | 真实字体、字号、单位、行高和验证记录 |
| `docs/ui/patterns/` 或已有组件规范 | 按钮、icon、弹窗、说明等项目约定与母版 |
| `docs/ui/screens/` 或已有单屏目录 | 页面内容、行为、不变量与局部决策 |
| `docs/ui/specs/`（可选） | 结构化 `*.ui-spec.json` 规格文件 |
| `docs/ui/flows/`（可选） | 多屏闭环节拍流程文档 |

项目风格、单屏简报、多屏流程、结构化规格和验收模板已附在 `assets/templates/`，按需使用。以上项目档案不会因为安装 Skill 自动生成，也不要求每次局部修改填写完整模板。

## 能力边界

这是以 Markdown 为主的设计工作流，不附带游戏引擎组件、图像生成服务、成套游戏图标资源或自动安装钩子。效果图生成需要宿主可用的图像能力；工程实现与交互验证需要可访问的项目和运行环境。

它指导模型按实际输入完成工作。静态图不能证明真实触控、复制、分享、保存、适配或性能已经通过；同样，提示词写了百分比不代表纹理已经处理并验收。

## 版本要点

| 版本 | 变化 |
| --- | --- |
| v1.7 + impl v1.1 | 基于 58 个真实游戏 UI 项目实战复盘全面加固：设计线补充单屏满屏（禁网页滚屏）、顶栏固定状态与动态条避胶囊分层、多状态条动态堆叠、底部操盘边距、按钮图文上下左右居中＋等高＋微圆角一致（防菱形）、激励视频带视频 icon、黑白灰骨架自检、跨主题隔离、字体版权与系统字分工、胜负结算分化与演出节奏；实现线补充图码分工表、外边界 BFS 抠底与封闭孔洞清理、2.5D 公切线边界、DPR 防模糊、移动端触控与双指缩放防坑、以及“最新无缓存构建 + 移动模拟视口”视觉对账硬门禁 |
| v1.6 + impl v1.0 | 设计线 `ke-game-ui` 新增“首次／整屏／换风格生图必出无文字可切图的全游戏 HUD 组件总表（已有确认总表时增量补件）”，`ui-spec.json` 补齐 `bbox` 与 `hudKit` 索引；新增独立实现线 Skill `ke-game-ui-impl`（v1.0），强制拆透明净件、九宫格、脚本量测 `bbox` 与运行截图 6 维并排对账返工 |
| v1.5 | 引入“共识 → 规格 → 按需看图”渐进上下文纪律；新增机器可读 `ui-spec.json` 模板（设计令牌、UI 树、显式 `N/A` 空槽位、九宫格、状态机）与多屏节拍模板 `screen-flow.md`；补充拇指热区／全屏与覆盖层约束，以及可选外部 UI 参考 MCP 净化协同协议 |
| v1.4 | 明确本屏主操作与可用条件；先收敛背景和次操作，再适度提高主按钮的相对饱和感；加入整屏平衡、广告状态与条件、共享主次变体及下游交接和验收 |
| v1.3 | 将纹理细节降低 35% 加入总流程、分类规范、交接和验收；明确固定基准、保护项、无纹理区域及已简化母版不叠乘 |
| v1.2 | 强化默认轻柔配色、用户表达模糊时的主动诊断与主色识别；建立成套按钮和项目专属 icon 的制作与检查流程 |

