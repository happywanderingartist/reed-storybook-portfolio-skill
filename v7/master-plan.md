# Reed 作品集 · 总方案 V7（执行定稿）

> **这一份是唯一需要发给 Gemini 的文档，配套一份参考图册。**
>
> | 文件 | 作用 |
> |---|---|
> | `Reed作品集_Gemini引导词_V7_2026-12-04.md` | **第一份要发的**：告诉 Gemini 它要收到什么、遵守什么、怎么开工 |
> | `Reed作品集_总方案_V7_2026-12-04.md`（本文） | 执行计划、全局系统、逐屏规格、全部提示词、验收清单 |
> | `Reed作品集_参考图册_V7_2026-12-04.html` | 23 张构图参考（R01–R23）+ **11 幅名画原作（M01–M11）**，每张标注「提取什么 / 不要什么 / 来源」 |
> | `Reed作品集_文字页重设计预览_V6_2026-12-04.html` | 文字页的可运行样板（已验证排版数值） |
>
> **发给 Gemini 的顺序：先发引导词 → 再发图册让它看完 35 张图 → 再发本文 → 然后按第 1 部分的执行计划逐屏推进。**
>
> 项目：胡颀睿（Reed）个人作品集，9 屏滚动叙事网站。
> **文案、数字、表格、链接一字不改**——全部来自定稿文案 01–07。本文只管视觉执行。
> 标「实测」的数值来自对真实站点 CSS 的抓取解析；标「规定」的是本方案的设计决定；标「推导」的是从参考图量出来的比例。

---

# 第 0 部分｜必读

## 0.1 三句话

**当前稿的三个病，各有各的根因：**

1. **把参考图当成品背景直接铺上去。** 参考图是构图样板，不是素材。17 张里有 11 张自带文字、水印、界面元素，直接铺会把别人的排版一起搬过来。
2. **用了一套不含中文字形的字体。** NeueMontreal / HWCigars / ImperialScript 全都没有中文字，中文实际落到了系统默认字体。
3. **文字页被当成"纸"来设计，主屏被当成"舞台"来设计。** 米白底 + 黑字 + 细线 + 宋体标题，贴在高饱和的人物主屏旁边必然割裂。

## 0.2 参考图的正确用法（最重要的一条）

| 参考图是 | 参考图不是 |
|---|---|
| 构图样板：主体在哪、留白在哪、视线怎么走 | 可直接使用的素材 |
| 配色样板：色相、明度、对比关系 | 可以抠出来贴上去的图 |
| 光影样板：光源方向、色温、软硬 | 成品背景 |
| 运动样板：节奏、缓动、先后顺序 | 逐像素复制的对象 |

**所有画面一律参考构图后重绘。人物一律重新生成。**

每张参考图在图册里都写清了「提取」和「不要」两栏，必须分开执行。

**参考分两类，别混用：**

| 类别 | 编号 | 它告诉你什么 | 它不告诉你什么 |
|---|---|---|---|
| **构图参考** | R01–R23 | 这一屏的版式、构图、光影、图层关系 | 画面内容（必须重绘） |
| **名画原作** | M01–M11 | 借哪个人物的形象：姿态、头饰、服饰、配色、笔触 | 整幅画面（**绝不搬运**，见 0.6） |

## 0.3 参考图自带干扰元素清单（必须排除）

| 编号 | 参考图 | 自带的干扰元素 | 处理 |
|---|---|---|---|
| R01 | 门与山 | "THE GATE OF HEAVEN" 巨字、PARENTAL ADVISORY 标签、细线框、圆形辅助线 | 全部不要，只取构图 |
| R03 | Aeterna 网页 | 导航栏、按钮、文案 | 只取大字压图的关系 |
| R04 | 旋转圆章 | Figma 编号 "18"、右侧面板 | 只取圆章形态与排布 |
| R05 | 龟裂纹理 | "JAN VAN EYCK" 巨字、INTROSPECTIVE ART 标签 | 只取龟裂纹理 |
| R09 | CRT 显示器 | 屏幕里的 "Working!" 文字、Figma 标签 | 只取显示器形态 |
| R12 | 手与穿插字 | "SELF DOUBT IS SO OUT!" 红色大字 | 只取拼贴手法 |
| R15 | 悬浮气泡 | "I love you.." 气泡、mehmetgeren.design 水印 | 只取气泡悬浮的手法 |
| R17 | 信封 | 整张婚礼请柬（Madeline & Ian、RSVP） | 只取深酒红 + 火漆这一处局部 |

## 0.4 参考标注勘误（原方案有 5 处错位）

| 编号 | 原方案写的 | 实际是什么 | 正确用途 |
|---|---|---|---|
| R16 | 明亮晨光画室 | 维也纳艺术史博物馆展览页 | 第 9 屏**版式参考**：暖白留白 + 标题居中 + 人物压底 |
| R17 | 丝绒信封特写 | 一张完整婚礼请柬 | 只取画面下部的信封局部与材质 |
| R13 | 伦勃朗《杜普医生的解剖课》 | 《抱银鼠的女子》展览海报 | 第 8 屏**版式参考**：左右分栏 + 左侧暗部放字 |
| R03 | 门内古典拱廊 | Aeterna 网页截图 | 首屏第二段的空间参考 |
| R12 | 手部温柔捧物 | 人物 + 三只伸入画面的手 + 红色大字 | 第 7 屏拼贴手法参考 |

**另**：R07 里的少女吹粉色泡泡糖、戴手串，不是"头巾外架银灰监听耳机"。可提取的是**「古典人物 + 现代物件同框且不违和」**的处理方式，不是具体造型。

## 0.5 字体：整套换掉

| 用途 | 字体 | 字重 | 说明 |
|---|---|---|---|
| 屏标题 / 案例标题 / 卡片标题 | **Noto Sans SC（思源黑体）** | **900** | 黑体 900 有现代展览海报的力量感 |
| 条目标题 / 数据标签 | Noto Sans SC | 700 | |
| 正文 / 导语 | Noto Sans SC | 400 | 导语**不用宋体** |
| **金句（唯一例外）** | **Noto Serif SC（思源宋体）** | 400 | 每屏最多一处 |
| 数字 / 英文 / 标签 | Inter | 500–600 | `font-variant-numeric: tabular-nums` |

**这一条是"去古朴"的关键。** 中文宋体是古籍感，英文衬线（Ivar、Instrument Serif）才是编辑感，两者不是一回事。全页只有一处衬线才是点睛，满页衬线就是古籍。

## 0.6 名画借形：诙谐感从哪来（本次新增，最重要的一条）

**你要的"诙谐"不是把名画整幅搬上去换件道具，而是一种反差：人物保持着古典油画的端庄神态，手里却拿着今天办公室里的东西。** 笑点来自"神态没变、物件变了"，不来自恶搞、夸张表情或堆砌梗。

### 借形三条铁律

| 铁律 | 具体含义 |
|---|---|
| **只借形象** | 可以借：姿态、头饰、服饰、配色、人物关系的构图骨架、笔触与龟裂质感 |
| **不借内容** | 不借：原画的场景、原画的道具、原画的背景、原画的人物数量、原画的宗教或历史叙事 |
| **不搬画面** | **绝不把原画当底图、绝不叠原画、绝不做原画的复制品。** 每屏主图必须是重新绘制的原创画面，而且要能看出"这是那幅画里的人"，看不出"这就是那幅画" |

### 现代物件三原则

1. **日常到荒谬**：只放今天真实存在的东西——矿泉水瓶、纸巾盒、马克笔、痛包、VR 头显、监听耳机、机械键盘、智能手机。不要奇幻道具，不要赛博霓虹。
2. **一个画面 1–2 件**：超过 3 件就变成廉价梗图，诙谐感立刻掉光。
3. **必须物理接地**：物件要有接触阴影与重量感，不悬空。参考 R08 键盘与桌面的接地方式。

### 神态与安全边界

- **神态一律保持原画的端庄与克制**：不笑场、不做夸张表情、不看镜头耍宝。反差越大越要冷静。
- **着装必须完整**：《自由引导人民》《维纳斯的诞生》这类原画有裸露的，只借姿态与构图，服饰必须完整重设计。
- **不借宗教叙事**：《迦拿的婚礼》只借长桌宴会的构图与密集人群，不借经文场景与圣像。

### 名画分配总表（M01–M11）

| 编号 | 名画 | 借什么（形象） | 换成什么（现代物件） | 用在 |
|---|---|---|---|---|
| M01 | 米开朗基罗《创造亚当》 | 两只即将相触的手、指尖的间隙 | CRT 屏幕里正在显示的画面 | 第 5 屏 CRT |
| M02 | 达·芬奇《蒙娜丽莎》 | 四分之三侧身、交叠的双手、含蓄微笑 | 头戴监听耳机、手捧冰美式 | 第 1 屏门洞人物 |
| M03 | 达·芬奇《抱银鼠的女子》 | 侧身回望、怀里的白貂、丝绒长袍 | 双手敲发光的机械键盘 | 第 2 屏底图、第 5 屏主图 |
| M04 | 维米尔《戴珍珠耳环的少女》 | 蓝黄头巾、珍珠耳环、回眸 | 头巾外架监听耳机、手托手机 | 第 4 屏 |
| M05 | 波提切利《维纳斯的诞生》 | 站姿、金棕色长发、赤足、承托关系 | 手持马克笔站在白板前，贝壳换成白板 | 第 3 屏 |
| M06 | 拉斐尔《雅典学院》 | 学者群像、卷发青年、披风与长袍 | 抱笔电、背痛包、举手机 | 第 1 屏门洞人物、第 6 屏人群 |
| M07 | 德拉克洛瓦《自由引导人民》 | 举臂前行的领队姿态、身后跟随的群像 | 举着手机（屏幕是巡礼地图），身后是背痛包的粉丝 | 第 6 屏 |
| M08 | 伦勃朗《杜普医生的解剖课》 | 围观群像、医生与学者的关系、伦勃朗光 | 手术台上是半透明玻璃 AI 机器人 | 第 8 屏左 |
| M09 | 委罗内塞《迦拿的婚礼》 | 长桌宴会的构图、密集人群、银器与水果 | 每个人头上戴着复古 VR 头显 | 第 8 屏右 |
| M10 | 维米尔《地理学家》 | 窗前侧身、沉思的学者、晨光 | 画室里的手冲咖啡与手账本 | 第 9 屏 |
| M11 | 布格罗《牧羊女》(1889) | 赤足、亚麻长裙与围裙、极其平静的脸 | 牧羊杖换成温热的水杯，野外换成窗边 | 第 7 屏 |

**每张主图的提示词里都必须写清三件事：借的是哪幅画的什么形象、不借什么、现代物件是什么。** 缺任何一项都会退化成"看起来像但说不上来"的模糊画面。

## 0.7 审美底线：画面"好不好看"的判据

**提示词写完不算数。下面 10 条是每张主图生成后必须自己过一遍的检查，任何一条不过就重新生成，不要将就。**

| # | 判据 | 怎么查 |
|---|---|---|
| 1 | **一个主光源** | 提示词里写死方向（如"左上方斜射"）。画面里不能出现两个方向的高光 |
| 2 | **笔触统一** | 全站只有一种画法：古典油画笔触 + 现代摄影构图。**不要水彩、不要 3D 渲染、不要赛博霓虹、不要平涂插画** |
| 3 | **颜色克制** | 一张图主色不超过 3 个，配比参考 R16 与 R11 的低对比。**不要彩虹色、不要荧光撞色**（荧光绿只出现在 UI，不进画面） |
| 4 | **皮肤有厚度** | 保留油画的颜料厚度与细微龟裂。**不要塑料感、不要过度磨皮、不要锐化过头的假高清** |
| 5 | **手是对的** | 手指数量正确、指节自然。**手是 AI 图最容易崩的地方**，提示词里必须写清每只手在做什么 |
| 6 | **物件接地** | 每个现代物件都有接触阴影，不悬空、不穿透桌面 |
| 7 | **留白够用** | 主图必须留出文字区：第 1 屏门洞中心、第 2 屏右侧与下方、第 9 屏右侧与上方 |
| 8 | **零文字** | 画面里不能出现任何文字、伪文字、水印、签名、边框。**伪文字是最显廉价的一处** |
| 9 | **古典与现代 7:3** | 古典占 7、现代占 3。现代物件是点缀，不是主角 |
| 10 | **对标** | 质感对标 Shopify Editions 的静奢（暖纸底、1px 细线、克制的单一强调色）与 R16 的古典×现代结合；**但不要抄 Shopify 的字体与配色** |

**一句话判据**：如果一张图看起来像"AI 生成的古典油画"，它就是不合格的；它必须看起来像"一位当代插画师认真画的一幅画"。

---

# 第 1 部分｜执行计划（Gemini 照这个顺序做）

## 1.1 铁律

> **一次只做一屏。做完一屏，停下来给用户看截图，确认后再做下一屏。**
> **严禁一次性生成全部 9 屏。** 一次性生成必然导致 9 屏版式雷同、组件风格打架、配色不统一——这就是当前稿的病因。

每一屏的工序固定为五步：

```
① 读规格 → ② 生成/重绘画面（用本文的提示词）→ ③ 写 HTML/CSS
→ ④ 加动效 → ⑤ 自检 + 截图给用户看 → 等确认
```

## 1.2 阶段总表

| 阶段 | 内容 | 产出 | 停止点 |
|---|---|---|---|
| **P0** | 环境与地基 | `tokens.css`、`layout.css`、`icons.js`、组件库 | 完成地基，不要开始做屏 |
| **P1** | 第 1 屏 首屏 3D 穿门 | 单一透视相机 + 四层 + 标题层 | **停下来给用户看滚动录屏** |
| **P2** | 第 2 屏 圆章目录 | 6 枚圆章公转 + 中央放大 | 停下来确认 |
| **P3** | 第 3 屏 单向空间 | 剧场 + 数据气泡 + 案例 A + 案例 B | 停下来确认（这是最长的一屏） |
| **P4** | 第 4 屏 播客 | 珍珠少女 + 声波环 + 节目表格 | 停下来确认 |
| **P5** | 第 5 屏 AI 新榜 | 键盘少女 + CRT + 流程图 + 代表作大表 | 停下来确认 |
| **P6** | 第 6 屏 START | 举臂领队 + 痛包人群 + 痛点表 + 功能卡 | 停下来确认 |
| **P7** | 第 7 屏 HUG | 牧羊女 + 双表 + 功能区 | 停下来确认 |
| **P8** | 第 8 屏 双拆解 | 解剖课 + VR 宴会 + 两套漏斗 | 停下来确认 |
| **P9** | 第 9 屏 联系 | 画室 + 信封 + 邮箱复制 | 停下来确认 |
| **P10** | 全站串联 | 导航、转场、滚动、性能 | 完成 |
| **P11** | 总验收 | 按第 12.2 节逐条核对 | 交付 |

## 1.3 两个必须拆步的屏

**第 3 屏（P3）内部再拆四步**，每步做完停下来：

```
P3-a 剧场（100vh 主图 + 标题）        → 看截图
P3-b 数据气泡（四个圆）                → 看截图
P3-c 案例 A（满版图 + 卡片 + 标签页 + 贴纸） → 看截图
P3-d 案例 B（四张色块卡）              → 看截图
```

理由：这一屏有四个视觉语言完全不同的子区，一次性做完必然出现"上面对了下面错"。

**第 8 屏（P8）内部拆两步**：先做上半屏（解剖课 + VR 宴会），再做下半屏（两套拆解）。下半屏的两套拆解**版式必须完全一致**，先做一套，确认后复制改成第二套。

## 1.4 每屏开工模板（逐屏复制这段话给 Gemini）

**每一屏开始前，把这四行连同该屏的章节一起发给它：**

