---
name: reed-storybook-portfolio-system
description: Storybook-scroll editorial portfolio design system built on the Shopify Editions quiet-luxury paper foundation, preserving its color/paper materiality, deadpan classical-meets-modern makeup/props, and character-action-bound motion while adding 3D multi-arch gate, 108™ split-axis directory, and verbatim magazine reading rooms.
---

# Reed Storybook Portfolio System（基于 Shopify Editions 完整继承 + 绘本长卷升级 V1.1）

> **注意**：本 Skill **完整保留**了 `shopify-editions-design-system`（V4.7）的全部 `references/01–05` 资产与规则（并未清空），并在下面把最核心的**色彩质感、人物妆容表情物品、动效与人物动作捆绑**全部显性固化到主入口中。

## 一、完整继承 Shopify Editions 的四大灵魂（不可丢失）

1. **色彩与纸面质感（Color & Materiality）**：
   - 主色阶严格锁定暖纸 `#dcdcd0`、阅读纸面 `#f7f7ee`、深墨正文 `#292919`、次级灰 `#5c5c4e`（暗场剧场过渡用 `#0c0e13 / #141821`）；
   - 全局叠加 `3%–4%` 极细 SVG `feTurbulence` 纸纹噪点、装帧中缝折痕与 `InvertedSobel (#FEFEEF)` 边缘光晕，保持高级印刷画册与油画肌理，严禁廉价塑料感与纯白 `#ffffff`。
2. **人物妆容、表情与物件混搭（Makeup, Deadpan Expression & Props）**：
   - 保留古典名画人物的**油画笔触妆容与沉静淡定神态（Deadpan）**——即使在做现代事（戴耳机、敲机械键盘、开白板会、解剖机器人），脸上也保持从容、专注、不夸张的微幽默；
   - 善用**画板、礼帽、蕾丝领、丝绸裙摆**与**现代手机、机械键盘、咖啡杯、痛包、玻璃微缩盆栽**自然混搭，材质必须融入同一套暖油画光影，绝不贴纸拼接。
3. **动效必须与「人物动作 / 手中物品」深度捆绑（Action-Bound Motion）**：
   - 动效不是无意义的背景乱飘，而要服务于人物正在做的动作与手中物件：
     - **维纳斯白板开会**：白板曲线随滚轮生长、桌面书本与纸页随 `4.7s / 6.3s` 不对称呼吸微动；
     - **戴耳机的珍珠少女**：声波环从耳机外侧缓慢脉冲扩散，头巾与耳环随鼠标产生微弱景深视差；
     - **抱银鼠的女子敲键盘**：屏幕微光呼吸闪烁，前景文稿随滚轮上浮；
     - **HUG 牧羊女与小树**：枝叶与露水随呼吸节奏轻摇微闪；
     - **杜普医生解剖机器人**：鼠标化作手术无影灯光束实时照亮医生镊子与机器人发光组件。
4. **静奢导航与排版纪律**：
   - 左侧 `13.5%` 透明无底框悬浮罗马数字目录（`background: transparent; mix-blend-mode: difference`）；
   - 横向防溢出用 `overflow-x: clip`（严禁 `overflow: hidden` 破坏 `sticky`）；严禁 SaaS 四宫格白卡片墙与大面积 `filter: blur()` 滚轮重绘。

## 二、绘本长卷与开篇结构规则

5. **开篇两屏仪式**：
   - **第 1 屏（3D 拱门光厅穿门 · `Aeterna` × `宴会VR`）**：`perspective: 900px` 四层纵深，古典拱门大厅内融入细白星轨与暖光束，标题落于底部留白处绝不挡画；
   - **第 2 屏（图 `18` 巨幅油画 × 发光旋转圆章目录）**：以巨幅暗调《抱银鼠的女子》铺底（融入 `JAN VAN EYCK` 龟裂肌理与 `sevenform®` 穿插字体），6 枚发光圆形名画徽章围绕中心圆环自动旋转公转，转至正中央的圆章自动放大高亮（徽章内头像始终保持正立），悬停停驻、点击直达对应章节。
6. **剧场与解释栏交替衔接（有画有字、绘本长卷）**：
   - 上半屏 `100vh` 整面大人物剧场（不堆正文）→ 圆角纸幕/SVG 百叶窗/飘浮物件平滑过渡 → 下半屏暖纸杂志解释栏（每页版式各有变化，严禁重复同一种左右分栏）。
7. **文案一字不差，清晰可见**：
   - `01–07` 全部真实文案、数据、表格与链接必须 100% 完整呈现在页面上，严禁删改或藏进点击弹窗。
8. **晨光画室与质感丝绒信封收尾**：
   - 终幕平滑回暖至日光暖白 `#f7f7ee`，配合重磅深酒红丝绒纹理信封（暖金浮雕火漆 `R`），点击 `rotateX(160deg)` 掀盖抽出厚棉纸邀请卡并一键复制邮箱。

## 三、完整细则与校验资产（均已完整保留在本仓库）
- `references/01-overturns-and-truth.md` ~ `05-page-recipes-and-verification.md`（原版 Shopify 色彩、材质、人物拆解、Stage3D、Mat-Board 装裱与校验脚本 `scripts/verify.mjs`）
- `references/06-storybook-scroll-and-motion.md`（绘本长卷、`108™` 1:1 参数与 Codrops 动效规范）
- `references/07-ai-studio-prompts.md`（Google AI Studio 分步施工模板）
