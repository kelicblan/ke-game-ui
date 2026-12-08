# 引擎落地与数据绑定规范

按目标工程真实技术栈挂载切图与交互，不引入与当前工程冲突的 UI 框架，也不把静态效果图铺底充当运行界面。

## 1. 三大常见引擎／运行时忠实还原清单

### Cocos Creator 3.x

- **画布适配**：核对 `Canvas` 设计分辨率与 `Fit Width / Fit Height` 策略；边缘 HUD 节点挂载 `Widget` + `SafeArea` 避让平台胶囊与刘海。
- **九宫格／三宫格**：在 `.meta` 或 Inspector 中配置 `borderTop / borderBottom / borderLeft / borderRight`（注意与源图像素一致），`Sprite.type` 设为 `SLICED`，并设置 `sizeMode = CUSTOM`；等比图标保持 `sizeMode = TRIMMED` 或按容器等比缩放。
- **进度条**：使用 `ProgressBar` 或遮罩 `Mask` + 独立 `Track` / `Fill` 切图，避免用整条缩放把圆角端帽拉尖。
- **文字效果**：还原设计图的 `LabelOutline`（描边色与宽度）和 `LabelShadow`，使用项目真实字体资源；禁止仅用系统裸字体。
- **交互状态**：`Button.transition` 按设计采用 `SPRITE`（挂载 normal/pressed/disabled 切件）或搭配轻微克制缩放反馈，禁用态同步切至设计对应的灰化／禁用变体。

### Unity (UGUI)

- **画布适配**：核对 `CanvasScaler`（`Scale With Screen Size`、参考分辨率及 Match 权重）与安全区脚本。
- **九宫格**：在 Sprite Editor 设置 `Sprite.border`（注意 Unity 顺序为 **`Vector4(Left, Bottom, Right, Top)`**），`Image.type = Image.Type.Sliced`；图标设 `Image.preserveAspect = true`。
- **进度条**：`Image.type = Filled`（或 `Sliced` 配合 `Slider.fillRect`），轨道与填充分离，外框置于最上层。
- **文字效果**：使用 `TextMeshProUGUI` 与对应字体资产，通过材质预设或组件参数还原描边（Outline）与投影（Underlay），保持与设计图同色调。

### Web / H5 / Canvas / PixiJS

- **容器与真机清晰度（DPR 防模糊）**：按设计稿宽高比建立等比缩放舞台（`aspect-ratio` + 安全区视口适配）；自定义 Canvas / 小游戏物理画布按 `min(window.devicePixelRatio || 1, 2)` 倍率与准确逻辑窗口尺寸初始化并同步文字渲染分辨率，防止真机画面与字体发虚；通过脏矩形／按需重绘与首包本地资源控制加载时间（目标 `<= 3s`）及帧率稳定。
- **切图与九宫格**：DOM 层使用 `border-image-source` + `border-image-slice: top right bottom left fill`（或 `9-slice` SVG/Canvas）；PixiJS v8 使用 `NineSliceSprite` 并传入实测 `leftWidth / topHeight / rightWidth / bottomHeight`。
- **严禁业务 UI 库充数**：禁止用 Ant Design / Element Plus / Tailwind 默认白底圆角按钮直接替代设计图中的游戏按钮与弹窗面板；图标必须使用切出的 SVG/PNG 专属资源，禁止用 emoji。

## 2. 移动端触控、真机交互与平台防坑清单

| 常见故障 | 强制工程对策 |
|---|---|
| 摇杆方向反转、按键太贴边难按 | 核对摇杆水平拖拽矢量符号；左下摇杆与右下功能键距屏幕边缘与底边保留舒适操作内边距 |
| 拖动地图／技能冷却水按着按着突然失灵 | 完整监听 `pointercancel / touchcancel / blur` 并强制释放输入锁定状态；避免全局拖拽与按钮事件互相吞噬 |
| 鼠标改触控后，作用点被手指挡住 | 喷射／放置／瞄准类操作把真实作用点相对触控点向上或侧向偏移，避免被手指遮挡 |
| 桌面滚轮可缩放、真机不能缩放 | 地图／法术树等缩放界面同时实现鼠标滚轮与真机双指捏合手势 |
| 按钮点击音效延迟 | 预加载常用 UI 点击短音效，在 `pointerdown` 瞬间触发而非等回调或延迟创建音频实例 |
| Web 渐变进度条在真机小游戏退化成纯灰 | 在目标小游戏真机（wx/tt）验证渐变、Shader 与 `Canvas/WebGL` 着色，不用真机不支持的滤镜特性 |

### Android / Jetpack Compose 专项避坑（适用时）

- **双层硬描边游戏字**：在 `Box` 内叠放同字号、同字重双 `Text`，底层设置 `Stroke(width, join = StrokeJoin.Round)` 外轮廓，上层铺纯白／奶油填充色。
- **AdaptiveIcon 加载兼容**：禁止直接对自适应图标调用 `painterResource(R.mipmap.ic_launcher)`，改用 `ContextCompat.getDrawable(...)?.toBitmap()?.asImageBitmap()`。
- **双面屏 ADB 抓主屏**：先 `dumpsys SurfaceFlinger --display-id` 确认主屏 ID 再 `screencap -d <displayId> -p` 存至 `/sdcard/` 后 `adb pull`（禁止在 PowerShell 用 `> out.png` 重定向破坏二进制 PNG）。

## 3. 状态机与真实业务绑定（防假界面）

| 检查点 | 施工要求 |
|---|---|
| 动态文案与数值 | 替换设计图中的示例文字／假数字，绑定真实玩家状态、背包数量、价格、倒计时与关卡 ID |
| 交互状态机 | 落实 `normal / pressed / disabled / busy / selected / locked / insufficient / claimed`；不可用或已领取时必须反映真实状态，不得保留虚假可点击高亮 |
| 弹窗契约 | 还原背景半透明压暗遮罩、点击遮罩是否可关闭、返回键／关闭 `X` 路径与局内暂停状态 |
| 触控热区 | 小图标或关闭按钮视觉轮廓较小时，通过透明父容器扩大触控热区，但不得与相邻按钮热区重叠 |
| 广告与购买按钮 | 保留真实广告标识、奖励条件与二次确认，不伪造未触发的“领取成功”反馈 |
| 过场与加载页统一 | 排查全项目场景切换过场（如旧版纯黑/纯色底＋“加载中…”浮字），统一复用游戏主加载页（Web 端复用 DOM 加载层，小游戏/原生端提供同风格 Canvas 兜底），严禁残留纯色文字过渡页 |
| 长列表与滚动引导 | 多分类货架/商店列表优先采用全量连续动态列表＋左侧分类锚点定位（避免单分类单页让玩家误以为无后续商品）；用克制的动态滑动提示胶囊替代常驻滚动条；新交互区可配轻量呼吸引导并避开装饰线 |
| 全屏特效协调性 | 同步检查旧版开奖/稀有度全屏演出，避免高亮度旋转光束或刺眼白光破坏新界面明暗平衡，优先改用克制的粒子庆祝效果 |
| 术语与文案全链路同步 | 变更任意导航、按钮或模块名称（如“强化”→“升级”）时，必须全项目递归检索语言包、子界面角标、弹窗标题、飘字与硬编码字符串同步更新，禁止只改主入口漏改其余位置 |
