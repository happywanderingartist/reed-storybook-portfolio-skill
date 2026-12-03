---
name: reed-storybook-portfolio-system
description: Reed 个人作品集（9 屏绘本长卷）的设计与工程系统。V5 起以「完整设计方案 V4」+「渐进式披露系统 V5」为唯一设计依据，Shopify Editions 只作明暗节奏与留白气量的借鉴。保留本仓库的工程层（starter CSS/JS、GSAP、verify.mjs 验收脚本）与全部参考资产。
---

# Reed Storybook Portfolio System（V5.0）

> **本仓库分两层，看的时候别混：**
>
> | 层 | 内容 | 状态 |
> |---|---|---|
> | **工程层** | `assets/starter/`（CSS token、3D 舞台、动效 JS、GSAP vendor、字体）、`scripts/verify.mjs`、`scripts/scaffold.mjs` | **可用**，是本仓库的核心价值 |
> | **设计层** | 视觉方案、字阶、版式、参考标注 | **以 `references/09-design-spec-v4.md` 与 `references/10-progressive-disclosure-v5.md` 为准** |
>
> 设计层在 V4 之前由本文件直接规定，那些规定**已作废**（原因见下）。V4/V5 是外部产出的完整方案，本仓库负责把它们落地成代码。

---

## 一、V4 之前的三条规定已作废

这三条是上一版 SKILL.md 写的，照做会直接做错。

### 1.1 「剧场主图优先直接引用仓库原图」——作废

原写法：

> 剧场主图防瞎画铁律：优先直接引用 `assets/refs/images/` 的原图……严禁自行改画成暗黑地牢

**问题**：这条导致把参考图当成品背景直接铺上去。参考图自带文字、水印、界面元素（17 张里有 8 张），铺上去等于把别人的排版一起搬过来。`01_gate_of_heaven.jpg` 上有 "THE GATE OF HEAVEN" 巨字和 PARENTAL ADVISORY 标签；`08_emochi_couch.jpg` 右下角有 `mehmetgeren.design` 水印。

**改为**：参考图只提供**构图、配色、光影、运动**四类样板，画面一律重绘。每张参考图都要写清「提取什么」和「不要什么」。

### 1.2 「直接沿用 Shopify 的 tokens.css 字体」——作废

原写法：

> 复用 Shopify 成熟 CSS 基础：直接沿用 `assets/starter/css/tokens.css` 的色阶、字体回退与安全边距

**问题**：`tokens.css` 的字体栈以 `NeueMontreal` 领衔，这套字体只有拉丁子集（`NeueMontreal-Bold.woff2` 24KB / `HWCigars-Regular.woff2` 30KB / `ImperialScript-Regular.woff2` 15KB，全是拉丁）。中文站用这套字体，中文会全部落到系统默认——Windows 上是中易宋体，小字号下笔画断裂。

`tokens.css`（V4.6）已加了 CJK fallback（`"PingFang SC", "Noto Sans SC", "Microsoft YaHei"`），比早期 baseline 好，但**仍然只是 fallback**，中文没有自己的设计字体。

**改为**：

| 角色 | 字体 |
|---|---|
| 中文正文 | 思源黑体 / Noto Sans SC，Regular 400 |
| 中文标题 | 思源宋体 / Noto Serif SC，SemiBold 600 / Bold 700 |
| 拉丁与数字 | Inter（可变字体），400 / 500 |
| 巨字封面 | 思源宋体 Black 900 |

字体栈写法（Inter 放最前，数字英文优先命中 Inter，中文自动落思源黑体）：

```css
:root {
  --font-body:    Inter, "Noto Sans SC", "Source Han Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif;
  --font-display: "Noto Serif SC", "Source Han Serif SC", "Songti SC", STSong, SimSun, serif;
  --font-num:     Inter, "Noto Sans SC", sans-serif;
}
```

**Shopify 值得借鉴的只有明暗节奏和留白气量。**

### 1.3 「必读 `reed_portfolio_final_blueprint.md`」——该文件不存在

上一版 SKILL.md 的 Phase 1 要求先读 `assets/refs/docs/reed_portfolio_final_blueprint.md`。**这份文件在仓库里没有**——`assets/refs/docs/` 只有两份：

