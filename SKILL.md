---
name: reed-storybook-portfolio-system
description: Mature storybook-scroll editorial portfolio design system migrated from Shopify Editions (V4.7). Preserves Shopify's quiet-luxury paper tokens, deadpan classical-meets-modern makeup/props, action-bound motion, and verify.mjs quality gates, while bundling 150+ curated reference images, .mp4 motion videos, and a 4-phase step-by-step execution workflow.
---

# Reed Storybook Portfolio System（V2.0 完整成熟版 · 基于 Shopify Editions 全面迁移）

> **核心定位**：整体保留 **Shopify Editions 的静奢纸面质感、色彩系统、人物妆容表情、道具混搭与工程验收纪律**，仅针对个人作品集升级为 **「9 页绘本长卷（有画有字、毫不突兀）」**、**「`01–07` 文案一字不差可见」** 与 **「第 1 屏 3D 拱门光厅 + 第 2 屏图 18 旋转圆章目录」**。

---

## 一、Skill 怎么用：4 阶段标准操作流（必须按顺序执行，严禁跳过）

### Phase 1｜开工前必读素材与网站（未读完严禁写代码）
1. **先读文案与定稿方案**：
   - `assets/refs/docs/portfolio_copy_v22_final.md`（**唯一合法正文来源**，所有文字、数字、表格、原链必须 100% 保留）
   - `assets/refs/docs/reed_portfolio_final_blueprint.md`（9 页绘本长卷每页画面、人物、排版与动效衔接）
   - `assets/refs/docs/reed_inspiration_archive_and_breakdown.md`（130+ 张参考图与全部源站/Behance/Dribbble/Pinterest 链接总表）
2. **再看本仓库打包的视觉图库与动效视频**：
   - 精选主图：`assets/refs/images/`（17 张核心定调图，含 `01_pin17_aeterna_hall.png`、`01_up03_banquet_vr.png`、`02_pin18_rotating_medallions.png`、`05_up08_working_crt.png`、`05_sevenform_type.png`、`05_jan_van_eyck_cracked.png`）
   - 全量图库：`assets/refs/pins/`（39 张）、`assets/refs/motion_pins/`（45 张）、`assets/refs/batch3_pins/`（32 张）、`assets/refs/uploaded/`（21 张）
   - **必须先逐秒观看 `assets/refs/motion_videos/` 的 4 段 `.mp4` 原版动效视频**（`01_108supply_loop.mp4`、`02_alethia_3d_scroll.mp4`、`03_9to5_publication.mp4`、`04_gsap_timeline_swap.mp4`），严禁未看视频就瞎猜动效。
   - **剧场主图防瞎画铁律**：优先直接引用 `assets/refs/images/` 的原图（如 `01_gate_of_heaven.jpg` 明亮蓝天石柱大门、`03_venus_whiteboard.jpg` 亮堂会议室维纳斯白板），严禁自行改画成暗黑地牢；如需 AI 重绘第 6–8 幕，必须严格遵循 `reed_portfolio_final_blueprint.md` 附带的中英文逐像素生图提示词。
   - **中文字阶铁律（禁止字小没重点）**：正文统一 **`17px`**（行高 `1.9`），衬线大标题 **`36–48px`**，核心大数字 **`56px` 直接落暖纸**（配细线分隔，严禁套 4 个方框白卡片），重点金句配左侧 `2px` 竖线引文块与暖金下划线。
3. **必参考的外部网站与动效源站**（完整检索与提取手册见 `references/08-inspiration-scouting-and-extraction.md`，做动效前先看原站，禁止凭空猜）：
   - 十大灵感与动效网站矩阵：`GSAP Showcase`（节奏感）、`Site of the Site`（个性作品集）、`Who Worst Star`（意料之外创意）、`CSS Design Awards`（排版体验完整度）、`Motion Sites`（动态网页与 AI 提示词）、`Exercise`（按风格锁方向）、`Landing Love`（整页录屏看滚动转场与 Details 导航细节）、`Frame a Gallery`（真实作品集主次排版）、`Recent`（海报配色）、`Pinterest`（高清素材与 `.mp4` 原片），配合 `Codrops` 与 `details.so`；
   - 本项目已锁定核心原版参考：Alethia（`02_alethia_3d_scroll.mp4`）、Aeterna（`01_pin17_aeterna_hall.png`）、图 `18` 旋转圆章目录（`02_pin18_rotating_medallions.png`）、`9 to 5`（`03_9to5_publication.mp4`）、`GSAP Timeline`（`04_gsap_timeline_swap.mp4`）、Codrops `SVGMaskScrollTransition` / `RelightingImages` / `ScrollTextMotion`。

