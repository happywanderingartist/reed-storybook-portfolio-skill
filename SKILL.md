---
name: reed-storybook-portfolio-system
description: Storybook-scroll editorial portfolio design system built on the Shopify Editions quiet-luxury paper foundation. Requires inspecting bundled reference images, motion videos, and verbatim copy inside assets/refs/ before writing any code.
---

# Reed Storybook Portfolio System（基于 Shopify Editions 升级定稿 V1.3）

## 零号铁律：未读完素材与动效前，严禁写任何代码！（Read Before Coding）

任何 AI Agent / 模型在使用本 Skill 前，**必须先按顺序读取仓库内以下资产**，绝对不允许凭空脑补或复用旧样板：
1. **定稿文案与完整设计方案**（文案一字不改的唯一数据源）：
   - `assets/refs/docs/portfolio_copy_v22_final.md`（**唯一合法正文来源**；严禁使用 `assets/starter/` 里的任何旧文案或 4 卡片样板！）
   - `assets/refs/docs/reed_portfolio_final_blueprint.md`（9 页绘本长卷的逐页画面、排版与衔接定稿）
2. **核心视觉参考图（必须逐张查看构图、人物面孔、肌理与比例）**：
   - 第 1 屏：`assets/refs/images/01_pin17_aeterna_hall.png`（Aeterna 古典拱门光厅）、`01_up03_banquet_vr.png`（宴会戴 VR）、`01_gate_of_heaven.jpg`、`01_solana_arcade.jpg`
   - 第 2 屏目录：`assets/refs/images/02_pin18_rotating_medallions.png`（**巨幅《抱银鼠的女子》背景 + 环绕发光旋转圆章**——第 2 屏必须 1:1 复刻此图，不要做成三张并排贴纸或纯文字黑条！）
   - 第 3 屏：`assets/refs/images/03_venus_whiteboard.jpg`（维纳斯白板开会）
   - 第 4 屏：`assets/refs/images/04_pearl_headphones.jpg`（戴耳机珍珠少女）
   - 第 5 屏：`assets/refs/images/05_keyboard_girl.jpg`、`05_up08_working_crt.png`（Working! CRT 显示器）、`05_sevenform_type.png`（字体穿插）、`05_jan_van_eyck_cracked.png`（油画龟裂特写）
   - 第 7 屏：`assets/refs/images/07_hug_focus_sage.jpg`、`07_hug_self_doubt.jpg`
   - 第 8 屏：`assets/refs/images/08_dr_tulp_anatomy.jpg`、`08_emochi_couch.jpg`
   - 第 9 屏：`assets/refs/images/09_morning_studio.jpg`、`09_velvet_envelope.jpg`
3. **原版动效视频（必须参考逐秒运动机制，禁止胡乱自创）**：
   - `assets/refs/motion_videos/02_alethia_3d_scroll.mp4`（第 1 屏 3D 穿门纵深）
   - `assets/refs/motion_videos/01_108supply_loop.mp4`（画作微倾切入节奏参考）
   - `assets/refs/motion_videos/03_9to5_publication.mp4`（展台倾斜 `16° → 0°` 翻平 + 标题压缩）
   - `assets/refs/motion_videos/04_gsap_timeline_swap.mp4`（GSAP 暖金高光胶囊依次弹出）

---

## 一、完整继承 Shopify Editions 的四大灵魂

1. **色彩与纸面质感**：暖纸 `#dcdcd0`、阅读纸面 `#f7f7ee`、深墨 `#292919`、次级灰 `#5c5c4e`；全局叠加 `3%–4%` 极细 SVG `feTurbulence` 纸纹噪点与 `InvertedSobel (#FEFEEF)` 边缘光，严禁纯白 `#ffffff` 与 SaaS 4 格白卡片墙。
2. **人物妆容、沉静表情与物件混搭**：保留古典名画人脸、油画龟裂笔触与沉静淡定神态（Deadpan），与现代耳机、VR、CRT、机械键盘、玻璃盆栽自然融合。
3. **动效必须与人物动作/手中物品深度捆绑**：维纳斯画曲线时白板曲线生长；珍珠少女耳机外侧声波环扩散；学者敲键盘时 CRT 屏幕呼吸；HUG 牧羊女身旁小树轻摇；杜普医生鼠标手电筒实时照亮机器人解剖台。
4. **静奢导航与性能纪律**：左侧 `13.5%` 透明悬浮罗马数字目录（加轻微暗影保障亮背景可读性）；横向防溢出用 `overflow-x: clip`，严禁大面积 `filter: blur()` 滚轮重绘。

## 二、绘本长卷与 9 页结构规则

5. **开篇两屏仪式**：第 1 屏 `Aeterna` 拱门光厅 × `宴会戴 VR` 3D 穿门（标题落底不挡画）；第 2 屏严格 1:1 复刻 `02_pin18_rotating_medallions.png`（巨幅油画底 + 6 枚自动公转发光圆章，转至中央放大高亮，头像保持正立）。
6. **剧场与解释栏交替衔接**：上半屏 `100vh` 整面大人物剧场 → 圆角纸幕 / SVG 百叶窗平滑过渡 → 下半屏暖纸杂志解释栏（每页版式做出明显差异）。
7. **文案一字不差，清晰可见**：100% 完整保留 `portfolio_copy_v22_final.md` 的 `01–07` 全文、数字与表格，严禁删改或藏进弹窗。
8. **START 与 HUG 独立成章，Lovable × Emochi 合并成章，晨光画室与 3D 丝绒信封收尾**。

## 三、细则与校验脚本
- `references/01-overturns-and-truth.md` ~ `05-page-recipes-and-verification.md`、`scripts/verify.mjs`
- `references/06-storybook-scroll-and-motion.md`、`references/07-ai-studio-prompts.md`