- `portfolio_copy_v22_final.md`（25KB，唯一合法正文来源）
- `reed_inspiration_archive_and_breakdown.md`（49KB，参考图与源站链接总表）

必读步骤无法执行。**改为读 `references/09-design-spec-v4.md`**（完整设计方案，含逐屏版式）。

---

## 二、设计层：两份手册

| 手册 | 管什么 |
|---|---|
| `references/09-design-spec-v4.md` | 字体、九级字阶、三种栏宽、8px 基线、配色与三档透明度、全站一套组件、动效系统、导航、转场、图层拆分、九屏逐屏版式、参考标注与勘误 |
| `references/10-progressive-disclosure-v5.md` | **哪些文字收起来、怎么收、展开动效**（三层披露结构） |

**冲突时以 V5 为准**（它管的是 V4 没写的那一层）。V5 不改 V4 的任何排版数值。

### 2.1 必改的两个数值（V4 附录 C，实测得出）

按 V4 规格做出预览后实测发现的两处规格错误，**照原规格做会直接做错**：

| 项 | 原规格 | 改为 | 原因 |
|---|---|---|---|
| 左侧罗马数字目录位置 | 距左 42px | **距左 14px** | 内容容器边距也是 42px，罗马数字会压在正文左边缘和数据条第一列数字上。原值抄自 Instrument `--side-spacing`，但 Instrument 侧栏是独立一列（`--sidebar-w: 13.9%`），本站没有 |
| 首屏 `perspective` | 950px | **2200px** | 层深跨度 z:-480 → +900 = 1380px，大于 950px。`fg` 前景层（z:+900）静止时完全不可见，被推到相机贴脸位置推出画外 |

配套规则：

- 相机推进量必须小于 perspective：**`translateZ(0 → 1100px)`**
- 近层补偿：z 值大的层会被透视放大（z:+900 在 perspective:2200 下放大 1.69 倍），用 `transform: translateZ(900px) scale(.6)` 抵消——scale 抵消放大，屏幕位置≈原始定位，z 值仍生效（相机推进时位移最大）

### 2.2 渐进式披露：三条底线

V5 的完整规格见 `references/10-progressive-disclosure-v5.md`，这里只列不能违反的三条：

1. **核心数字、可到岗时间、意向方向、邮箱必须第一眼可见。** 藏起来不叫节省文字量，叫隐瞒。
2. **收起态必须显示条目计数**（`具体做法 · 3 项`），展开入口的字面必须说明里面是什么。标签不说明内容的折叠会迫使读者全部展开，比直接显示更慢。
3. **最多两层嵌套。** 屏内区块一层，抽屉一层，抽屉里不再有折叠。

实现要点：L1/L2 用原生 `<details>` + `::details-content` + `interpolate-size: allow-keywords`（零 JS、键盘与 ARIA 免费、SEO 友好）；L3 用 `<dialog>` + `showModal()`（焦点陷阱与 Esc 原生）。

---

## 三、4 阶段标准操作流

### Phase 1｜开工前必读

1. `references/09-design-spec-v4.md`（完整设计方案，含逐屏版式与参考标注）
2. `references/10-progressive-disclosure-v5.md`（披露系统）
3. `assets/refs/docs/portfolio_copy_v22_final.md`（**唯一合法正文来源**，文字、数字、表格、原链 100% 保留）
4. `assets/refs/docs/reed_inspiration_archive_and_breakdown.md`（参考图与源站链接总表）

**再看视觉与动效素材**：

- `assets/refs/images/`（17 张核心定调图）
- `assets/refs/pins/`（39 张）、`assets/refs/motion_pins/`（45 张）、`assets/refs/batch3_pins/`（32 张）、`assets/refs/uploaded/`（21 张）
- `assets/refs/motion_videos/`（4 段 `.mp4` 原版动效，**必须逐秒看完再写动效**）

**参考图的用法**（V4 §0.2）：

| 参考图是 | 参考图不是 |
|---|---|
| 构图样板：主体在哪、留白在哪、视线怎么走 | 可直接使用的素材 |
| 配色样板：色相、明度、对比关系 | 可以抠出来贴上去的图 |
| 光影样板：光源方向、色温、软硬 | 成品背景 |
| 运动样板：节奏、缓动、先后顺序 | 逐像素复制的对象 |

