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

- **容器与缩放**：按设计稿宽高比建立等比缩放舞台（`aspect-ratio` + 安全区视口适配），避免宽屏拉扁或竖屏撑散。
- **切图与九宫格**：DOM 层使用 `border-image-source` + `border-image-slice: top right bottom left fill`（或 `9-slice` SVG/Canvas）；PixiJS v8 使用 `NineSliceSprite` 并传入实测 `leftWidth / topHeight / rightWidth / bottomHeight`。
- **严禁业务 UI 库充数**：禁止用 Ant Design / Element Plus / Tailwind 默认白底圆角按钮直接替代设计图中的游戏按钮与弹窗面板；图标必须使用切出的 SVG/PNG 专属资源，禁止用 emoji。

## 2. 状态机与真实业务绑定（防假界面）

| 检查点 | 施工要求 |
|---|---|
| 动态文案与数值 | 替换设计图中的示例文字／假数字，绑定真实玩家状态、背包数量、价格、倒计时与关卡 ID |
| 交互状态机 | 落实 `normal / pressed / disabled / busy / selected / locked / insufficient / claimed`；不可用或已领取时必须反映真实状态，不得保留虚假可点击高亮 |
| 弹窗契约 | 还原背景半透明压暗遮罩、点击遮罩是否可关闭、返回键／关闭 `X` 路径与局内暂停状态 |
| 触控热区 | 小图标或关闭按钮视觉轮廓较小时，通过透明父容器扩大触控热区，但不得与相邻按钮热区重叠 |
| 广告与购买按钮 | 保留真实广告标识、奖励条件与二次确认，不伪造未触发的“领取成功”反馈 |