```
现在只做第 N 屏。不要动其他屏，不要一次生成全站。
规则：
1. 先读「第 X 部分」的规格与「附录 B」里这一屏的提示词，复述一遍你要做什么，等我确认。
2. 复述时必须说清三件事：这一屏借的是哪幅名画的什么形象、不借什么、现代物件是哪一两件。
3. 画面用提示词重新生成，参考图只提取构图，不要贴原图，不要搬运参考图上的文字与水印；
   名画原作只用来"认人"，绝不当底图、绝不叠原画、绝不做原画的复制品。
4. 生成后按「0.7 审美底线」十条自查，不过关就重新生成，不要将就。
5. 全部间距走 tokens.css 的 --sp-* 变量，不要写裸像素。
6. 做完给我一张 1440×900 的截图 + 一句自检结论，然后停下等我确认。
```

**每一屏做完后，要求它输出这三样，缺一不可：**

| 输出 | 用途 |
|---|---|
| 1440×900 截图 | 肉眼看版式是否成立 |
| 该屏 `getComputedStyle` 的关键数值（字号/行高/栏宽/间距） | 核对是否命中规格，防止"看起来差不多" |
| 自检结论：这一屏的验收清单哪几条过了、哪几条没过 | 没过的不许进下一屏 |

## 1.5 文案从哪来（不要在视觉环节改写文案）

**文案唯一来源**：`portfolio_copy_v22_final.md`，01–07 七节。

- 所有数字、表格、链接、引文**一字不改**
- 视觉执行只决定"怎么摆"，不决定"写什么"
- 如果某段文字放不下，**用第 2.8 节的披露组件收起**，不许删、不许缩写、不许改写成摘要
- 9 篇代表作的阅读数与原文链接必须逐条对得上

## 1.6 P0：地基（必须先做，做不完不许进 P1）

### P0-1 建 `tokens.css`

```css
:root{
  /* ---------- 字体 ---------- */
  --font-body:    "Inter","Noto Sans SC","Source Han Sans SC","PingFang SC","Microsoft YaHei",sans-serif;
  --font-display: "Noto Sans SC","Source Han Sans SC","PingFang SC","Microsoft YaHei",sans-serif;
  --font-serif:   "Noto Serif SC","Source Han Serif SC","Songti SC",STSong,SimSun,serif;
  --font-num:     "Inter","Noto Sans SC",sans-serif;

  /* ---------- 字阶（离散值，禁止区间；9 档必须单调递增，t8 最大） ---------- */
  --t0:13px; --t1:16px; --t2:18px; --t3:22px; --t4:24px;
  --t5:30px; --t6:48px; --t7:56px; --t8:72px;
  --t-hero:96px;  /* 唯一例外档：仅首屏主标题「胡颀睿」用，正文区禁止出现 */

  /* ---------- 宽度 ---------- */
  --site:1280px; --w-body:680px; --w-quote:480px; --w-wide:840px;
  --side:42px;   /* 只给 .wrap 的页面左右边距。左侧罗马数字导航是 14px，**不要复用它** */

  /* ---------- 纵向基线：所有间距必须是 8 的倍数 ---------- */
  --sp-1:8px; --sp-2:16px; --sp-3:24px; --sp-4:32px;
  --sp-6:48px; --sp-8:64px; --sp-12:96px; --sp-18:144px; --sp-24:192px;

  /* ---------- 唯一缓动曲线 ---------- */
  --ease:cubic-bezier(.73,.24,.68,.82);

  /* ---------- 三档透明度（禁止随手灰 #888 #999） ---------- */
  --l-75:rgba(26,25,23,.75); --l-50:rgba(26,25,23,.50); --l-12:rgba(26,25,23,.12);
  --d-75:rgba(242,239,230,.75); --d-50:rgba(242,239,230,.50); --d-12:rgba(242,239,230,.12);

  /* ---------- 主屏取色 ---------- */
  --wine:#863447;      /* 第 3 屏剧场墙面 */
  --wine-l:#a9526b;
  --wine-d:#4a1c27;    /* 酒红压暗 = 文字页底色 */
  --wine-dd:#2e1118;
  --gold:#c9a55c;      /* 第 2 屏圆章光环 */
  --gold-d:#8a6d2f;
  --sky:#5b9bd5;       /* 首屏蓝天 */
  --cream:#f0e7d8;     /* 米白卡片 */
  --cream-d:#e2d6c2;
  --ink:#1a1917;
  --sage:#dfe3d6;      /* 第 7 屏 */
  --apricot:#e9dcc8;   /* 第 6 屏 */

  /* ---------- 强调色（取自 R18 参考） ---------- */
  --lime:#b4ff6a;
  --aqua:#cae2e2;
  --lilac:#c5baca;
}
```

### P0-2 建 `layout.css` 基本件

```css
*{margin:0;padding:0;box-sizing:border-box}
body{
  background:var(--ink);color:#f2efe6;
  font-family:var(--font-body);font-size:var(--t2);line-height:2.0;
  -webkit-font-smoothing:antialiased;
}
.wrap{width:var(--site);margin:0 auto;padding:0 var(--side)}
.pad-y{padding:96px 0}
.pad-y-lg{padding:144px 0}
```

### P0-3 建 `icons.js`（全部图标手写，24 viewBox）

```js
// 只允许线性图标：stroke-width 1.5、fill:none、圆头圆角
// 禁止填充色块、彩色、emoji、第三方图标库
export const icons = {
  eye:     '<path d="M2 12s3.6-6.5 10-6.5S22 12 22 12s-3.6 6.5-10 6.5S2 12 2 12Z"/><circle cx="12" cy="12" r="3"/>',
  store:   '<path d="M3 21h18M5 21V8l7-5 7 5v13"/><path d="M10 21v-6h4v6"/>',
  doc:     '<path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8Z"/><path d="M14 3v5h5"/><path d="M9 13h6M9 17h4"/>',
  mic:     '<rect x="9" y="3" width="6" height="11" rx="3"/><path d="M5 11a7 7 0 0 0 14 0"/><path d="M12 18v3M9 21h6"/>',
  help:    '<circle cx="12" cy="12" r="9"/><path d="M9.5 9.5a2.5 2.5 0 1 1 3.5 2.3c-.7.4-1 1-1 1.7"/><path d="M12 17h.01"/>',
  grid:    '<path d="M3 6h18M3 12h18M3 18h18"/><path d="M7 3v18M17 3v18"/>',
  chat:    '<path d="M21 11.5a8.4 8.4 0 0 1-9 8.4 8.5 8.5 0 0 1-3.8-.9L3 21l1.9-5.1a8.4 8.4 0 1 1 16.1-4.4Z"/>',
  loop:    '<path d="M3 12a9 9 0 0 1 15-6.7L21 8"/><path d="M21 3v5h-5"/><path d="M21 12a9 9 0 0 1-15 6.7L3 16"/><path d="M3 21v-5h5"/>',
  link:    '<path d="M10 13a5 5 0 0 0 7 0l3-3a5 5 0 0 0-7-7l-1 1"/><path d="M14 11a5 5 0 0 0-7 0l-3 3a5 5 0 0 0 7 7l1-1"/>',
  people:  '<circle cx="9" cy="8" r="3.5"/><circle cx="17" cy="9.5" r="2.5"/><path d="M2.5 20a6.5 6.5 0 0 1 13 0"/><path d="M14.5 20a5 5 0 0 1 7 0"/>',
  card:    '<rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 10h18"/><path d="M7 15h4"/>',
  ai:      '<path d="M12 3v3M12 18v3M3 12h3M18 12h3"/><circle cx="12" cy="12" r="4.5"/><path d="M5.6 5.6l2.1 2.1M16.3 16.3l2.1 2.1M5.6 18.4l2.1-2.1M16.3 7.7l2.1-2.1"/>',
  arrowUp: '<path d="M12 19V5M5 12l7-7 7 7"/>',
  clock:   '<circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>',
  arrowOut:'<path d="M7 17L17 7M9 7h8v8"/>',
  play:    '<rect x="3" y="6" width="18" height="12" rx="2"/><path d="M10 9.5v5l4.5-2.5Z"/>',
  heart:   '<path d="M12 21s-7-4.4-7-10a4 4 0 0 1 7-2.6A4 4 0 0 1 19 11c0 5.6-7 10-7 10Z"/>',
  bars:    '<path d="M4 20h16M7 16V9M12 16V5M17 16v-4"/>',
};
export const icon = (name, cls='ic') =>
  `<svg class="${cls}" viewBox="0 0 24 24" aria-hidden="true">${icons[name]}</svg>`;
```

```css
/* 图标 CSS：三个尺寸必须写在同一条规则里声明 stroke / fill
   —— 分开写 SVG 会回落默认 fill:black，图标变实心黑块（实测踩过） */
.ic,.ic-lg,.ic-xl{
  flex-shrink:0;stroke:currentColor;fill:none;
  stroke-width:1.5;stroke-linecap:round;stroke-linejoin:round;
}
.ic{width:16px;height:16px}
.ic-lg{width:28px;height:28px}
.ic-xl{width:32px;height:32px;stroke-width:1.25}
```

### P0-4 P0 验收门

- [ ] `tokens.css` 里没有任何裸像素间距（全部走 `--sp-*`）
- [ ] 字阶只有 13/16/18/22/24/30/48/56/72 九个值，没有 17px、20px、28px
- [ ] 字阶**单调递增**：`--t0 < --t1 < … < --t8`，`--t8` 必须是 72px（核心数字），`--t7` 是 56px（次核心数字）
- [ ] 除九档之外只有 `--t-hero:96px` 一个例外，且只出现在第 1 屏主标题；正文区不得出现 96px
- [ ] 缓动曲线全站只有 `--ease` 一条
- [ ] 图标能正常渲染成**线框**，不是实心块
- [ ] 写一个测试页，`getComputedStyle` 量出字体确实是 Noto Sans SC / Noto Serif SC，不是系统默认

---

# 第 2 部分｜全局系统

## 2.1 网格与基线

| 项 | 规定 |
|---|---|
| 页面宽度 | 1280px（内容区），左右边距 42px |
| 纵向基线 | **8px**。所有 `margin` / `padding` 必须是 8 的倍数 |
| 段间留白 | 96px（`--sp-12`）/ 144px（`--sp-18`）/ 192px（`--sp-24`） |
| 正文栏宽 | 680px（约 34 个中文字，最长不超过 40 字） |
| 引文栏宽 | 480px |
| 全宽区 | 1280px |
| 左侧罗马数字目录 | 距视口左 **14px**（不是 42px，会压正文） |

## 2.2 配色：九屏明暗节奏

| 屏 | 主题 | 底色 | 文字色 | 取色来源 |
|---|---|---|---|---|
| 1 | 首屏穿门 | 蓝天渐变 `#5b9bd5 → #cfe4f2` | 深墨 | R01 |
| 2 | 圆章目录 | 深黑 `#0e0e0c` | 暖白 | R04 |
| 3 | 单向空间 | 剧场：酒红 `#863447 → #a9526b`<br>文字：深酒红 `#4a1c27 → #2e1118` | 暖白 / 深墨 | R06 |
| 4 | 播客 | 深墨 `#141210` | 暖白 | R07 |
| 5 | AI 新榜 | 暖灰 `#dcd8cc` | 深墨 | R08 |
| 6 | START | 暖橘 `#e9dcc8` | 深墨 | 场景定 |
| 7 | HUG | 鼠尾草绿 `#dfe3d6` | 深墨 | R11 |
| 8 | 双拆解 | 深棕 `#2a1f18` | 暖白 | R13 |
| 9 | 联系 | 暖白 `#f0ece1` | 深墨 | R16 |

**硬性规定：文字页底色必须从该屏主图取色，不得使用中性米白 `#e6e2d6` / `#f4f1e8`。** 唯一例外是第 9 屏联系页（它的主图本身就是暖白）。

### 层级只用三档透明度

```css
/* 深底上 */
color:rgba(242,239,230,1)     /* 主 */
color:rgba(242,239,230,.75)   /* 次 */
color:rgba(242,239,230,.50)   /* 辅 */
border-color:rgba(242,239,230,.12)
```

**CSS 里禁止出现 `#888` `#999` `#666` 这类随手取灰。**

## 2.3 组件：全站只有一套

| 组件 | 规定 | 禁止 |
|---|---|---|
| 容器 | 无圆角、无阴影、无描边（色块卡除外，它是信息分组） | 圆角卡片、投影卡、玻璃拟态 |
| 按钮 | 1px 描边 + hover 反色，圆角 0 | 圆角按钮、渐变按钮、带阴影按钮 |
| 表格 | 只有横线，`padding:10px 20px 10px 0`，数字列 `tabular-nums` 右对齐 | 竖线网格、斑马纹、外框 |
| 图片 | 直角，无边框 | 圆角图、投影图、描边图 |
| 图标 | 1px 线性，16/28/32px，禁用 emoji | 填充图标、彩色图标、第三方图标库 |
| 胶囊标签 | 仅用于辅助信息，`border-radius:999px` | 用胶囊做按钮 |
| 数据气泡 | 正圆，直径按量级分档 340/290/250/210 | 连续映射、柱状图（量级差太大） |
| 色块卡 | 纯色平涂，284px 等宽，最小高 300px | 圆角、阴影、描边 |

## 2.4 动效

| 项 | 规定 |
|---|---|
| 唯一缓动 | `cubic-bezier(.73,.24,.68,.82)` |
| 滚动驱动 | 全部 `scrub:1`，不用 `scrub:true` |
| 入场触发 | `start:"top 80%"`，`once:true` |
| 呼吸周期 | 4.7s（花枝、树梢）/ 5.3s（窗纱） |
| 卡片入场 | 从下 40px 上移 + 淡入，`stagger .08s` |
| 数据数字 | 滚动计数 1.2s `power2.out` |
| 图标 | `stroke-dashoffset` 描线 .6s |
| 降级 | `prefers-reduced-motion` 下全部直接显示 |

**禁止引入第二种缓动曲线。**

## 2.5 转场：全站只有三种语法

| 转场 | 用在哪 | 做法 |
|---|---|---|
| **覆盖** | 3→4、6→7 | 下一屏从底部 `translateY(100%) → 0` 盖上来 |
| **推走** | 4→5、7→8 | 当前屏 `translateY(0) → -100%`，下一屏同步从底部进入 |
| **底色渐变** | 2→3、8→9 | 当前屏背景色渐变到下一屏底色，再换内容 |

**不要发明第四种转场。**

## 2.6 图层与相机

| 项 | 规定 |
|---|---|
| 首屏 `perspective` | **2200px**（不是 950px） |
| 层深跨度 | `z:-480 → z:+900` = 1380px |
| 相机推进 | `translateZ(0 → 1100px)` |
| 近层补偿 | z 值大的层必须 `scale(.6)` 抵消 1.69 倍透视放大 |
| 标题层 | 独立，不参与相机 |
| 图层顺序 | bg（-480）→ mid（+180）→ fx（+720）→ fg（+900） |

**规则**：`perspective` 必须 ≥ 最远层与最近层 z 跨度的 1.5 倍。

## 2.7 导航

| 项 | 规定 |
|---|---|
| 左侧罗马数字 | I–IX，13px Inter，距左 **14px**，垂直居中 |
| 颜色 | 随章节明暗自适应（深底用暖白 50%，浅底用深墨 50%） |
| 当前章节 | 前面加 2px 竖线（深底 `--gold`，浅底 `--gold-d`） |
| 顶部 | 只有 logo「REED」+ 邮箱，不做全站菜单 |
| 禁止 | 汉堡菜单、社交图标、返回顶部按钮 |

## 2.8 渐进式披露（解决"全是字"）