**17 张里有 8 张自带文字/水印/界面元素，一律不提取**——逐张清单见 `references/09-design-spec-v4.md` §0.2。

### Phase 2｜逐屏设计

每屏先定三件事，再写代码：

1. **明暗**（九屏必须相邻不同，见 V4 §1.4 表）
2. **栏宽组合**（1280 满宽 / 680 正文 / 480 引文 / 840 宽图，同屏交替形成错落感）
3. **哪些文字常驻、哪些收进披露结构**（V5 §0.1 / §0.2）

**组件全站只有一套**（V4 §1.5）：卡片无圆角无阴影无描边、按钮 1px 描边 + hover 反色、表格只有横线、图片直角无框、图标 1px 线性 16px、禁 emoji。**九屏里出现第二种卡片样式就算不合格。**

### Phase 3｜分步写码

**严禁一次生成全站。** 分 5 步：

| 步 | 内容 |
|---|---|
| Step 0 | 总纲领：字体栈、字阶、栏宽、8px 基线、三档透明度、导航、转场、`interpolate-size` |
| Step 1 | 第 1 屏（3D 穿门）+ 第 2 屏（圆章目录）+ 左侧罗马数字轨 |
| Step 2 | 第 3 屏（个人概览 + 单向空间）+ 第 4 屏（播客） |
| Step 3 | 第 5 屏（AI 新榜）+ 第 6 屏（START）+ 第 7 屏（HUG） |
| Step 4 | 第 8 屏（双拆解）+ 第 9 屏（联系我） |
| Step 5 | 全站通检：文案完整性、60fps 滚轮、响应式、披露结构验收 |

工程层直接复用：

- `assets/starter/css/`：`tokens.css`（色阶/间距/缓动/时长）、`layout.css`（12 栏与容器）、`stage3d.css`（3D 舞台）、`cinema.css`（剧场）、`details.css`
- `assets/starter/js/`：`stage3d.js`、`motion.js`、`cinema.js`、`hero-intro.js`、`details.js`、`ambient-director.js`、`cinematic.js`
- `assets/starter/vendor/gsap/`

**改 `tokens.css` 的字体段**（§1.2），其余 token 可沿用。

### Phase 4｜工程验收

1. `node scripts/verify.mjs <项目目录>`（HTML 结构、Style Guards、字体与透明度资源）
2. 在 `1280×800` 与移动端实际滚动检查：

**基础**
- [ ] 零控制台报错
- [ ] 无横向溢出（`scrollWidth == innerWidth`）
- [ ] 左栏罗马数字在亮/暗背景上均可读，滚动经过深浅边界时自动换色
- [ ] 无大面积 CSS `filter: blur()`（滚轮会卡）
- [ ] `overflow` 一律用 `clip`，不用 `hidden`（`hidden` 会破坏 `sticky`）
- [ ] 全部 `01–07` 文案一字不漏

**披露结构（V5 §4.3）**
- [ ] 拔掉 JS 后所有 `<details>` 仍可展开
- [ ] Tab 能到每个 `summary`，Enter / Space 能展开，焦点环可见
- [ ] 抽屉三种方式都能关（按钮 / backdrop / Esc），关闭后焦点回到触发元素
- [ ] 核心数字、可到岗时间、意向方向、邮箱没有被收进任何折叠
- [ ] 每个折叠的收起态都有条目计数
- [ ] 展开入口字面说明了内容（不出现「更多」「详情」这种空词）
- [ ] 嵌套不超过两层
- [ ] 被收起的文字存在于 DOM 里，不是点击时加载
- [ ] 开启「减少动效」后所有展开变成瞬间完成

---

## 四、动效参考

### 4.1 本仓库打包的原版视频

| 文件 | 提取什么 |
|---|---|
| `01_108supply_loop.mp4` | 圆章公转的节奏、中央章放大的时机、头像反向自转保持正立 |
| `02_alethia_3d_scroll.mp4` | 前景加速向两侧退散 + 核心体向镜头冲刺的飞翔质感 |
| `03_9to5_publication.mp4` | 项目图展台 `16° → 0°` 翻平的节奏 |
| `04_gsap_timeline_swap.mp4` | 暖金高光依次扫过的节奏 |