### Phase 2｜如何设计每一页的方案（禁止千篇一律）
1. **每章拆成「人物剧场屏 + 杂志解释栏」**：
   - 上半屏 `100vh` 整面剧场只站可一眼认出的名画大人物 + 1 行标题（不堆正文）；
   - 下半屏暖纸 `#dcdcd0 / #f7f7ee`（或深墨色）解释栏，**每页排版必须做出明显差异**（4:8 错落大数字 / 左表右声波节点 / 2×2 专题 + 流程图 + 9 行全表 / 双表 + 4 列卡片 / 漏斗 + P0/P1 双栏表），严禁做成一模一样的 4 格方框白卡片！
2. **明确写清每页的衔接动作**：如圆角纸幕上滑叠接、飘浮书页/树叶跨屏落入、SVG 百叶窗揭幕、晨光暖白回暖。

### Phase 3｜分步写码与基础 Token 迁移（严禁一次生成全站）
1. **复用 Shopify 成熟 CSS 基础**：直接沿用 `assets/starter/css/tokens.css` 与 `layout.css` 的色阶、字体回退与安全边距，**严禁复用任何旧样板 HTML 文案**。
2. **分 5 步渐进施工**（详见 `references/07-ai-studio-prompts.md`）：Step 0 总纲领 → Step 1 第 1–2 屏 → Step 2 第 3–4 屏 → Step 3 第 5–7 屏 → Step 4 第 8–9 屏 → Step 5 全站总检。

### Phase 4｜工程验收（沿用 Shopify 校验标准）
1. 运行 `node scripts/verify.mjs <项目目录>`（检查 HTML 结构、9 条 Style Guards、字体与透明度资源）；
2. 在 `1280×800` 与移动端实际滚动检查：零控制台报错、左栏透明目录在亮/暗背景上均可读、无大面积 CSS `filter: blur()` 滚轮卡顿、全部 `01–07` 文案一字不漏。

---

## 二、全面迁移自 Shopify Editions 的核心设计铁律

1. **色彩与纸面质感（`references/02-design-tokens.md`）**：
   - 暖纸 `#dcdcd0`、阅读纸面 `#f7f7ee`、深墨正文 `#292919`、次级灰 `#5c5c4e`（暗场剧场 `#0c0e13 / #141821`）；
   - 全局叠加 `3%–4%` 极细 SVG `feTurbulence` 纸纹噪点、装帧中缝折痕、撕裂纸边（Deckled Edge）与 `InvertedSobel (#FEFEEF)` 边缘光，严禁纯白 `#ffffff` 与廉价霓虹。
2. **人物妆容、沉静表情与物件混搭（`references/03-painting-and-layers.md`）**：
   - 保留古典名画人脸、油画龟裂笔触与沉静淡定表情（Deadpan）；画板、礼帽、蕾丝领、丝绸裙摆与现代耳机、VR、CRT、机械键盘、玻璃盆栽自然融入同一暖油画光影。
3. **动效必须与人物动作/手中物品捆绑（`references/04-motion-and-stage3d.md`）**：
   - 错频呼吸微漂浮（`4.7s / 6.3s / 13.1s`）+ 鼠标 3 层景深视差 + 各幕专属动作绑定（维纳斯画白板曲线生长、珍珠少女耳机声波脉冲、学者 CRT 屏幕呼吸、HUG 小树摇曳、杜普医生鼠标手电筒照亮解剖台）。
4. **排版与防溢出纪律（`references/05-page-recipes-and-verification.md`）**：
   - 左侧 `13.5%` 透明无底框悬浮罗马数字目录（`background: transparent; mix-blend-mode: difference`，窄屏 `<940px` 收起）；
   - 横向防溢出用 `overflow-x: clip`，严禁 `overflow: hidden` 破坏 `sticky`。

---

## 三、仓库内全部参考手册索引
- `references/01-overturns-and-truth.md` — Shopify 反常识真相与实证基准
- `references/02-design-tokens.md` — 色彩、纸纹、折痕、字体与透明左栏 Token
- `references/03-painting-and-layers.md` — 名画人物妆容、表情、道具混搭与多层抠图
- `references/04-motion-and-stage3d.md` — 3D 舞台、不对称呼吸周期与动作绑定动效
- `references/05-page-recipes-and-verification.md` — 12 栏阅读室、Mat-Board 装裱、中文密度与 9 条 Guard
- `references/06-storybook-scroll-and-motion.md` — 绘本长卷架构与原版动效 1:1 复刻参数
- `references/07-ai-studio-prompts.md` — AI Studio 5 步分块施工指令
- `references/08-inspiration-scouting-and-extraction.md` — 十大灵感网站矩阵与四步素材提取法
- `scripts/verify.mjs` — 自动化静奢规范与资源校验脚本