| 层 | 实现 | 用在哪 |
|---|---|---|
| L1 行内展开 | 原生 `<details>` + `::details-content` + `interpolate-size:allow-keywords` | 案例要点、四栏卡点 |
| L2 卡片延伸 | 同上，卡宽固定只向下长 | 第 6/7 屏功能卡 |
| L3 侧边抽屉 | `<dialog>` + `showModal()` | 案例完整时间线 |

```css
:root{ interpolate-size: allow-keywords; }
.reveal{border-top:1px solid var(--l-12)}
.reveal-head{list-style:none;cursor:pointer;display:flex;align-items:center;gap:8px;padding:20px 0}
.reveal-head::-webkit-details-marker{display:none}
.reveal::details-content{
  height:0;overflow:clip;
  transition:height .25s var(--ease),content-visibility .25s var(--ease) allow-discrete;
}
.reveal[open]::details-content{height:auto}
@media (prefers-reduced-motion:reduce){ .reveal::details-content{transition:none} }
```

**三条底线**：

1. **核心数字、可到岗时间、意向方向、邮箱必须第一眼可见。** 藏起来不叫节省文字量，叫隐瞒。
2. **收起态必须显示条目计数**（`具体做法 · 3 项`），入口字面必须说明里面是什么。
3. **最多两层嵌套。**

## 2.9 哪些屏不加披露

| 屏 | 加不加 | 理由 |
|---|---|---|
| 1 首屏 | 不加 | 封面无可收内容 |
| 2 目录 | 不加 | 目录本身就是要一眼看全 |
| 3 | 加 | 案例 A/B 长文 |
| 4、5、6、7 | 加 | 表格与要点多 |
| 8 | 不加 | 两个拆解版式必须一致以便对照 |
| 9 | 不加 | 留白 ≥55%，加折叠违背意图 |

---

# 第 3 部分｜第 1 屏：首屏穿门（P1）

## 3.1 目标

一个透视相机穿过三层石柱门洞飞向雪山，穿门瞬间圆章目录从门洞深处飞来接管全屏。**必须有真实的纵深与失重感，不能是平面图片叠加淡入淡出。**

## 3.2 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R01 门与山 | 蓝天、远景雪山、左右石柱、门洞留白、前景虚化白花与橄榄枝、1px 细白星轨线 | 画面上的 THE GATE OF HEAVEN 巨字、PARENTAL ADVISORY 标签、细线框、圆形辅助线 |
| R02 拱廊 | 门内的纵深节奏、古典建筑与现代元素的混搭 | 画面上的文字与 UI |
| R03 Aeterna | 大字压在满版图像上的关系 | 导航栏、按钮 |
| **M02 蒙娜丽莎** | 四分之三侧身、交叠的双手、含蓄微笑（门洞人物用） | 原画的风景背景、原画的椅子与披肩 |
| **M06 雅典学院** | 学者群像与长袍（门洞人物用） | 原画的建筑大厅与全部人物 |
| **M05 维纳斯的诞生** | 站姿与赤足（门洞人物用） | 原画的贝壳与海面 |

**动效参考**：`motion_videos/02_alethia_3d_scroll_720w.mp4` —— 学习"前景加速向两侧退散 + 核心体向镜头急速冲刺"的质感。

## 3.3 构图骨架

```
静止开屏（--p: 0）
┌──────────────────────────────────────────────────────┐
│  ┌───────┐                              ┌───────┐    │
│  │ 左石柱 │      远山 / 云天（z:-480）      │ 右石柱 │    │
│  │       │         ╱╲    ╱╲              │       │    │
│  │  z:+180│        ╱  ╲  ╱  ╲             │ z:+180│    │
│  │       │       ╱    ╲╱    ╲            │       │    │
│  │       │      ──────────────           │       │    │
│  │       │     ┌──────────────┐          │       │    │
│  │       │     │  门洞留白区   │          │       │    │
│  │       │     │              │          │       │    │
│  │       │     │  标题落这里   │          │       │    │
│  │       │     └──────────────┘          │       │    │
│  └───────┘                              └───────┘    │
│        ✿ 前景虚化白花（z:+900）  ✿ 橄榄枝            │
└──────────────────────────────────────────────────────┘
```

**关键**：标题必须落在**门洞中心的天空留白区**，不能压在石柱或山体上（第一版就犯了这个错，标题压在左柱上读不出来）。

## 3.4 图层与相机

| 层 | z 值 | 内容 | 滚出速度 |
|---|---|---|---|
| `bg` | -480 | 蓝天渐变 + 远景雪山 + 森林带 + 湖泊 | 最慢（层深系数 0.2） |
| `mid` | +180 | 左右石柱（宽 15vw，离边缘 5vw） | 中速，向两侧各推 62vw |
| `fx` | +720 | 门框线条、暖金色浮尘 | 快 |
| `fg` | +900 | 前景虚化白花 ×3、蝴蝶 ×2 | 最快，掠出画面 |
| `text` | 独立层 | 标题「胡颀睿 · REED」+ 副标 | 不参与相机，0→55% 淡出 |

```css
#s1{height:260vh;position:relative}
.s1-stage{
  position:sticky;top:0;height:100vh;overflow:hidden;
  perspective:2200px;            /* 必须 ≥ 层深跨度 1380px 的 1.5 倍 */
  perspective-origin:50% 50%;
  background:linear-gradient(#5b9bd5 0%,#8fc0e8 42%,#cfe4f2 68%,#e9eef0 100%);
}
.s1-cam{
  position:absolute;inset:0;transform-style:preserve-3d;
  transform:translateZ(calc(var(--p,0) * 1100px));   /* 推进量 < perspective */
}
.s1-bg{transform:translateZ(-480px) scale(1.55)}
.s1-mid{transform:translateZ(180px)}
.s1-fx{transform:translateZ(720px)}
/* 近层必须 scale 补偿：z:+900 在 perspective:2200 下放大 1.69 倍 */
.s1-fg{transform:translateZ(900px) scale(.6)}
.pillar.l{left:5vw;transform:translateX(calc(var(--p,0) * -62vw))}
.pillar.r{right:5vw;transform:translateX(calc(var(--p,0) * 62vw))}
```

## 3.5 石柱与门洞的尺寸（防止挤窄门洞）

| 元素 | 数值 | 说明 |
|---|---|---|
| 石柱宽 | **15vw**（不是 19vw） | 19vw 会把门洞挤窄，标题放不进去 |
| 石柱位置 | 左 `left:5vw` / 右 `right:5vw` | |
| 门洞净宽 | 约 60vw | |
| 前景白花 | 左 `-6vw` 宽 34vw、右 `-8vw` 宽 38vw、中 `30vw` 宽 26vw | 必须用 `scale(.6)` 补偿才进得了画面 |
| 雪山 | 用平滑曲线 `C` 与 `Q`，**不要折线三角形** | 折线看起来生硬 |

## 3.5b 门洞的光影逻辑（决定标题能不能读）

**这一条比构图更重要。** 「门洞中心留白」不是「留一块浅蓝天空」，而是「留一块逆光的暗」。浅蓝天 + 白标题的对比度约 1.8:1，读不出来；靠 CSS 径向暗斑去补，就会在字周围糊出一圈脏灰——这是 V4 与 P1-V1 两次翻车的同一个根因。

正确的光：

| 区域 | 明暗 | 理由 |
|---|---|---|
| 门外远景（雪山、天空） | **亮**，清晨天光 | 这是"穿过去之后"要去的地方 |
| 门洞内侧（柱内侧、地面、三人所在） | **压暗**，比远景低 2–3 档 | 逆光；观者站在暗处往外看 |
| 门框边缘 | 一道极细的硬边高光 | 光的边界要清楚，才像真门 |

三个连带收益，一次解决三件事：

1. **标题白字压暗部**，对比度自然够，不需要任何 scrim。
2. **三个人物变成半剪影**，只留边缘光——"抠图贴纸感"自动消失，这是最省力的解法，比要求重画三种光照可靠得多。
3. **"穿门"有戏**：从暗门洞推进到明亮雪山，明暗本身就在讲前进。

## 3.6 标题版式

| 项 | 规定 |
|---|---|
| 主标题 | 「胡颀睿」黑体 900 / 96px / 行高 1.0 / 字距 -.03em |
| 英文名 | 「REED」Inter 500 / 24px / 字距 .3em / 全大写 |
| 副标 | 「AI 内容策略 · 产品运营 · 品牌公关」18px（--t2）/ 透明度 .75 |
| 位置 | 门洞中心，垂直 50%，水平居中；左右各留 ≥ 20vw 空白 |
| 遮罩 | **禁止**用 CSS 径向暗斑找底。可读性由 3.5b 的门洞逆光承担；最多允许 1px 极淡投影 `0 2px 12px rgba(14,14,12,.28)` |
| 退场 | 滚动 0→70% 开始淡出，88% 归零（55% 太早，中段会空） |

## 3.7 提示词｜首屏主画面（中英文）

**中文：**

> 生成一幅古典建筑景观，用于网页首屏。视点站在**门洞内侧的暗处**向外看：画面左右两排高大古典石柱由画框外伸入（柱头与柱础都在画外），柱身内侧是深的暗部，只在上缘勾一道极细的硬边高光。门洞内侧的地面是浅灰石板，处于阴影中，比门外暗两到三档。透过门洞是**明亮**的远景：连绵雪山呈冷灰蓝，山顶积雪，雪山上方的清晨天空从地平线的淡青灰渐变到上部的冷天蓝。门外的亮与门内的暗形成明确的明暗边界，**整幅画的光从门外射进来，是逆光**。
>
> 色彩：雪山的白不要纯白，偏灰偏冷；天空的蓝要**灰、要退**，不要高饱和的青蓝；湖面（若入画）用灰蓝 `#7fa8bf` 一类的低饱和色，**严禁荧光青蓝**。整幅画的颜色克制在三个色相内：石灰米、冷灰蓝、一点暖金。
>
> 质感：可见的油画笔触与颜料厚度，山体与天空都要有笔触方向，不要均匀渐变、不要照片级平滑渲染。
>
> **横幅 16:9。画面里不要任何文字、标签、边框、圆形辅助线、水印。不要人物，不要花，不要堤道栈桥。**

**English:**

> A classical architectural vista for a website hero. The viewer stands **in the shadowed interior of the gate**, looking outward. Two rows of tall Doric columns enter from beyond the frame edges (capitals and bases both cropped out), their inner faces in deep shadow, with one thin hard rim highlight along the upper edge. The ground inside the portal is pale grey stone paving, in shade, two to three stops darker than outside. Beyond the gate: a **bright** vista — rolling snow-capped mountains in cool grey-blue, and above them an early-morning sky grading from pale grey-cyan at the horizon to cool azure higher up. The brightness outside against the darkness inside forms a crisp light boundary; **all light comes from beyond the gate — this is backlit.**
>
> Palette: snow is not pure white but cool grey; the sky blue is **muted and receding**, never saturated cyan; any water reads low-saturation grey-blue like `#7fa8bf` — **no neon turquoise**. Hold the whole image to three hues: limestone cream, cool grey-blue, a touch of warm gold.
>
> Texture: visible oil brushwork and paint body; directional strokes in both mountain masses and sky. No smooth gradient, no photo-realistic rendering.
>
> **16:9 landscape. No text, no labels, no frames, no circular guides, no watermarks. No figures, no blossoms, no causeway or pier.**

**注意**：如果 Gemini 的画面里出现了文字，用这条追加提示：`Remove all text, labels, frames and circular guide lines. Keep only the gate, the columns and the vista. No people, no flowers, no path.`

## 3.7b 提示词｜门洞里的三位借形人物（诙谐感的第一个落点）

**这三个人是全站的"预告片"：读者一进站就知道这个网站要把古典人物放进今天的生活里。**

| 位置 | 借形 | 现代物件 | 尺寸 |
|---|---|---|---|
| 门洞左侧、靠左柱 | M02《蒙娜丽莎》 | 头戴监听耳机、手捧一杯冰美式 | 高 26vh |
| 门洞右侧、靠右柱 | M06《雅典学院》青年学者 | 怀里抱一台打开的笔记本电脑 | 高 26vh |
| 门洞右侧偏后 | M05《维纳斯的诞生》 | 低头看手机（屏幕朝上，不露内容） | 高 22vh |

**硬约束**：三人**不得进入门洞中心的天空留白区**（那是标题的位置），只能贴着左右两排石柱站立；随 `mid` 层一起向两侧退散。

**中文：**

> 在同一幅古典石柱门廊的画面里，加入三位**文艺复兴油画风格的借形人物**，他们站在门洞内侧、紧贴左右两排石柱，不占据画面正中的天空区域。左侧一位是**达·芬奇《蒙娜丽莎》式的女子**（四分之三侧身、双手交叠、含蓄微笑、深色长裙），头上戴着一副**银灰色监听耳机**，手里捧着一杯**加冰的美式咖啡**；右侧一位是**拉斐尔《雅典学院》式的卷发青年学者**（深红披风叠米白衬衫），怀里抱着一台**打开的银色笔记本电脑**；他身后稍远处是一位**波提切利《维纳斯的诞生》式的女子**（金棕色长发、米白长裙、赤足，着装完整），低头看着手里的**智能手机**。三人神态都保持古典油画的端庄克制，不看镜头，不笑。
>
> **借形不搬画**：只借这三个人物的姿态、头饰与服饰，不复刻任何一幅原画的场景、背景与构图；画面主体仍然是石柱门廊与远处雪山。风格：古典油画笔触 + 现代摄影构图，光线与石柱一致（清晨明亮偏冷）。**横幅 16:9。画面里不要任何文字、标签、边框、水印；不要出现多余的现代物件。**

**English:**

> In the same classical colonnade scene, add three **Renaissance oil-painting figures borrowed in likeness only**, standing inside the portal tight against the left and right column rows, never occupying the central sky area. Left: a woman **in the manner of Leonardo's Mona Lisa** (three-quarter turn, folded hands, restrained smile, dark gown), wearing **silver-grey studio headphones** and holding an **iced Americano**. Right: a curly-haired young scholar **in the manner of Raphael's School of Athens** (crimson cloak over cream shirt), cradling an **open silver laptop**. Slightly behind him: a woman **in the manner of Botticelli's Birth of Venus** (golden-brown long hair, cream gown, barefoot, fully clothed), looking down at a **smartphone** in her hand. All three keep the composed, restrained expression of classical painting — no eye contact, no laughing.
>
> **Borrow the figure, not the painting**: take only posture, headwear and costume; do not reproduce any original scene, background or composition. The subject remains the colonnade and the distant snow mountains. Style: classical oil brushwork with modern photographic composition; lighting consistent with the columns (bright cool morning). **16:9 landscape. No text, no labels, no frames, no watermarks; no extra modern objects.**

**验收追加**：
- [ ] 三个人物**没有**进入门洞中心的天空区
- [ ] 每人只有 1 件现代物件（耳机+咖啡算 2 件，已是上限）
- [ ] 人物神态端庄，没有表情包式的笑
- [ ] 看得出是"那幅画里的人"，但不是那幅画本身

## 3.8 验收

- [ ] 滚动时石柱真的向两侧分开并放大，不是淡出
- [ ] 前景白花在静止开屏时**可见**（靠 `scale(.6)` 补偿）
- [ ] 标题落在门洞留白区，不压石柱与山体
- [ ] `perspective` 是 2200px，相机推进 1100px
- [ ] 穿门瞬间第 2 屏从 z:-480 飞到 z:0，无黑屏
- [ ] 雪山是平滑曲线，不是折线三角形
- [ ] 无横向滚动条
- [ ] 60fps（用 DevTools Performance 录一段确认）

---

# 第 4 部分｜第 2 屏：圆章目录（P2）

## 4.1 目标

暗调名画铺底，6 枚圆形徽章沿椭圆轨道公转，转到正前方时自动放大并亮起暖金光环。**这是全站唯一一个"看起来像装置"的屏，动效必须顺滑。**