**注意**：圆章目录的原版是 108.supply Liquid Cycle（`https://108.supply/motion/liquid-cycle`），本仓库未打包该视频。建议单独下载 `02b_liquid_cycle_main_example.mp4`（2160×2880、60fps、14.35s）后逐秒对照。

### 4.2 外部动效源站

做动效前先看原站，禁止凭空猜：

- **GSAP Showcase**（节奏感）、**Site of the Site**（个性作品集）、**Who Worst Star**（意料之外的创意）、**CSS Design Awards**（排版体验完整度）、**Motion Sites**（动态网页与 AI 提示词）、**Exercise**（按风格锁方向）、**Landing Love**（整页录屏看滚动转场与 Details 导航细节）、**Frame a Gallery**（真实作品集主次排版）、**Recent**（海报配色）
- **Codrops**：`SVGMaskScrollTransition`（SVG 百叶窗遮罩）、`RelightingImages`（深度图重打光）、`ScrollTextMotion`（标题逐行裁切聚焦）
- **GSAP Flip**：`https://gsap.com/community/docs/v3/Plugins/Flip`（共享元素布局过渡，用于抽屉）
- **Vercel pricing FAQ**：`https://vercel.com/pricing`（原生 `<details>` 展开动画的生产实现）

### 4.3 缓动与时长

**全站只用一条缓动曲线**：`cubic-bezier(.73,.24,.68,.82)`（Instrument 实测 `--easing`）。不要随手写 `ease`、`ease-in-out`。

| 场景 | 时长 |
|---|---|
| L1/L2 展开 | `.25s` |
| L3 抽屉 Flip | `.55s`（旧内容淡出 `.14s`，新内容 `delay .32s` + `stagger .05s`） |
| 转场 | 绑定 `ScrollTrigger scrub: 1` |

**不要发明第四种时长。**

---

## 五、仓库文件索引

### 手册
- `references/09-design-spec-v4.md` — **完整设计方案 V4**（字体/字阶/栏宽/配色/组件/动效/导航/转场/图层/九屏逐屏版式/参考标注与勘误）
- `references/10-progressive-disclosure-v5.md` — **渐进式披露系统 V5**（三层披露结构/动效参数/逐屏改造清单/验收）
- `references/01-overturns-and-truth.md` — Shopify 反常识真相与实证基准
- `references/02-design-tokens.md` — 色阶、纸纹、折痕、字体与透明左栏 token（**字体段以 §1.2 为准**）
- `references/03-painting-and-layers.md` — 名画人物妆容、表情、道具混搭与多层抠图
- `references/04-motion-and-stage3d.md` — 3D 舞台、不对称呼吸周期与动作绑定动效
- `references/05-page-recipes-and-verification.md` — 12 栏阅读室、Mat-Board 装裱、中文密度与 Style Guards
- `references/06-storybook-scroll-and-motion.md` — 绘本长卷架构与原版动效复刻参数
- `references/06-extraction-and-skills-wiring.md` — 素材提取与 skill 接线
- `references/07-ai-studio-prompts.md` — AI Studio 分步施工指令
- `references/08-inspiration-scouting-and-extraction.md` — 十大灵感网站矩阵与四步素材提取法

### 脚本
- `scripts/verify.mjs` — 自动化规范与资源校验
- `scripts/scaffold.mjs` — 项目脚手架
- `scripts/extract-tokens.mjs` — token 提取

### 资产
- `assets/starter/` — CSS / JS / 字体 / GSAP vendor / demo 图
- `assets/refs/docs/` — 定稿文案与灵感资产总表
- `assets/refs/images/` — 17 张核心定调图
- `assets/refs/pins/` `motion_pins/` `batch3_pins/` `uploaded/` — 全量图库
- `assets/refs/motion_videos/` — 4 段原版动效视频

---

## 六、版本记录

| 版本 | 变更 |
|---|---|
| **V5.0** | 设计层改由外部 V4/V5 方案接管；作废三条旧规定（原图直铺 / Shopify 字体 / 必读不存在的蓝图文件）；新增披露系统；补两个实测必改数值（rail 14px、perspective 2200px） |
| V2.0 | 基于 Shopify Editions V4.7 迁移，9 页绘本长卷 + `01–07` 文案一字不差 + 首屏 3D 拱门 + 第 2 屏旋转圆章目录 |
