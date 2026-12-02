---
name: reed-storybook-portfolio-system
description: Storybook-scroll editorial portfolio design system built on the Shopify Editions quiet-luxury paper foundation, combining 3D multi-arch gate opening, 108™ Supply 1:1 split-axis auto-cycling directory, living Renaissance-meets-modern hero theater screens, and verbatim high-legibility magazine reading rooms.
---

# Reed Storybook Portfolio System（基于 Shopify Editions 升级定稿 V1.0）

> 本 Skill 以 `shopify-editions-design-system`（V4.7）的静奢纸面骨架为基准，专门针对**「内容丰富、人物为主角、绘本长卷式连续叙事」**的个人作品集升级而成。

## 8 条不可违背的铁律

1. **绘本长卷节奏（有画有字、毫不突兀）**：
   - 全站不分页，采用 **「整面会动的大人物剧场屏（`100vh`）→ 平滑跨屏衔接 → 暖纸杂志解释栏」** 交替推进；页与页之间靠飘浮云絮、书页、光影或 SVG 遮罩过渡，绝不生硬切屏。
2. **文案一字不差，清晰可见**：
   - 解释栏必须 100% 完整保留用户的原始文案、数字、表格与链接，**严禁删改、缩写或藏进点击弹窗里**；每页排版做出明显变化（双栏、表格、流程图、横向画廊、四栏横排），保障面试官一眼看清内容。
3. **人物才是主角，且一眼认出是谁**：
   - 每个剧场屏必须明确指定可一眼辨认的经典名画人物面孔（维纳斯、蒙娜丽莎、戴珍珠耳环的少女、抱银鼠的女子、雅典学院学者、杜普医生等），同时搭配现代道具与幽默策展语境；独立产品（如 `START` 与 `HUG`）各自成章，绝不硬凑在同一张画里。
4. **重点人物屏必须“活”起来（禁止静态死图）**：
   - 每幕剧场屏同时具备：① 错频呼吸微漂浮（`4.7s / 6.3s`）；② 鼠标 3 层景深视差；③ 本章专属环境动效（飘浮金尘/声波扩散/树叶微摆/手术光束）。
5. **开篇固定两屏仪式**：
   - **第 1 屏（3D 三重拱门穿门）**：`perspective: 900px` 四层纵深，标题置于底部留白处绝不挡画；
   - **第 2 屏（`108™ Supply` 1:1 中轴自动循环目录）**：左 50% 纯黑 `#000`、右 50% 暗调名画、正中 `1px` 垂直亮线，左卡紧贴中轴，名画每 `3.2s` 从卡后滑出并带 `-2.8°` 倾角跨轴切入中央（同时左卡 `scale: 0.91, opacity: 0.32` 退隐景深），悬停停驻、点击直达对应章节。
6. **Shopify 静奢底盘必须严格保留**：
   - 暖纸色阶 `#dcdcd0` / `#f7f7ee`、深墨 `#292919`、次级灰 `#5c5c4e`；叠加 `3%–4%` 极细 SVG 纸纹噪点；
   - 左侧 `13.5%` 透明无底框悬浮罗马数字目录（`background: transparent; mix-blend-mode: difference`）；
   - 横向防溢出用 `overflow-x: clip`，严禁 `overflow: hidden` 破坏 `sticky`。
7. **禁止廉价 AI 模板与性能卡顿**：
   - 严禁 SaaS 四宫格白卡片墙、赛博霓虹光晕与大面积 `filter: blur()` 滚轮重绘；所有滚动动画优先使用纯 GPU 合成的 `transform` + `opacity`。
8. **晨光画室与质感丝绒信封收尾**：
   - 终幕平滑回暖至日光暖白 `#f7f7ee`，配合重磅深酒红丝绒纹理信封（暖金浮雕火漆 `R`），点击 `rotateX(160deg)` 掀盖抽出厚棉纸邀请卡并一键复制邮箱。

## 参考文档索引
- 基础静奢规范与校验脚本：`references/01-overturns-and-truth.md` ~ `references/05-page-recipes-and-verification.md`、`scripts/verify.mjs`
- 绘本长卷架构、`108™` 1:1 复刻参数与 Codrops 动效规范：`references/06-storybook-scroll-and-motion.md`
- Google AI Studio 分步施工提示词模板：`references/07-ai-studio-prompts.md`