## 4.2 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R04 旋转圆章 | 暗调名画铺底 + 6 枚圆形发光徽章 + 椭圆轨道 + 中央徽章放大亮起暖金光环 | Figma 编号 "18"、右侧面板 |
| R05 龟裂纹理 | 油画真实龟裂纹理、极简竖线小标 | JAN VAN EYCK 巨字 |
| R13 左右分栏海报 | 左侧暗部、右侧人物、竖排信息 | 海报上的人物与文字 |
| **M03 抱银鼠的女子** | 侧身回望的姿态、怀里的白貂、丝绒长袍、伦勃朗式明暗 | 原画的背景与构图、**原画本身绝不当底图** |

**动效参考**：`motion_videos/02b_liquid_cycle_main_example.mp4`（2160×2880 / 60fps / 14.35s）—— 原版圆章目录，逐秒看它的公转速度与放大时机。

## 4.3 构图骨架

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│                   ✦        ●R1                       │
│              ●R6            椭圆轨道         ●R2      │
│                                                      │
│         ●R5        ┌─────────────┐          ●R3      │
│                    │  中央徽章    │                   │
│                    │  210px 光环  │                   │
│                    └─────────────┘                   │
│         ●R4                                          │
│                    章节大标题                          │
│                    （随中央章变化）                     │
│  I                                                    │
│  II        底图：《抱银鼠的女子》巨幅肖像（暗调）        │
│  III                                                 │
└──────────────────────────────────────────────────────┘
```

## 4.4 规格

| 项 | 数值 |
|---|---|
| 轨道 | 椭圆，宽 **78vw**、高 **30vh**，`24s` 一圈，匀速线性 |
| 徽章直径 | 常规 96px，转到正前方放大到 **120px（1.25×）** |
| 中央章 | 常驻 210px，暖金光环 `box-shadow:0 0 0 1px var(--gold), 0 0 60px rgba(201,165,92,.45)` |
| 徽章反向自转 | 内部头像容器反向 `rotate(-angle)`，保持永远正立 |
| 数量 | 6 枚（对应第 3–8 屏主角） |
| 重叠 | **任何位置都不得重叠**（实测 24s 全程无重叠） |
| 底图 | 《抱银鼠的女子》重绘，暗调，叠龟裂纹理 |
| 章节标题 | 中央章下方 48px，随转到的章切换，`opacity` 交叉淡入 |
| 悬停 | 公转暂停，中央章放大到 1.3× |
| 点击 | 平滑滚动到对应屏 |

## 4.5 提示词｜第 2 屏底图（中英文）

**借形说明**：借的是**达·芬奇《抱银鼠的女子》（M03）里那个侧身回望的女子形象**——姿态、怀里的白貂、丝绒长袍、伦勃朗式明暗。**不借原画的背景、构图与尺寸比例，更不能把原画当底图直接铺。** 这一屏的底图必须是一张重新绘制的原创肖像。

**中文：**

> 生成一幅竖构图的古典油画肖像，作为暗调网站的整屏背景。**人物形象借自达·芬奇《抱银鼠的女子》，但必须重新绘制，不要复制原画**：画面主体是一位侧身回望的年轻女子，面部朝向画面右侧，神情安静克制；她头戴深色发带，额前有一枚细小宝石，身穿深红与深绿交织的丝绒长袍，颈间有细链，怀里抱着一只**雪白的白貂**（白貂的毛色要干净，不要画成灰色或棕色）。背景是**极深的墨绿到黑**，几乎完全隐入黑暗，只有左上方有一束极弱的冷光打在她的脸侧、锁骨与白貂身上，形成柔和的伦勃朗式明暗过渡。整幅画有真实的油画龟裂纹理（craquelure），细密的裂纹均匀分布在颜料表面，颜料有厚度感。画面右侧与下方有大面积纯暗部留白（这是留给文字与圆章轨道的区域）。
>
> 风格：文艺复兴油画，暗调，克制，博物馆级打光。**竖构图 3:4。不要任何文字、标签、边框、水印；不要现代物件；皮肤不要塑料感，手指数量必须正确。**

**English:**

> A vertical classical oil portrait as a full-screen dark background for a website. **The figure is borrowed in likeness from Leonardo's Lady with an Ermine, but must be repainted — do not reproduce the original**: a young woman glancing back over her shoulder, face turned toward the right edge, quiet restrained expression; dark ribbon in her hair with a small gem at the brow; deep crimson and forest-green velvet gown with a fine chain at the neck; she cradles a **snow-white stoat** (clean white fur, not grey or brown). Background is **near-black deep green fading to black**, almost entirely swallowed by darkness; only a faint cool light from the upper left grazes her cheek, collarbone and the stoat, creating soft Rembrandt-like chiaroscuro. Authentic oil craquelure evenly across the painted surface, paint with visible thickness. Large areas of pure shadow at the right and bottom of the frame (reserved for text and the medallion orbit).
>
> Style: Renaissance oil painting, low-key, restrained, museum lighting. **3:4 portrait. No text, no labels, no frames, no watermarks, no modern objects; no plastic-looking skin; correct number of fingers.**

**圆章头像**（6 枚，对应第 3–8 屏主角，**每枚必须点名借的是哪幅画**）：

| 徽章 | 对应屏 | 借形 | 一眼能认出的特征 |
|---|---|---|---|
| 1 | 第 3 屏 单向空间 | M05《维纳斯的诞生》 | 金棕色长发、赤足、手里一支黑色马克笔 |
| 2 | 第 4 屏 播客 | M04《戴珍珠耳环的少女》 | 蓝黄头巾、珍珠耳环、头巾外架着监听耳机 |
| 3 | 第 5 屏 AI 新榜 | M03《抱银鼠的女子》 | 怀里的白貂、丝绒长袍 |
| 4 | 第 6 屏 START | M07《自由引导人民》 | 举臂前行的姿态、高举的手机 |
| 5 | 第 7 屏 HUG | M11 布格罗《牧羊女》 | 亚麻长裙与围裙、赤足、捧着的陶杯 |
| 6 | 第 8 屏 双拆解 | M08《杜普医生的解剖课》 | 宽檐帽医生、围观的学者 |

> 中文：生成 6 枚圆形肖像徽章，每枚是一位借形人物的胸像，**正面略侧**，神情各异但都保持古典油画的端庄。依次为：① 借《维纳斯的诞生》的女子（手持黑色马克笔）；② 借《戴珍珠耳环的少女》的女子（蓝黄头巾、珍珠耳环、头巾外架银灰监听耳机）；③ 借《抱银鼠的女子》的女子（怀抱白貂）；④ 借《自由引导人民》的举臂女子（高举一部手机，着装完整）；⑤ 借布格罗《牧羊女》的女子（亚麻长裙与围裙、双手捧陶杯）；⑥ 借《杜普医生的解剖课》的宽檐帽医生（身后有两位学者）。统一深色背景，统一暖光，统一的油画质感与龟裂纹理。每枚单独输出，正方形 1:1，圆形裁切后主体居中，头顶留 8% 余量。**每枚只放 1 件现代物件；不要任何文字；手指数量必须正确。**
>
> English: Six circular portrait medallions, each a bust of a borrowed figure, front-facing with slight turn, distinct yet all keeping classical composure. In order: (1) a woman after *The Birth of Venus* holding a black marker; (2) a woman after *Girl with a Pearl Earring* — blue-and-yellow turban, pearl earring, silver-grey headphones over the turban; (3) a woman after *Lady with an Ermine* cradling the stoat; (4) an arm-raising woman after *Liberty Leading the People*, holding a smartphone aloft, fully clothed; (5) a woman after Bouguereau's *The Shepherdess* — linen gown and apron, both hands around a ceramic mug; (6) a wide-brimmed-hat physician after *The Anatomy Lesson of Dr. Tulp* with two scholars behind. Consistent dark background, consistent warm key light, consistent oil texture and craquelure. Output each separately, 1:1 square, subject centered with 8% headroom for circular cropping. **One modern object per medallion; no text; correct number of fingers.**

## 4.6 验收

- [ ] 6 枚徽章 24s 公转全程**零重叠**
- [ ] 中央章光环是暖金色，不是白色或蓝色
- [ ] 徽章内头像始终正立（反向自转生效）
- [ ] 悬停暂停，移开恢复
- [ ] 章节标题随中央章切换，无闪烁
- [ ] 底图有龟裂纹理，不是纯色渐变
- [ ] 左侧罗马数字**距左 14px**，不压徽章

---

# 第 5 部分｜第 3 屏：单向空间（P3）

> **这是最长的一屏，分四个子区。必须先把四个子区都排完，再统一加动效。**

## 5.1 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R06 维纳斯白板 | 明亮暖紫红/米白墙面会议室、维纳斯站白板前画上升曲线、门徒围坐白长桌、桌上矿泉水瓶/纸巾盒/笔记本/牛皮纸书 | 画面上的所有文字标注；严禁画成暗绿地牢 |
| R18 Creative Intelligence | 数据用圆形气泡、每章换底色、胶囊标签 | 具体数据与品牌名 |
| R19 Selfhood | 米白卡片浮在满版图上、顶部三段彩色标签页、实物贴纸压边 | 英文文案与 emoji |
| **M05 维纳斯的诞生** | 站姿、金棕色长发、赤足、贝壳的承托关系（贝壳换成白板） | 原画的海面、贝壳与风神；**原画有裸露，服饰必须完整重设计** |
| **M06 雅典学院** | 围坐的学者群像、深色长袍 | 原画的建筑大厅与人数 |

## 5.2 子区 A：剧场（100vh）

| 项 | 数值 |
|---|---|
| 墙面 | `linear-gradient(180deg,#863447,#a9526b)`，占上 62% |
| 地面 | `linear-gradient(180deg,#e8dfd2,#cfc4b2)`，占下 38% |
| 白板 | 左 36%、上 17%、宽 30vw、高 36vh，米白 `#f7f5ef`，1px 描边 |
| 白板内容 | SVG 网格 + 上升曲线（`stroke-dashoffset` 随滚动生长）+ 「100.9 万」标注 |
| 长桌 | 左 14% 右 14%、底部 9%、高 17vh，梯形 `clip-path` |
| 人物 | 5 个贴纸式剪影：锐边 + 1px 描边 + **无投影** |
| 桌面物件 | 矿泉水瓶、纸巾盒、笔记本电脑、牛皮纸书，四个 i 元素 |
| 标题 | 距顶 120px、距左 42px，黑体 900 / 48px，下面垫径向暗遮罩 |

**贴纸语言**：`box-shadow:0 0 0 1px #1a1917`，**禁止投影与圆角**。

## 5.3 子区 B：数据气泡

| 项 | 数值 |
|---|---|
| 形状 | 正圆 |
| 直径 | 340 / 290 / 250 / 210px（按数值量级分档） |
| 填充 | 浅青 `#cae2e2` / 荧光绿 `#b4ff6a` / 米白 `#f0e7d8` / 暖金 `#c9a55c` |
| 圆内顺序 | 图标（32px，1.25 描边，酒红）→ 数字（Inter 600）→ 名称（黑体 700 / 18px）→ 补充（13px） |
| 对齐 | 四个圆心同一水平线 |
| 悬停 | `scale(1.04)`，`.5s --ease` |

**为什么不用柱状图**：100.9 万 vs 26,001 量级差太远，柱状图会一根撑满、其余三根看不见。

## 5.4 子区 C：案例 A

**结构**：满版场景图 + 米白卡片浮起 + 彩色标签页 + 条目图标 + 结果色块 + 贴纸压边。

| 项 | 数值 |
|---|---|
| 卡片 | 宽 760px、底色 `#f0e7d8`、内边距 56px、1px 描边 |
| 彩色标签页 | 高 52px，三段：浅青 40% / 荧光绿 30% / 米白深 30%，`margin:0 -56px 40px` 顶到卡片边 |
| 卡片标题 | 黑体 900 / 48px / 行高 1.15 |
| 导语 | 黑体 400 / 22px / 行高 1.8 / 栏宽 480px（**不用宋体**） |
| 条目 | 网格 `32px + 1fr`，间距 16px；标题黑体 700 / 22px；正文 18px / 2.0 / 680px |
| 结果色块 | 酒红底 `#863447` + 米白字；左 72px Inter 数字，右 16px 说明 |
| 金句 | 宋体 400 / 24px / 1.7 / 左 2px 酒红竖线 / 栏宽 480px（**全屏唯一衬线**） |
| 贴纸 | 2 个，压卡片右边缘外侧，`rotate(6deg)` / `rotate(-8deg)` |
| 折叠 | 「复盘与改进 · 2 项」，V5 原生 `<details>` |

**条目图标映射**（必须每项配图标）：

| 条目 | 图标 |
|---|---|
| 重构切入点 | `help`（圆圈问号） |
| 互评定标题与克制正文 | `grid`（网格） |
| 评论区互动与视频联动 | `chat`（对话气泡） |
| 播客热点借势 | `loop`（循环箭头） |
| 复盘补全追踪 | `link`（链环） |

## 5.5 子区 D：案例 B

| 项 | 数值 |
|---|---|
| 布局 | 四张卡，`grid-template-columns:repeat(4,284px)`，`gap:20px` |
| 卡填充 | 浅青 `#cae2e2` / 荧光绿 `#b4ff6a` / 米白 `#f0e7d8` / 淡紫 `#c5baca` |
| 卡内顺序 | 图标（32px 酒红）→ 标题（黑体 900 / 24px）→ 结果行（16px，`flex:1` 撑满）→ 折叠入口 |
| 图标映射 | 建筑 / 双人 / 卡片 / AI 星芒 |
| 折叠入口对齐 | `.tile .keep{flex:1 1 auto}` 把 summary 压到同一基线 |
| 文字色 | 卡内一律 `#1a1917` |

## 5.6 提示词｜第 3 屏剧场主图（中英文）

**借形说明**：主图借的是**波提切利《维纳斯的诞生》（M05）里维纳斯的形象**——站姿、金棕色长发、赤足、以及"被托举着站在画面里"的关系（贝壳换成白板）。围坐的五位学者借**拉斐尔《雅典学院》（M06）**的学者群像。**不借原画的场景、背景、贝壳、海面与人物数量；必须重新绘制。** 服饰必须完整（原画有裸露），不借宗教或神话叙事。

**中文：**

> 生成一幅横幅古典油画场景，作为网站的剧场主图。场景是一间**现代会议室**，但墙面涂成明亮的暖紫红色（偏酒红，不要暗绿，不要阴森），下半部是有纹理的米白色，地面是浅色木质或水磨石。画面左侧有一块大型立式白板，白板上是手绘的坐标系与一条**明显上升的曲线**，曲线末端旁边有一个小小的空白标注位。
>
> 白板前站着一位**借形自波提切利《维纳斯的诞生》的女子**（金棕色长发披肩、米白色长裙、赤足、**着装完整**），她保持原画里那种安静站立的姿态，侧身面向白板，右手持一支**黑色马克笔**正在画曲线，神情专注克制，不看镜头。画面中下部有一张**白色长桌**，桌边围坐着五位**借形自拉斐尔《雅典学院》的男性学者**（深色长袍、卷发、神情各异、坐姿端庄），桌面上摆放着：一瓶透明矿泉水、一盒方形纸巾、一台打开的笔记本电脑、一捆用牛皮纸绳捆好的精装书——每个物件都有接触阴影，稳稳放在桌面上。
>
> **借形不搬画**：只借这两个形象的姿态、发型与服饰，不复刻任何一幅原画的场景与构图；画面主体是这间会议室。光线：明亮的室内日光从左上方斜射，整体通透明亮，**不要暗调，不要聚光灯，不要戏剧化阴影**。风格：古典油画笔触 + 现代室内摄影构图，暖紫红与米白的对比，颜料有厚度，人物皮肤不要塑料感。**横幅 16:9。画面里不要任何文字、数字、标签、界面元素、水印；手指数量必须正确。**

**English:**

> A wide classical oil-painting scene for a website's theater section. Setting: a **modern meeting room** whose walls are painted a bright warm plum-red (wine-leaning, NOT dark green, NOT gloomy), with a textured cream lower half and pale wood or terrazzo flooring. On the left, a large freestanding whiteboard showing a hand-drawn coordinate grid and a **clearly rising curve**, with a small empty slot for a label at the curve's end.
>
> Before the board stands a woman **borrowed in likeness from Botticelli's Birth of Venus** — golden-brown long hair, cream gown, barefoot, **fully clothed** — keeping the original's quiet standing poise, turned in profile toward the board, a **black marker** in her right hand mid-stroke, focused and composed, no eye contact. In the lower-center, a **white long table** with five male scholars **borrowed in likeness from Raphael's School of Athens** (dark robes, curly hair, varied expressions, upright posture). On the table: a clear water bottle, a square tissue box, an open laptop, and a stack of hardcovers tied with kraft-paper twine — each object grounded with a contact shadow.
>
> **Borrow the figure, not the painting**: take only posture, hair and costume; do not reproduce any original scene or composition. The subject is this meeting room. Lighting: bright indoor daylight raking from the upper left, airy and luminous — **no low-key, no spotlights, no theatrical shadows**. Style: classical oil brushwork meets modern interior photography; plum-red against cream; visible paint thickness; no plastic-looking skin. **16:9 landscape. No text, no numbers, no labels, no UI, no watermarks; correct number of fingers.**

**注意**：这条提示词的核心是「**不要暗绿地牢**」。原方案在这一屏被生成成了暗绿地牢，所以中文提示里重复强调了三次"明亮"、"不要暗调"。

## 5.7 验收

- [ ] 剧场是**明亮暖紫红**，不是暗绿地牢
- [ ] 白板曲线随滚动生长，不是静态
- [ ] 数据是圆形气泡，圆内有图标，四个圆心同一水平线
- [ ] 案例 A 卡片是米白浮在满版图上，顶部有彩色标签页
- [ ] 每个条目都有线性图标，图标**不是实心黑块**
- [ ] 结果是一个酒红色块 + 72px 数字，不是一行文字
- [ ] 案例 B 是四张色块卡，四个不同色，折叠入口在同一基线
- [ ] 全屏宋体只出现在金句一处
- [ ] 左侧罗马数字距左 14px

---

# 第 6 部分｜第 4 屏：播客（P4）

## 6.1 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R07 古典人物+现代物件 | 古典人物戴现代耳机同框不违和的手法、侧逆光、深色背景 | 粉色泡泡糖这个具体道具；画面上的文字 |
| R15 悬浮气泡 | 人物上方极简悬浮气泡、气泡与人的空间关系 | I love you 气泡、mehmetgeren 水印 |
| R13 左右分栏 | 左侧暗部放表格、右侧人物 | 海报人物 |
| **M04 戴珍珠耳环的少女** | 蓝黄头巾、珍珠耳环、回眸的姿态、侧逆光 | 原画的深色背景（改用深墨丝绒）、原画本身 |

**动效参考**：`motion_videos/01_108supply_loop.mp4`（声波环呼吸节奏）。

## 6.2 构图骨架

```
┌──────────────────────────────────────────────────────┐
│  I                                    ✦ 声波环 ×3    │
│  II                        ┌────────┐  （同心扩散）   │
│  III        深墨绒布暗场     │ 珍珠少女 │               │
│  IV                        │ + 监听耳机│  暖侧逆光     │
│  V                         │ + 托手机  │               │
│  VI                        └────────┘               │
│  VII                                                 │
│  ┌──────────────────┬──────────────────────────┐    │
│  │ 左 5 列：节目表格  │ 右 7 列：4 枚声波节点      │    │
│  │ 节目/标题/署名/数据│ 10:51 46:13 01:05:08 01:27:32│  │
│  └──────────────────┴──────────────────────────┘    │
│              SVG 百叶窗遮罩揭开下一屏                  │
└──────────────────────────────────────────────────────┘
```

## 6.3 规格

| 项 | 数值 |
|---|---|
| 底色 | 深墨 `#141210`，叠丝绒质感（`repeating-linear-gradient` 极低透明度） |
| 人物位置 | 居中偏上，高约 62vh |
| 声波环 | 3 圈同心圆，从耳机外圈向外扩散，周期 4.7s，`opacity` 0.3→0 |
| 节目表格 | 5 列：节目 / 单期标题 / 主播与署名 / 数据 / 收听；只有横线；数字列 tabular-nums 右对齐 |
| 声波节点 | 4 枚，横向排列，每枚：时间（Inter 500 / 22px）+ 主题（16px）；节点用 1px 圆圈 + 细线串联 |
| 页尾转场 | SVG 百叶窗遮罩（`clip-path` 条纹）向上揭开 |
| 披露 | 「精选试听片段 · 4 段」可折叠 |

## 6.4 提示词（中英文）

**借形说明**：借的是**维米尔《戴珍珠耳环的少女》（M04）里那个回眸少女的形象**——蓝黄头巾、珍珠耳环、四分之三侧身回望。**不借原画的深色背景（原画背景改用深墨丝绒布）、不搬原画，必须重新绘制。** 诙谐点在于：她的神态和原画一样安静克制，头上却架着一副今天录音棚里的监听耳机。

**中文：**

> 生成一幅方形古典油画肖像。**人物形象借自维米尔《戴珍珠耳环的少女》，但必须重新绘制，不要复制原画**：主体是一位年轻女子，侧身四分之三朝向镜头并回眸，头戴蓝黄相间的头巾，左耳戴一颗硕大的珍珠耳环。她的**头上架着一副银灰色专业监听耳机**（头梁跨过头巾，耳罩贴在耳侧），右手托着一部智能手机，拇指停在屏幕上，神情安静略带好奇，**不笑、不看镜头耍宝**。背景是**深墨色丝绒布**，有柔和的褶皱，几乎完全隐入黑暗。光源从右后方来，形成温暖的侧逆光，在她的头巾边缘、珍珠和耳机金属件上勾出细亮的高光。
>
> **借形不搬画**：只借头巾、珍珠耳环与回眸姿态，不复刻原画的背景与构图；耳机与手机是画面里唯二的现代物件。风格：维米尔式古典油画，深墨背景，暖侧逆光，细腻的皮肤质感与颜料厚度，**皮肤不要塑料感**。**正方形 1:1。不要任何文字、界面元素、水印；不要粉色泡泡糖；不要手串；手指数量必须正确。**

**English:**

> A square classical oil portrait. **The figure is borrowed in likeness from Vermeer's Girl with a Pearl Earring, but must be repainted — do not reproduce the original**: a young woman in three-quarter profile glancing back, wearing a blue-and-yellow turban and a large pearl earring on her left ear. **A pair of silver-grey professional studio headphones rests over her head** — the headband crossing the turban, earcups against her temples. Her right hand holds a smartphone, thumb resting on the screen, expression quiet and faintly curious, **no laughing, no mugging at the camera**. Background: **deep ink-black velvet drapery** with soft folds, almost entirely lost in shadow. Warm rim light from the rear right, tracing bright highlights along the turban's edge, the pearl, and the headphone's metal parts.
>
> **Borrow the figure, not the painting**: take only the turban, the pearl and the glance; do not reproduce the original background or composition. The headphones and the phone are the only two modern objects. Style: Vermeer-like classical oil painting, near-black ground, warm rim light, delicate skin rendering with visible paint thickness, **no plastic-looking skin**. **1:1 square. No text, no UI, no watermarks; no pink bubblegum; no bead bracelet; correct number of fingers.**

## 6.5 验收

- [ ] 耳机是戴在头巾外，不是戴在头巾下
- [ ] 声波环从耳机外圈扩散，不是从画面中心
- [ ] 节目表格只有横线，数字右对齐
- [ ] 4 枚声波节点的时间与文案一字不差
- [ ] 百叶窗转场不是淡入淡出
- [ ] 深墨底上文字对比度 ≥ 7:1

---

# 第 7 部分｜第 5 屏：AI 新榜（P5）

## 7.1 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R08 键盘与桌面 | 人物偏右、CRT 偏左、键盘在前景形成横向引导线、桌面物件排布 | 画面上的文字 |
| R09 CRT 显示器 | 米白复古 CRT、屏幕内容（古典画 + 现代界面混搭）、桌面光影 | 屏幕里的 Working! 字样 |
| R10 大字穿插 | 巨大字体与画面元素互相穿插遮挡、字与人物的图层关系 | 画面上的具体文字 |
| R05 龟裂纹理 | 龟裂肌理 | JAN VAN EYCK 巨字 |
| **M03 抱银鼠的女子** | 侧身回望、怀里的白貂、丝绒长袍 | 原画背景与构图；**不要把原画当底图** |
| **M01 创造亚当** | 两只即将相触的手（只出现在 CRT 屏幕里，作为屏幕内容） | 整幅壁画、人物全貌、任何宗教叙事 |

## 7.2 构图骨架

```
┌──────────────────────────────────────────────────────┐
│                     ┌──────────┐                     │
│   ┌─────────┐       │  人物     │  ← 偏右             │
│   │ CRT 显示器│      │ 抱白貂    │                     │
│   │ 屏幕微光  │      │ 敲键盘    │                     │
│   └─────────┘       └──────────┘                     │
│  ══════════════════════════════════════  ← 键盘引导线 │
│  ┌──────────────────────────────────────┐            │
│  │ 四类原创 2×2 卡片                      │            │
│  ├──────────────────────────────────────┤            │
│  │ 5 步横向流程图（随滚动点亮）            │            │
│  ├──────────────────────────────────────┤            │
│  │ 3 栏方法论：222 篇 → 9 份模板          │            │
│  ├──────────────────────────────────────┤            │
│  │ 全宽 1px 横线 + 9 篇代表作大表          │            │
│  └──────────────────────────────────────┘            │
└──────────────────────────────────────────────────────┘
```

## 7.3 规格

| 项 | 数值 |
|---|---|
| 底色 | 暖灰 `#dcd8cc`（取自 R08 桌面色调） |
| CRT 位置 | 左 8%、上 22%、宽 26vw |
| 人物位置 | 右 22%、上 18%、高 58vh |
| 键盘 | 前景横向，占宽 60%，形成引导线 |
| 四类原创 | 2×2 网格，每张卡：图标 + 标题 + 数据；卡片纯色平涂，四张四个色 |
| 流程图 | 5 步横向，1px 圆圈节点 + 1px 细线；随滚动逐节点点亮（`--gold`） |
| 方法论 3 栏 | 222 篇 → 9 份模板：三个数字用 72px Inter，箭头用 1px 线 + 小三角 |
| 代表作大表 | 全宽，9 行，列：文章与日期 / 阅读 / 栏目与看点 / 原文；只有横线；阅读列右对齐 tabular-nums |
| 披露 | 「全部 9 篇 · 展开」 |

## 7.4 提示词（中英文）

**借形说明**：这一屏有**两处借形**，都是笑点。
- 主体借**达·芬奇《抱银鼠的女子》（M03）**的女子形象——侧身、怀里的白貂、丝绒长袍。她怀里抱着白貂，双手却在敲键盘。
- CRT 屏幕里的画面借**米开朗基罗《创造亚当》（M01）**——只借"两只手即将相触"这一个局部，屏幕上呈现的是**手指几乎碰到但没碰到**的那一瞬。**不搬整幅壁画，不出现上帝与亚当的全身，不带任何宗教叙事。**

**中文：**

> 生成一幅横幅古典油画场景。**主体形象借自达·芬奇《抱银鼠的女子》，但必须重新绘制，不要复制原画**：一位文艺复兴风格的年轻女子，怀里抱着一只**雪白的白貂**（白貂的头探向画面左侧的一台显示器），双手在**一台发光的米白色机械键盘**上打字，十指自然地落在键帽上。她面前桌面的左侧放着一台**米白色的复古 CRT 显示器**，屏幕亮着，屏幕里**只显示一个局部：两只手即将相触、指尖之间留着一道缝隙**（借自米开朗基罗《创造亚当》的手部特写，不出现人物全身，不带宗教叙事），并混着几块模糊的现代界面色块。桌面右侧有一叠用荧光笔标记过的文稿。键盘在画面最前景，横向贯穿，形成引导线。
>
> **借形不搬画**：只借这两处形象，不复刻任何一幅原画的场景与构图；画面主体是这张办公桌。光线：室内暖光，CRT 屏幕发出微弱的冷白光补在她的下巴与键盘上。风格：古典油画笔触 + 现代办公物件混搭，暖灰与米白为主调，颜料有厚度，皮肤不要塑料感，**键盘与显示器必须有接触阴影，稳稳放在桌面上**。**横幅 16:9。画面里不要任何文字、界面文字、标签、水印；手指数量必须正确（这是本图最关键的一条）。**

**English:**

> A wide classical oil-painting scene. **The main figure is borrowed in likeness from Leonardo's Lady with an Ermine, but must be repainted — do not reproduce the original**: a Renaissance-style young woman cradling a **snow-white stoat** (the stoat's head angled toward a monitor at frame left), both hands typing on a **glowing cream-colored mechanical keyboard**, fingers resting naturally on the keycaps. To the left on the desk sits a **cream retro CRT monitor**, powered on; its screen shows **only a detail — two hands about to touch, a gap left between the fingertips** (borrowed from Michelangelo's Creation of Adam, no full figures, no religious narrative), blended with a few blurred modern interface blocks. At frame right, a stack of manuscripts marked with highlighter. The keyboard spans the extreme foreground horizontally, acting as a leading line.
>
> **Borrow the figure, not the painting**: take only these two likenesses; do not reproduce any original scene or composition. The subject is this desk. Lighting: warm interior light; the CRT casts a faint cool-white glow upward onto her chin and the keyboard. Style: classical oil brushwork colliding with modern office objects, warm grey and cream dominant, visible paint thickness, no plastic-looking skin; **the keyboard and monitor must sit on the desk with contact shadows**. **16:9 landscape. No text, no UI text, no labels, no watermarks; correct number of fingers — this is the single most critical constraint of this image.**

## 7.5 验收

- [ ] CRT 偏左、人物偏右、键盘在前景形成横向引导线
- [ ] 5 步流程图是 1px 圆圈节点 + 1px 细线，**不是带箭头的色块**
- [ ] 9 篇代表作表格只有横线，阅读列右对齐
- [ ] 柱状/圆形都没有（这一屏不用气泡，用表格与流程图）
- [ ] 四类原创是 2×2 色块卡，不是四堆文字

---

# 第 8 部分｜第 6 屏：START（P6）

## 8.1 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R11 鼠尾草绿 | （本屏用暖橘，只借它的低对比温柔配比） | 界面元素 |
| R13 左右分栏 | 左侧暗部放字、右侧人物 | 海报人物 |
| **M07 自由引导人民** | 举臂前行的领队姿态、身后跟随的群像、向前推进的动势 | 原画的旗帜与战场、原画的人物数量；**原画有裸露，服饰必须完整重设计** |
| **M06 雅典学院** | 身后人群的学者形象（长袍、卷发） | 原画的建筑大厅 |
| — | 主图按第 8.4 提示词重绘 | |

## 8.2 版面顺序

```
① 一句话定位（黑体 900 / 48px，占宽 840px）
② 并排双表：痛点表 ｜ 竞品表（Mapstr / Wanderlog / 小红书+高德）
③ 4 列横向功能卡（可横向滑动）
④ 披露：「完整功能说明 · 4 项」
```

## 8.3 规格

| 项 | 数值 |
|---|---|
| 底色 | 暖橘 `#e9dcc8`（黄昏暖橘石柱广场的色调） |
| 一句话定位 | 黑体 900 / 48px / 行高 1.3 / 宽 840px |
| 双表 | 左表 3 行（人群/场景、痛点 3 条），右表 3 行（Mapstr、Wanderlog、小红书+高德）；两表各占 620px，中间 40px 间隙 |
| 表格样式 | 只有横线，`padding:10px 20px 10px 0`，首列宽 140px |
| 功能卡 | 4 张，宽 300px，横向 `overflow-x:auto` + `scroll-snap`；每张：序号（Inter 500 / 13px）+ 图标 + 标题（22px 700）+ 做法 + 巧思 |
| 功能性按钮 | HUG 那屏有真实可点的按钮；START 这屏做一个"一键复制路线"按钮，点击后 `aria-live` 提示"已复制" |
| 卡入场 | 从下 40px 上移 + 淡入，`stagger .08s` |

## 8.4 提示词（中英文）

**借形说明**：这一屏的笑点最集中。借的是**德拉克洛瓦《自由引导人民》（M07）**——那个举臂向前、身后跟着一群人的领队姿态。**原画里的三色旗换成一部举起的手机，原画里的战场换成黄昏的古典广场，原画里的人群换成背着痛包的年轻粉丝。** 身后人群的形象借**拉斐尔《雅典学院》（M06）**的学者（长袍、卷发、端庄）。**原画有裸露，服饰必须完整重设计；不搬原画，不复刻原画的构图。**

**中文：**

> 生成一幅横幅古典油画场景。**主体形象借自德拉克洛瓦《自由引导人民》里那位举臂前行的女子，但必须重新绘制，不要复制原画**：她站在画面偏左的显著位置，身体前倾、右臂高高举起，**举着的是一部智能手机**（屏幕朝向观众，屏幕上是抽象的地图色块与一条发光虚线，不出现文字），**身着完整的深红丝绒长裙叠米白衬衫，不裸露**；她神情坚定克制，不看镜头。她身后跟着三五位**借形自拉斐尔《雅典学院》的年轻学者**（卷发、长袍、神情端庄），其中两人肩上背着**透明 PVC 痛包**，包内清晰可见一只穿迷你古典斗篷的棉花娃娃和两枚徽章；另一人手里夹着一张**带几何镂空窗格的米白厚纸票根**。她身旁的空气中漂浮着一条**微光虚线路径**，路径上有几个小圆点标记。背景是黄昏暖橘色的欧洲古典石柱广场，夕阳从侧后方打在她的肩头与举起的手臂上。
>
> **借形不搬画**：只借举臂前行的姿态与身后跟随的群像关系，不复刻原画的旗帜、战场、人物数量与构图；画面主体是这场黄昏的巡礼。风格：文艺复兴至浪漫主义之间的油画笔触 + 现代追星物件混搭，黄昏暖橘调，颜料有厚度，皮肤不要塑料感，**手机、痛包、票根都要有接触阴影或合理的受力关系，不悬空**。**横幅 16:9。不要任何文字、界面文字、标签、水印；手指数量必须正确。**

**English:**

> A wide classical oil-painting scene. **The lead figure is borrowed in likeness from the arm-raising woman of Delacroix's Liberty Leading the People, but must be repainted — do not reproduce the original**: she stands prominently left of center, leaning forward, right arm raised high — **holding up a smartphone** (screen facing the viewer, showing abstract map blocks and a glowing dotted line, no text), **dressed fully in a crimson velvet gown over a cream shirt, no nudity**; her expression is resolute and composed, no eye contact. Behind her follow three to five young scholars **borrowed in likeness from Raphael's School of Athens** (curly hair, robes, dignified); two of them carry **transparent PVC ita-bags** over their shoulders, inside clearly visible a miniature cotton plush doll in a tiny classical cape plus two pin badges; another holds a **cream die-cut paper ticket stub with a geometric openwork pattern**. Beside her in the air floats a **faintly glowing dotted route line** punctuated by small circular markers. Background: a European classical colonnade piazza at dusk in warm apricot light, the setting sun raking across her shoulder and raised arm.
>
> **Borrow the figure, not the painting**: take only the raised-arm stride and the follower relationship; do not reproduce the original flag, battlefield, figure count or composition. The subject is this dusk pilgrimage. Style: oil brushwork between Renaissance and Romanticism colliding with modern fandom objects, dusk-apricot palette, visible paint thickness, no plastic-looking skin; **the phone, ita-bags and ticket must be physically grounded, not floating**. **16:9 landscape. No text, no UI text, no labels, no watermarks; correct number of fingers.**

## 8.5 验收

- [ ] 一句话定位在最顶部，占宽 840px
- [ ] 双表并排，各 620px，中间 40px
- [ ] 功能卡横向可滑，`scroll-snap` 生效
- [ ] 痛包、手机、票根、虚线路径四个物件都在
- [ ] 领队是**举臂前行的女子**（借《自由引导人民》），不是坐着或站着不动的学者
- [ ] 领队与身后人群**着装完整**，没有任何裸露
- [ ] 暖橘底色与第 5 屏暖灰、第 7 屏鼠尾草有区分但同属暖色系

---

# 第 9 部分｜第 7 屏：HUG（P7）

## 9.1 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R11 鼠尾草绿 | 鼠尾草绿与浅暖灰的温柔低对比、大面积留白 | 界面元素与文字 |
| R12 手与穿插字 | 手从画面外伸入的拼贴手法、手与主体关系 | SELF DOUBT IS SO OUT 红色大字 |
| **M11 布格罗《牧羊女》(1889)** | 赤足、亚麻长裙与围裙、极其平静的脸、柔和漫射光 | 牧羊杖、野外背景、站立姿态；**不搬原画** |

**动效参考**：`motion_videos/04_gsap_timeline_swap.mp4`（暖金高光依次扫过）。

## 9.2 版面顺序

```
① 一句话定位（黑体 900 / 48px）
② 并排双表：痛点表 ｜ 竞品表（How We Feel / Finch / Forest）
③ 3 列功能区（含可真实点击的「再拆小一点」按钮演示）
④ 披露：「对话规则 · 3 条」
```

## 9.3 规格

| 项 | 数值 |
|---|---|
| 底色 | 鼠尾草绿 `#dfe3d6`，叠极浅暖灰 |
| 小树 | 画面右侧，高 46vh，玻璃罩内，枝叶 4.7s 呼吸摇曳 |
| 手 | 2 只手从画面右边缘与下边缘伸入，1px 描边，无投影 |
| 一句话定位 | 黑体 900 / 48px / 宽 840px |
| 双表 | 同第 6 屏规格，左表痛点 3 条，右表 3 个竞品 |
| 功能区 | 3 列，每列：图标 + 标题 + 说明 + **可点的按钮** |
| 按钮演示 | 「还是觉得难，帮我再拆小一点」点击后，下方步骤文案从"10 分钟"→"1 分钟"→"10 秒"逐级切换，`aria-live="polite"` |
| 露水计数 | 0/3/7/15 滴，用 4 个小圆点表示，达成后填暖金 |
| 卡入场 | `stagger .08s` |

## 9.4 提示词（中英文）

**借形说明**：借的是**布格罗《牧羊女》（1889，M11）**——赤足、亚麻长裙叠粗布围裙、那张极其平静的脸、柔和的漫射光。**不借她的牧羊杖、不借原画的野外背景、不借她的站立姿态**（原画是站在田野里；这里改成坐在窗边）。牧羊杖换成一只温热的水杯，田野换成窗与鼠尾草绿。**不搬原画。**

**中文：**

> 生成一幅横幅古典油画场景。**主体形象借自布格罗《牧羊女》（1889），但必须重新绘制，不要复制原画**：一位古典牧羊女，盘发，穿亚麻长裙叠一条粗布围裙，**赤足**，神情极其松弛宁静，坐在亚麻软垫上。她**双手轻捧一只温热的米白陶瓷水杯**，杯口升起极淡的热气。她身旁的矮木几上放着一只**透明玻璃微缩生态盆栽**，罩内生长着一棵微微发光的小树，树梢挂着 7 颗晶莹的露水；旁边躺着一张印有简单纹样的暖黄厚棉纸卡与一本合上的亚麻封面日记本。背景是鼠尾草绿与暖灰交织的古典木窗，清晨斜阳透过窗格照在树叶上。画面右侧与下边缘各有一只手**从画外伸入**（只露出手与手腕，不露身体），姿态轻柔。
>
> **借形不搬画**：只借赤足、亚麻长裙与围裙、平静的脸与柔和漫射光；不借原画的牧羊杖、野外背景与站立姿态，不复刻原画构图。风格：布格罗式古典油画，柔焦，鼠尾草绿与暖灰的低对比，安静疗愈，颜料有厚度，皮肤不要塑料感，**陶杯与玻璃盆栽必须有接触阴影**。**横幅 16:9。不要任何文字、界面元素、水印；手指数量必须正确（两只手 + 两只画外伸入的手，共四只手）。**

**English:**

> A wide classical oil-painting scene. **The figure is borrowed in likeness from Bouguereau's The Shepherdess (1889), but must be repainted — do not reproduce the original**: a classical shepherdess with her hair in a bun, wearing a linen gown layered with a coarse apron, **barefoot**, utterly relaxed and serene, seated on a linen cushion. **Both hands cradle a warm cream ceramic mug**, the faintest steam rising. On a low wooden side table beside her: a **miniature glass terrarium** containing a softly glowing sapling with seven glistening dewdrops on its tips; nearby a warm-yellow heavy cotton-paper card with a simple motif and a closed linen-bound journal. Background: a classical wooden window where sage green meets warm grey, low morning sun raking through the mullions onto the leaves. At the right edge and bottom edge of the frame, two hands **enter from off-canvas** (only hands and wrists, no bodies), gently posed.
>
> **Borrow the figure, not the painting**: take only the bare feet, the linen gown and apron, the calm face and the soft diffuse light; do not take the original's staff, field background or standing pose, and do not reproduce its composition. Style: Bouguereau-like classical oil painting, soft focus, low-contrast sage and warm grey, quiet and healing, visible paint thickness, no plastic-looking skin; **the mug and the terrarium must have contact shadows**. **16:9 landscape. No text, no UI, no watermarks; correct number of fingers — two hands of hers plus two off-canvas hands, four in total.**

## 9.5 验收

- [ ] 小树枝叶按 4.7s 呼吸摇曳
- [ ] 两只手从画外伸入，不露身体
- [ ] 「再拆小一点」按钮真的能点，点击后步骤文案逐级缩短
- [ ] 露水计数 0/3/7/15 可读
- [ ] 鼠尾草绿底色，不是米白也不是深色
- [ ] 与第 6 屏同为浅色但底色不同（暖橘 vs 鼠尾草）

---

# 第 10 部分｜第 8 屏：产品双拆解（P8）

## 10.1 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R13 左右分栏海报 | 左侧暗部放字、右侧人物、竖排信息 | 海报上的人物与 1489/1491 数字 |
| R14 宴会戴 VR | 古典人物戴 VR 头显的荒诞混搭、宴会密集感 | 画面上的文字 |
| R15 悬浮气泡 | 气泡悬浮在人物上方的手法 | I love you 气泡与 emochi 水印 |
| **M08 杜普医生的解剖课** | 围观群像、医生与学者的关系、伦勃朗光 | 原画的尸体与解剖场面、人物数量与构图；**不搬原画** |
| **M09 迦拿的婚礼** | 长桌宴会的构图、密集人群、银器与水果 | 原画的宗教叙事、圣像与建筑；**只借构图与人群，不借内容** |

**交互参考**：`https://tympanus.net/Tutorials/RelightingImages/` —— 鼠标化作冷白手术无影灯实时照亮画面（Codrops 深度重打光）。

## 10.2 构图骨架

```
┌──────────────────────────────────────────────────────┐
│  ┌────────────────────────────┬──────────────────┐  │
│  │ 手术台 + 半透明玻璃机器人     │ VR 宴会席（右）    │  │
│  │ 医生与学者围观               │ 古典男女戴 VR      │  │
│  │ 夹起发光模块与 Credits 连线   │ 头顶 OOC 气泡      │  │
│  └────────────────────────────┴──────────────────┘  │
│  ┌──────────────────────┬──────────────────────┐    │
│  │ 拆解 01 Lovable       │ 拆解 02 Emochi        │    │
│  │ 6 步漏斗 + 左右对照    │ 左漏斗代价 + 右实拍图  │    │
│  │ P0/P1 全表            │ P0/P1 全表            │    │
│  └──────────────────────┴──────────────────────┘    │
│            日光暖白向上漫开，进入第 9 屏                │
└──────────────────────────────────────────────────────┘
```

## 10.3 规格

| 项 | 数值 |
|---|---|
| 底色 | 深棕 `#2a1f18`（解剖课暗场的色调） |
| 上半屏 | 左 62% 手术台场景，右 38% VR 宴会席，中间 1px 竖线分隔 |
| 重打光 | 鼠标移动时，一个 480px 径向冷白光斑跟随鼠标，`mix-blend-mode:soft-light`；移动端禁用 |
| 主图尺寸 | 各 620px / 380px 宽，高 52vh |
| 两套拆解 | **版式必须完全一致**（读者要能看出是同一套方法） |
| 漏斗 | 1px 圆圈节点 + 1px 细线，纵向；循环用虚线 |
| 左右对照 | 左"怎么增长和收费"、右"为什么这么定/代价" |
| P0/P1 表 | 四列：优先级 / 优化方案 / 看什么数据验证 / 不能踩的底线；只有横线 |
| 优先级标记 | P0 用酒红填充胶囊，P1 用 1px 描边胶囊 |
| 披露 | **不加**（两屏版式必须一致以便对照） |

## 10.4 提示词｜上半屏（中英文）

**借形说明（左）**：借**伦勃朗《杜普医生的解剖课》（M08）**——围观群像的排布、医生与学者的关系、伦勃朗式明暗。**不借原画的尸体与解剖场面、不复刻原画构图；手术台上换成一具半透明的玻璃 AI 机器人。**

**中文（左：解剖课）：**

> 生成一幅横幅古典油画场景。**构图与人物关系借自伦勃朗《杜普医生的解剖课》，但必须重新绘制，不要复制原画**：画面左侧与中部是一张木制手术台，台上躺着**一具半透明的玻璃外壳 AI 机器人**（能看见内部的线路与发光模块，不是人体，没有血腥）。一位穿深色长袍、戴宽檐帽的**医生**站在台后，正用镊子从机器人胸腔夹起一块**发光的立方体模块**；周围围站五六位**学者**，神情专注，有人前倾，但**没有一个人在笑**。画面右侧有一束冷白色的**手术无影光**从上方打下，照亮手术台与机器人。背景是深棕到黑的暗场。
>
> **借形不搬画**：只借围观群像的排布与伦勃朗式明暗，不借原画的解剖场面与构图。风格：伦勃朗式明暗对照，深棕暗场，冷白无影灯与暖棕环境光的对比，颜料有厚度。**横幅 16:9。不要任何文字、标签、水印；机器人不要画成恐怖或血腥；手指数量必须正确。**

**English (left: anatomy):**

> A wide classical oil scene. **The composition and figure relationships are borrowed from Rembrandt's Anatomy Lesson of Dr. Tulp, but must be repainted — do not reproduce the original**: left and center, a wooden operating table bearing **a translucent glass-shelled AI robot** (internal wiring and glowing modules visible; not a human body, nothing gory). Behind the table stands a **physician** in a dark robe and wide-brimmed hat, lifting a **glowing cubic module** from the robot's chest with forceps; five or six **scholars** crowd around, intent, some leaning in, **none of them smiling**. From the upper right, a **cold-white surgical spotlight** rakes down, illuminating the table and the robot. Background: deep brown to black shadow.
>
> **Borrow the arrangement, not the painting**: take only the crowd arrangement and the Rembrandt chiaroscuro; do not take the original's dissection scene or composition. Style: Rembrandt-like chiaroscuro, deep brown ground, cold surgical light against warm brown ambience, visible paint thickness. **16:9 landscape. No text, no labels, no watermarks; the robot must not look gory or horrific; correct number of fingers.**

**借形说明（右）**：借**委罗内塞《迦拿的婚礼》（M09）**——长桌宴会的构图、密集的人群、银器与水果。**不借原画的宗教叙事、圣像与建筑；不搬原画。** 笑点：所有人都戴着 VR 头显，身体却保持着宴会的礼仪姿态。

**中文（右：VR 宴会）：**

> 生成一幅横幅古典油画场景。**构图与人群密度借自委罗内塞《迦拿的婚礼》，但必须重新绘制，不要复制原画，也不要出现任何宗教叙事与圣像**：场景是一场**文艺复兴宴会**，一张长桌横向铺开白布，摆满银器与水果，桌边坐着十几位穿古典礼服的男女，姿态保持着宴会的礼仪；但**每个人头上都戴着一副复古风格的黑色 VR 头显**（体积较大、有绑带与镜片外壳），形成荒诞的混搭。有人头顶悬浮着一个**极简的白色对话气泡**（气泡内为空白，留出后期加字的区域）。光线是宴会厅的暖黄烛光。
>
> **借形不搬画**：只借长桌宴会的构图与密集人群，不借原画的人物、场景与叙事。风格：古典油画笔触 + 复古科技混搭，暖黄烛光，荒诞但克制——**人物神态必须保持端庄，不笑场**。**横幅 16:9。不要任何文字、气泡内不要文字、水印；手指数量必须正确。**

**English (right: VR banquet):**

> A wide classical oil scene. **The composition and crowd density are borrowed from Veronese's The Wedding at Cana, but must be repainted — do not reproduce the original, and include no religious narrative or sacred figures**: a **Renaissance banquet**, a long table spread with white cloth, laden with silverware and fruit, a dozen men and women in period dress seated along it in proper banquet etiquette — but **each wears a retro-styled black VR headset** (bulky, with straps and lens housing), an absurd mashup. Above one figure floats a **minimal white speech bubble** (empty inside, leaving room for later typesetting). Lighting: warm candlelight of a banquet hall.
>
> **Borrow the composition, not the painting**: take only the long-table banquet layout and the dense crowd; do not take the original's figures, scene or narrative. Style: classical oil brushwork colliding with retro-tech, warm candlelight, absurd yet restrained — **the figures must keep their composure, no laughing**. **16:9 landscape. No text, leave the speech bubble empty, no watermarks; correct number of fingers.**

## 10.5 验收

- [ ] 两个拆解版式**完全一致**
- [ ] 漏斗是 1px 圆圈节点 + 1px 细线，循环用虚线
- [ ] P0 胶囊填充酒红，P1 胶囊 1px 描边
- [ ] OOC 气泡内容为 `((OOC: 不要替我说话))`
- [ ] 鼠标重打光生效，但移动端自动禁用
- [ ] 日光暖白向上漫开的转场进入第 9 屏
- [ ] 这一屏**不加**折叠

---

# 第 11 部分｜第 9 屏：联系（P9）

## 11.1 参考

| 编号 | 提取 | 不要 |
|---|---|---|
| R16 暖白留白 | 暖白大面积留白、标题居中、人物压画面底部、整体安静 | 博物馆页的标题与导航（这张不是画室） |
| R17 信封 | 深酒红丝绒质感、三角封盖、火漆蜡印、毛边棉纸内卡 | 婚礼请柬的文字、人名、RSVP |
| **M10 地理学家** | 窗前侧身、沉思的学者、晨光与窗的关系 | 原画的地图、圆规与地球仪、原画的构图；**不搬原画** |

## 11.2 规格

| 项 | 数值 |
|---|---|
| 底色 | 暖白 `#f0ece1`（**全站唯一允许浅底的文字页**） |
| 留白 | **≥ 55%**，文字只占左 6 列，信封占右 5 列，中间 1 列留空 |
| 人物 | 站在窗前，压画面底部，高约 54vh |
| 窗纱 | 5.3s 微动 |
| 邮箱 | `1504932532@qq.com`，Inter 500 / 30px，可点击复制 |
| 信封交互 | 悬停火漆微亮上抬 4px；点击三角封盖 `rotateX(160deg)` 掀开抽出毛边邀请卡，显出邮箱 |
| 复制反馈 | `aria-live="polite"`，提示"已复制" |
| 页脚 | `© 2026 胡颀睿（Reed）` 13px，透明度 .5 |
| 禁止 | 社交图标、二维码、简历下载按钮、返回顶部按钮 |

## 11.3 提示词（中英文）

**借形说明**：借**维米尔《地理学家》（M10）**——窗前侧身、沉思的学者、晨光与窗的关系。**不借原画的地图、圆规、地球仪与构图；不搬原画。** 这一屏是全站唯一"不搞笑"的屏：诙谐感在这里收起来，只留一个安静的收尾。

**中文：**

> 生成一幅横幅古典油画场景。**主体形象借自维米尔《地理学家》，但必须重新绘制，不要复制原画**：一位面带淡淡微笑的创作者，站在一间**清晨阳光斜照的复古画室**里，靠近一扇大窗。他一只手扶着窗框，侧身看向窗外，神情松弛。室内有实木画桌、一只插满洗净油画笔的笔筒、半杯手冲咖啡、摊开的手账本与一小束干花。窗外是过曝的明亮白光，窗纱被风轻轻吹起。画面右侧与上方有**大面积暖白留白**（墙面几乎空白，只有极淡的墙面肌理与光影）。
>
> **借形不搬画**：只借窗前侧身与沉思的神态，不借原画的地图、圆规与地球仪，不复刻原画构图。风格：维米尔式古典油画，清晨侧光，暖白为主调，安静克制，颜料有厚度，皮肤不要塑料感，**画桌上的物件必须有接触阴影**。**横幅 16:9。不要任何文字、标签、水印；留白区域必须足够大；手指数量必须正确。**

**English:**

> A wide classical oil scene. **The figure is borrowed in likeness from Vermeer's The Geographer, but must be repainted — do not reproduce the original**: a softly smiling creator standing in a **vintage studio washed by low morning sun**, near a large window. One hand rests on the window frame, body turned in profile toward the view outside, posture relaxed. Interior: a solid wood drafting table, a jar of cleaned oil brushes, a half-finished pour-over coffee, an open journal, a small bundle of dried flowers. Outside the window: blown-out bright white light; the gauze curtain lifts slightly in a draught. The right side and upper area of the frame hold **large expanses of warm off-white emptiness** (wall almost blank, only the faintest texture and light falloff).
>
> **Borrow the figure, not the painting**: take only the window-side profile and the contemplative air; do not take the original's map, dividers or globe, and do not reproduce its composition. Style: Vermeer-like classical oil painting, low morning side light, warm-white dominant, quiet and restrained, visible paint thickness, no plastic-looking skin; **objects on the table must have contact shadows**. **16:9 landscape. No text, no labels, no watermarks; keep the negative space genuinely large; correct number of fingers.**

**信封道具（单独生成）：**

> 中文：生成一只**深酒红色丝绒信封**的特写，欧式三角封盖，封口处有一枚**暖金色浮雕火漆蜡印**，蜡印上是一个字母 R 的浮雕。信封边缘露出**毛边厚棉纸**的内卡一角。背景是极浅的暖白。俯视 45 度。**正方形 1:1。不要文字、不要人名、不要请柬内容。**
>
> English: A close-up of a **deep wine-red velvet envelope**, European triangular flap, sealed with a **warm-gold embossed wax seal** bearing a raised letter R. A corner of **deckle-edged heavy cotton paper** shows at the edge. Background: very pale warm white. 45-degree overhead angle. **1:1 square. No text, no names, no invitation content.**

## 11.4 验收

- [ ] 留白 ≥ 55%
- [ ] 只有邮箱一个入口，没有社交图标/二维码/简历按钮
- [ ] 信封点击能掀开封盖抽出卡片
- [ ] 邮箱点击能复制，有 `aria-live` 反馈
- [ ] 窗纱 5.3s 微动
- [ ] 这是全站唯一浅底文字页

---

# 第 12 部分｜P10 全站串联与 P11 总验收

## 12.1 P10：串联

| 项 | 要求 |
|---|---|
| 导航 | 左侧罗马数字 I–IX，距左 14px，随明暗自适应颜色，当前项前加 2px 竖线 |
| 转场 | 只用三种：覆盖（3→4、6→7）、推走（4→5、7→8）、底色渐变（2→3、8→9） |
| 滚动 | 全站 `ScrollTrigger scrub:1`，无 `scrub:true` |
| 锚点 | 点目录平滑滚到对应屏 |
| 性能 | 首屏 60fps；长图用 `loading="lazy"`；`content-visibility:auto` 用于屏幕外区块 |
| 移动端 | ≤900px 时三层布局变单列；重打光禁用；气泡直径缩到 60% |
| 无障碍 | 所有交互元素可 Tab；`prefers-reduced-motion` 全部降级；图片有 alt |

## 12.2 P11：总验收清单

### A. 参考图使用

- [ ] 17 张构图参考全部**重绘**，没有一张是直接贴的
- [ ] 参考图上的文字、水印、界面元素一个都没搬过来
- [ ] `09_morning_studio` 没有当成"画室"用
- [ ] `09_velvet_envelope` 没有把婚礼请柬的文字搬过来
- [ ] `08_dr_tulp_anatomy` 没有当成"杜普医生的解剖课"用

### A2. 名画借形（本次新增，逐条查）

- [ ] 每一屏主图都能说出**借的是哪幅画的什么形象**（对照 0.6 的分配总表）
- [ ] **没有任何一屏把名画原画当底图、叠原画或做成原画的复制品**
- [ ] 没有借原画的场景、道具、背景、人物数量与宗教/历史叙事
- [ ] 每个借形人物**着装完整**（尤其第 3、6 屏）
- [ ] 每屏现代物件 ≤ 2 件，且**都有接触阴影、不悬空**
- [ ] 借形人物神态端庄，没有表情包式的笑
- [ ] 第 5 屏 CRT 屏幕里只有"两只手"，没有出现人物全身
- [ ] 第 8 屏 VR 宴会里没有圣像与宗教叙事

### A3. 审美（0.7 的十条，逐条查）

- [ ] 每张主图只有一个主光源
- [ ] 第 1 屏门洞是逆光暗部（3.5b），门内比门外暗 2–3 档
- [ ] 第 1 屏标题可读性靠逆光承担，**没有任何 CSS 径向暗斑**在标题背后
- [ ] 湖水/天空没有荧光青蓝，饱和退到背景里
- [ ] 全站画法统一（古典油画笔触 + 现代摄影构图），没有混入水彩/3D/平涂
- [ ] 单张主图主色 ≤ 3 个，没有彩虹色与荧光撞色
- [ ] 皮肤有颜料厚度，没有塑料感与过度磨皮
- [ ] **所有手指数量正确**（这是 AI 图最常崩的地方）
- [ ] 画面里零文字、零伪文字、零水印
- [ ] 古典与现代大约 7:3，现代物件是点缀不是主角

### B. 字体

- [ ] 屏标题是思源黑体 900，不是宋体
- [ ] 导语是黑体，不是宋体
- [ ] 宋体全站出现次数 ≤ 9 处（每屏最多一处金句）
- [ ] 数字是 Inter，`tabular-nums` 生效

### C. 配色

- [ ] 九屏明暗按表交替
- [ ] 文字页底色全部从主图取色，**没有中性米白**（第 9 屏除外）
- [ ] 层级只用 .75 / .50 / .12 三档透明度
- [ ] CSS 里搜不到 `#888` `#999` `#666`

### D. 图形（解决"全是字"）

- [ ] 每屏至少有一个非文字视觉元素（图像/气泡/色块/图表/贴纸）
- [ ] 每个超过 3 行的文字块旁有图标、色块或图像
- [ ] 数据是图形化的（气泡/色块/图表），没有裸数字堆叠
- [ ] 图标全是线性描边，**没有实心块**
- [ ] 图标 CSS 三个尺寸在同一条规则里声明 stroke/fill

### E. 版式

- [ ] 所有纵向间距是 8 的倍数
- [ ] 正文字号 18px / 行高 2.0 / 栏宽 680px
- [ ] 两个拆解版式完全一致
- [ ] 案例 B 四张卡的折叠入口在同一基线
- [ ] 第 9 屏留白 ≥ 55%

### F. 动效

- [ ] 全站只有一条缓动曲线
- [ ] 首屏 perspective 2200px，相机推进 1100px
- [ ] 前景层用 `scale(.6)` 补偿
- [ ] 圆章 24s 公转零重叠
- [ ] `prefers-reduced-motion` 全部降级

### G. 披露

- [ ] 核心数字、可到岗、意向方向、邮箱第一眼可见
- [ ] 收起态显示条目计数
- [ ] 最多两层嵌套
- [ ] 禁用 JS 后仍可展开

### H. 导航与转场

- [ ] 罗马数字距左 14px，不压内容
- [ ] 转场只有三种语法
- [ ] 无横向滚动条

### I. 内容

- [ ] 文案、数字、表格、链接与定稿 01–07 一字不差
- [ ] 9 篇代表作的阅读数与链接正确
- [ ] 所有外链可点

### J. 技术

- [ ] 控制台零报错
- [ ] 1440×900 / 1920×1080 / 390×844 三种视口都检查过
- [ ] 首屏 60fps

---

# 附录 A｜参数速查

| 项 | 值 |
|---|---|
| 页面宽 | 1280px，边距 42px |
| 纵向基线 | 8px |
| 段间留白 | 96 / 144 / 192px |
| 正文 | 18px / 2.0 / 680px |
| 引文 | 24px 宋体 / 1.7 / 480px |
| 屏标题 | 48px 黑体 900 / 1.15 |
| 首屏大标题 | 96px 黑体 900 / 1.0 |
| 核心数字 | 56px 或 72px Inter 600 |
| 字阶 | 13/16/18/22/24/30/48/56/72 |
| 缓动 | `cubic-bezier(.73,.24,.68,.82)` |
| perspective | 2200px |
| 相机推进 | 1100px |
| 罗马数字左边距 | 14px |
| 气泡直径 | 340/290/250/210 |
| 色块卡 | 284px 等宽，最小高 300px |
| 卡片（案例） | 760px 宽，内边距 56px |
| 贴纸 | 92–150px，rotate ±6~8deg |
| 圆章轨道 | 78vw × 30vh，24s |
| 中央章 | 210px |

# 附录 B｜九屏提示词索引

| 屏 | 生成什么 | 借形名画 | 关键约束 |
|---|---|---|---|
| 1 | 门与山景观 | — | 16:9；门洞留白给标题；前景虚化白花；不要任何文字 |
| 1 | 门洞三位借形人物 | M02 / M06 / M05 | 16:9；**不进门洞中心天空区**；每人 1–2 件现代物件 |
| 1 | 6 枚圆章头像 | M05/M04/M03/M07/M11/M08 | 1:1，各自单独输出，圆形裁切后头顶留 8% |
| 2 | 抱银鼠女子暗调肖像 | M03 | 3:4；近黑背景；龟裂纹理；**不要把原画当底图** |
| 3 | 维纳斯白板会议室 | M05（主）+ M06（学者） | 16:9；**明亮暖紫红，严禁暗绿地牢**；着装完整 |
| 4 | 珍珠少女戴耳机 | M04 | 1:1；耳机架在头巾外；不要泡泡糖 |
| 5 | 键盘少女 + CRT | M03（主）+ M01（屏幕内） | 16:9；CRT 偏左、键盘前景横线；屏幕只显示两只手 |
| 6 | 举臂领队 + 痛包人群 | M07（主）+ M06（人群） | 16:9；痛包/手机/票根/虚线路径四件套；着装完整 |
| 7 | 牧羊女 + 玻璃盆栽 | M11 | 16:9；鼠尾草绿；两只手从画外伸入；不借牧羊杖 |
| 8 | 解剖课 + 玻璃机器人 | M08 | 16:9；冷白手术灯；不要血腥 |
| 8 | VR 宴会 | M09 | 16:9；气泡留空；**不要宗教叙事与圣像** |
| 9 | 画室 + 创作者 | M10 | 16:9；大面积暖白留白 |
| 9 | 丝绒信封 | — | 1:1；深酒红 + 火漆 R；不要文字 |

# 附录 C｜旧文档关系

| 文档 | 状态 |
|---|---|
| 本文（V7） | **唯一执行文件** |
| `Reed作品集_参考图册_V7` | 配套图册，一起发 |
| `Reed作品集_文字页重设计预览_V6` | 文字页可运行样板，可参考 |
| V6 方案文档 | 文字页规格来源，本文已并入 |
| V5 披露系统 | 已并入第 2.8 节 |
| V4 合并定稿 | 已并入本文，不再单独使用 |
| V3 / V2 / 原 brief | **作废** |

# 附录 D｜24 张参考图总表（含链接与用途）

> 图册里每张都有图可看；这张表是文字版索引，便于逐条核对。
> 「用于」列指向本方案的具体屏；「提取」是唯一要学的东西。

| 编号 | 图名 | 用于 | 提取什么 | 不要什么 | 来源 |
|---|---|---|---|---|---|
| R01 | 门与山 | 第 1 屏 | 蓝天、雪山、左右石柱、门洞留白、前景虚化白花 | THE GATE OF HEAVEN 巨字、PARENTAL ADVISORY、细线框、圆形辅助线 | Pinterest 收藏 |
| R02 | 门内拱廊 | 第 1 屏第二段 | 拱廊纵深节奏、古典与现代混搭 | 画面文字与 UI | 早期定调图 |
| R03 | Aeterna 网页 | 第 1 屏 | 大字压在满版图像上的关系 | 导航栏、按钮、文案 | 早期定调图 |
| R04 | 旋转圆章 | 第 2 屏核心 | 暗调名画铺底 + 6 枚发光徽章 + 椭圆轨道 + 中央放大暖金光环 | Figma 编号 18、右侧面板 | [pin.it/2EBCEXbuG](https://pin.it/2EBCEXbuG) ／ [108.supply/motion/liquid-cycle](https://108.supply/motion/liquid-cycle) |
| R05 | 龟裂纹理 | 第 2、5 屏 | 油画龟裂肌理、极简竖线小标 | JAN VAN EYCK 巨字 | 早期定调图 |
| R06 | 维纳斯白板 | 第 3 屏主图 | 明亮暖紫红墙面会议室、站白板前画曲线、长桌围坐、桌面四件物 | 画面文字标注；**严禁画成暗绿地牢** | 早期定调图 |
| R07 | 古典人物+现代物件 | 第 4 屏 | 古典人物戴现代耳机同框不违和、侧逆光、深色背景 | 粉色泡泡糖、手串、画面文字 | 早期定调图 |
| R08 | 键盘与桌面 | 第 5 屏 | 人物偏右、CRT 偏左、键盘前景横线、桌面物件排布 | 画面文字 | 早期定调图 |
| R09 | CRT 显示器 | 第 5 屏道具 | 米白复古 CRT、屏幕内容混搭、桌面光影 | 屏幕里的 Working! 字样 | 早期定调图 |
| R10 | 大字穿插 | 第 5 屏标题 | 巨字与画面元素互相穿插遮挡 | 画面文字内容 | 早期定调图 |
| R11 | 鼠尾草绿 | 第 7 屏配色 | 鼠尾草绿与浅暖灰的低对比、大面积留白 | 界面元素与文字 | 早期定调图 |
| R12 | 手与穿插字 | 第 7 屏 | 手从画外伸入的拼贴手法 | SELF DOUBT IS SO OUT 红字 | 早期定调图 |
| R13 | 左右分栏海报 | 第 2/4/8 屏版式 | 左侧暗部放字、右侧人物、竖排信息 | **这不是《杜普医生的解剖课》**，是《抱银鼠的女子》展览海报 | 早期定调图 |
| R14 | 宴会戴 VR | 第 8 屏右半 | 古典人物戴 VR 的荒诞混搭、宴会密集感 | 画面文字 | 早期定调图 |
| R15 | 悬浮气泡 | 第 8 屏 | 气泡悬浮在人物上方的手法 | I love you 气泡、mehmetgeren.design 水印 | 早期定调图 |
| R16 | 暖白留白 | 第 9 屏版式 + 全站氛围 | 暖白大面积留白、标题居中、人物压底、古典×现代的结合、暖冷配比 | **这不是"晨光画室"**，是维也纳艺术史博物馆展览页 | 早期定调图 |
| R17 | 信封 | 第 9 屏道具 | 深酒红丝绒、三角封盖、火漆蜡印、毛边棉纸 | **这是完整婚礼请柬**，不要搬 Madeline & Ian 与 RSVP | Pinterest 收藏 |
| R18 | Creative Intelligence 2026 | 第 3 屏数据 + 全站文字页 | 圆形数据气泡（圆大小=数值、圆内图标+名称+数字）、每章换底色、胶囊标签、满版图压大标题、竖排圆点导航 | 它的具体数据与品牌名、英文排版比例 | [原图](https://i.pinimg.com/originals/a6/cf/73/a6cf73b11c2a98d101ff5c39506280e7.jpg) |
| R19 | Selfhood 趋势报告 | 第 3 屏案例卡片 | 米白卡片浮在满版照片上、顶部三段彩色标签页、实物贴纸压边 | 英文文案与 emoji | [原图](https://i.pinimg.com/originals/04/c4/18/04c418bd0f76659f23c8539d11a2e747.jpg) |
| R20 | The Price of an Ideal | 全站标题 | 顶部小字标签导航、巨字与图像互相穿插 | 它的装饰衬线（本站不用） | [原图](https://i.pinimg.com/originals/20/a1/74/20a17490cdb7c34cccf6c0a6a29a4587.png) |
| R21 | Wix 实验页 | 第 8 屏容器 | 画框作为内容容器、细线框、红色点缀 | 品牌名与界面元素 | [原图](https://i.pinimg.com/originals/81/3a/69/813a6909e3428f511db09766c771d28e.jpg) |
| R22 | EPOCH. | 全站参考 | 手写体与无衬线混排、暗场展厅、单一红色强调 | 英文标题与导航 | [原图](https://i.pinimg.com/originals/0c/15/dc/0c15dc879f97184a2b7263fe8494fa3c.png) |
| R23 | Contra Labs 长页 | 全站节奏 | 竖长页的段落节奏、图文交替、整页色彩推移 | 具体文案 | [原图](https://i.pinimg.com/originals/d0/1b/4d/d01b4d97b47ecd316e5f96401be528e3.webp) |

**已删除 R24**：原 R24「文艺复兴网页趋势」经逐像素比对，与 R16 是同一张图（维也纳艺术史博物馆 Bruegel 展页「Once in a Lifetime」的两次截图，只是压缩与裁切略有差异）。参考图册已收为 R01–R23 共 23 张，全站氛围与「古典×现代」的对照统一指向 R16。

**R02–R17 的来源说明**：这 16 张是早期从设计平台存下的定调图，原始页面已无法追溯。**不要凭空编造来源链接。** 它们的作用只有一个：告诉你这一屏的画面该长什么样。如实测站点才是可引用的数据来源，见附录 E。

# 附录 E｜实测站点（这些数值可追溯）

> 以下站点的 CSS 我逐条抓取解析过，页面上标注「实测」的数值来自这里。可以放心引用。

| 站点 | 抓到的文件 | 关键实测值 | 用在哪 |
|---|---|---|---|
| **Instrument** | `instrument.com/_nuxt/entry.ac4de09a.css` | `--baseline:8`（8px 纵向基线）、`--side-spacing:42px`、`--grid-16-gap:16px`、`--header-height:60px`、`--border-radius:24px`、`--easing:cubic-bezier(.73,.24,.68,.82)`、三档透明度 `.75/.5/.12`、完整字阶 token | 网格、缓动、透明度层级 |
| **GOV.UK Design System** | `govuk-frontend@5.7.1/dist/govuk/govuk-frontend.min.css` | `.govuk-table__cell{padding:10px 20px 10px 0;border-bottom:1px solid #b1b4b6;vertical-align:top}`、`.govuk-table__cell--numeric{font-variant-numeric:tabular-nums}` + 右对齐、`border-collapse:collapse` | 全站表格规范 |
| **Rijksmuseum** | `rijksmuseum.nl/statics/generated/rijksmuseum-app.css` | 全站只用 `RijksText` 一套字族、流体字号 `calc(1rem + .125*((100vw - 20rem)/10))`、配色 `#c2ccce`/`#40474f`/`#cc4c28`/`#202327` | 字族克制原则 |
| **Stripe Press** | `stripepress.com/_next/static/immutable/chunks/*.css` | `Ivar Headline`(serif) + `Suisse`(sans) + `Suisse Mono` 三套分工、巨字 `clamp(64px,12vw,137.5px)`、行高 145%/150% | 三套字体分工（本站已改为中文字体） |
| **Vercel**（pricing FAQ） | `vercel.com/.../20ba9fmap6e0r.css` | `interpolate-size:allow-keywords`、`::details-content{transition:height .25s ... , content-visibility .25s ... allow-discrete}`、`[open]::details-content{height:auto}`、`:has(.question:focus-visible){box-shadow:focus-ring}` | 披露组件（第 2.8 节） |
| **W3C WAI-ARIA APG** | `/WAI/ARIA/apg/patterns/accordion/` | `aria-expanded` / `aria-controls` / `role=region`、Enter/Space 展开、焦点管理 | 披露无障碍 |
| **MDN** | `/en-US/docs/Web/CSS/interpolate-size` | `interpolate-size: allow-keywords` 的浏览器支持与行为 | 披露动画 |
| **Codrops** | `tympanus.net/Tutorials/RelightingImages/` | 鼠标驱动的图像重打光（径向光斑跟随光标） | 第 8 屏交互 |

# 附录 F｜全部交付文件清单

| 文件 | 类型 | 作用 | 发不发 Gemini |
|---|---|---|---|
| `Reed作品集_Gemini引导词_V7_2026-12-04.md` | 引导词 | **第一份发**：交代规则与开工方式 | **最先发** |
| `Reed作品集_总方案_V7_2026-12-04.md` | 主文档 | 执行计划 + 全局系统 + 9 屏规格 + 中英文提示词 + 验收 | **发** |
| `Reed作品集_参考图册_V7_2026-12-04.html` | 图册 | 24 张构图参考 + 11 幅名画原作（已内嵌），每张标注提取/不要/来源 | **发** |
| `Reed作品集_文字页重设计预览_V6_2026-12-04.html` | 可运行样板 | 文字页的实测样板，Gemini 可对照 | 可选 |
| `Reed作品集_前三屏版式预览_V4_2026-12-04.html` | 可运行样板 | 前三屏版式骨架，已被 V6/V7 部分取代 | 不发 |
| `portfolio_copy_v22_final.md` | 文案定稿 | 01–07 全部文字、数字、表格、链接 | **发** |
| `reed_portfolio_refs/motion_videos/*.mp4` | 视频 | 11 段动效参考 | 按需发 |
| V6 / V5 / V4 / V3 / V2 方案 | 旧文档 | 已被 V7 合并，见附录 C | 不发 |

# 附录 G｜名画原作清单（M01–M11）

> 图册 C 区里每幅都有图可看；这张表是文字版索引。
> **这些原作只用来"认人"：让 Gemini 知道借的是谁。绝不许把原作当底图或直接贴。**

| 编号 | 名画 | 画家 / 年代 | 借什么 | 不借什么 | 用在 | 原作 |
|---|---|---|---|---|---|---|
| M01 | 《创造亚当》 | 米开朗基罗 / 1512 | 两只即将相触的手、指尖的间隙 | 整幅壁画、人物全身、宗教叙事 | 第 5 屏 CRT 屏幕内容 | [维基条目](https://en.wikipedia.org/wiki/The_Creation_of_Adam) |
| M02 | 《蒙娜丽莎》 | 达·芬奇 / 1503 | 四分之三侧身、交叠的双手、含蓄微笑 | 风景背景、椅子、构图 | 第 1 屏门洞人物 | [维基条目](https://en.wikipedia.org/wiki/Mona_Lisa) |
| M03 | 《抱银鼠的女子》 | 达·芬奇 / 1490 | 侧身回望、怀里的白貂、丝绒长袍、伦勃朗式明暗 | 原画背景与构图 | 第 2 屏底图、第 5 屏主图 | [维基条目](https://en.wikipedia.org/wiki/Lady_with_an_Ermine) |
| M04 | 《戴珍珠耳环的少女》 | 维米尔 / 1665 | 蓝黄头巾、珍珠耳环、回眸 | 原画深色背景、构图 | 第 4 屏 | [维基条目](https://en.wikipedia.org/wiki/Girl_with_a_Pearl_Earring) |
| M05 | 《维纳斯的诞生》 | 波提切利 / 1485 | 站姿、金棕色长发、赤足、承托关系 | 海面、贝壳、风神；**原画有裸露** | 第 3 屏、第 1 屏门洞人物 | [维基条目](https://en.wikipedia.org/wiki/The_Birth_of_Venus_(Botticelli)) |
| M06 | 《雅典学院》 | 拉斐尔 / 1511 | 学者群像、卷发青年、披风与长袍 | 建筑大厅、人物数量 | 第 1 屏门洞人物、第 3 屏学者、第 6 屏人群 | [维基条目](https://en.wikipedia.org/wiki/The_School_of_Athens) |
| M07 | 《自由引导人民》 | 德拉克洛瓦 / 1830 | 举臂前行的领队姿态、身后跟随的群像 | 旗帜、战场、人物数量；**原画有裸露** | 第 6 屏主图 | [维基条目](https://en.wikipedia.org/wiki/Liberty_Leading_the_People) |
| M08 | 《杜普医生的解剖课》 | 伦勃朗 / 1632 | 围观群像、医生与学者的关系、伦勃朗光 | 尸体与解剖场面、人物数量与构图 | 第 8 屏左 | [维基条目](https://en.wikipedia.org/wiki/The_Anatomy_Lesson_of_Dr._Nicolaes_Tulp) |
| M09 | 《迦拿的婚礼》 | 委罗内塞 / 1563 | 长桌宴会构图、密集人群、银器与水果 | 宗教叙事、圣像、建筑 | 第 8 屏右 | [维基条目](https://en.wikipedia.org/wiki/The_Wedding_at_Cana_(Veronese)) |
| M10 | 《地理学家》 | 维米尔 / 1669 | 窗前侧身、沉思的学者、晨光与窗 | 地图、圆规、地球仪、构图 | 第 9 屏 | [维基条目](https://en.wikipedia.org/wiki/The_Geographer) |
| M11 | 《牧羊女》 | 布格罗 / 1889 | 赤足、亚麻长裙与围裙、极其平静的脸、柔和漫射光 | 牧羊杖、野外背景、站立姿态 | 第 7 屏 | [维基条目](https://en.wikipedia.org/wiki/The_Shepherdess) |

**关于这些原作的来源**：M01、M03、M09、M10、M11 五幅的图取自维基共享资源（公有领域），M02、M04、M05、M06、M07、M08 六幅是项目里早已存好的本地文件。全部 11 幅都已内嵌进图册，单文件可直接发送。
