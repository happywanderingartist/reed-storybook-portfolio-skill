# Reed 作品集 · 渐进式披露系统（V5 补充包）

> **这份是 V4 的补充，不是替代。** V4 管字（字体/字阶/栏宽）、管版（九屏版式/组件/转场）；这份管**信息什么时候露出来**。
> 发给 Gemini 时和 V4 一起发。冲突时以本文件为准（它管的是 V4 没写的那一层）。
>
> 目标：第一眼不拥挤，细节不丢。做法是把长正文收进三层披露结构里，每一层都有确定的触发方式、动效参数和验收标准。
> 所有标「实测」的数值来自 2026-12-04 对真实站点生产代码的抓取；标「规定」的是本方案的设计决定。

---

# 第 0 部分｜先立规矩：什么能藏，什么不能藏

这一节比后面所有技术参数都重要。渐进式披露做错的最常见方式，是把读者做判断前必须看到的东西藏起来。那不叫节省文字量，那叫隐瞒。

## 0.1 绝对不能藏（第一眼必须在）

| 内容 | 为什么不能藏 |
|---|---|
| 四个核心数字 `100.9 万 / 约 50/71 家 / 111,394 / 26,001` | 招聘方扫一眼只看这四个数。藏起来等于没有 |
| 「可立即全职到岗」 | 这是决策前提。藏起来会被误读成还在校 |
| 意向方向四个（AI 内容策略 / AI 产品运营 / 品牌公关 / 应用层 AI 产品） | 决定对方要不要继续看 |
| 邮箱 `1504932532@qq.com` | 唯一联系入口，必须全程可见（顶部导航常驻） |
| 每个案例的一句话结果 | 「100.9 万曝光」「71 家书店联动」这类结论句，是这一屏存在的理由 |
| 原链是否存在 | 收起状态下也要露出「有原链」这个事实，否则读者不知道有据可查 |

## 0.2 可以藏（收进披露结构）

| 内容 | 收到哪一层 |
|---|---|
| 案例 A「具体做法」的三条要点 | L1 行内展开 |
| 案例 A「结果与改进」的三条复盘 | L1 行内展开 |
| 案例 B 四栏的「真实卡点 / 具体解法」 | L1 行内展开 |
| 案例 A 的完整时间线与原链 | L3 侧边抽屉 |
| 第 5 屏 9 篇代表作的单篇详情 | L3 侧边抽屉 |
| 第 6/7 屏功能卡的「怎么用 / 解决什么」 | L2 卡片延伸 |
| 第 4 屏播客三段试听的时间码与摘要 | L1 行内展开 |

## 0.3 摘要必须自证

**收起状态下，读者要能看出里面有多少东西。** 否则会出现「标签没说明内部内容，读者被迫把所有区块全展开——比直接显示更慢」。

三条硬规定：

1. **收起时显示条目计数**：`具体做法 · 3 项`、`复盘 · 3 条`。数字用 13px Inter，`.50` 透明。
2. **收起时保留一句结论**：不是留空白，是留最关键的那一句。案例 B 每栏收起时留「结果」那一行。
3. **展开入口的字面必须说明内容**：`展开 3 项做法` 优于 `更多`；`查看完整时间线` 优于 `详情`。

> 依据：渐进式披露的常见失败模式是「标签没有说明内部内容的区块，会迫使人们把所有区块都展开，这比直接显示更慢」；以及「把人们在决策前真正需要的信息隐藏起来，这不是渐进式披露，而是隐瞒」。来源：[Progressive Disclosure 词条](https://www.switas.com/zh-CN/glossary/progressive-disclosure)

## 0.4 禁止的嵌套深度

**最多两层。** 第一层是屏内区块（L1/L2），第二层是抽屉（L3）。抽屉里不再有折叠。

超过两层会把「读一份作品集」变成「探索一个文件系统」。

## 0.5 SEO 与可访问性底线

**被收起的文字必须存在于 DOM 里，不能靠点击时才加载。** `<details>` 天然满足这一点——内容在文档中，只是默认不渲染。抽屉内容同样要预渲染在 DOM 里，不能 `fetch` 后再插入。

理由：藏在交互之后的内容更难被搜索引擎找到；实现不当也会让辅助技术读不到。

---

# 第 1 部分｜三层披露结构

## 1.1 总表

| 层 | 名称 | 用什么实现 | 用在哪 | 动效 |
|---|---|---|---|---|
| **L1** | 行内展开 | 原生 `<details>` / `<summary>` | 案例内的要点列表、四栏的卡点与解法 | 高度过渡 + `content-visibility` 离散过渡 |
| **L2** | 卡片延伸 | `<details>` + 网格内原地延伸 | 第 6/7 屏功能卡 | 同 L1，但卡片宽度不变、只向下长 |
| **L3** | 侧边抽屉 | `<dialog>` + `showModal()` + GSAP Flip | 案例完整细节、单篇代表作 | 共享元素飞行 + 内容 stagger 淡入 |

**为什么 L1/L2 用原生 `<details>` 而不是自己写 JS**：

- 键盘（Enter / Space）免费
- 屏幕阅读器自动播报展开/收起状态
- 焦点默认落在 `summary` 上
- 内容留在 DOM 里，SEO 友好
- 零 JS，零报错面

> 依据：[Disclosure affordances: pattern reference](https://github.com/Deibler/universal-design-principles/blob/main/plugins/cognition-and-learnability-principles/skills/progressive-disclosure-disclosure-affordances/references/affordance-patterns.md) —— 「Native primitives come with accessibility for free. Custom implementations frequently get focus management, ARIA, and keyboard handling wrong. Reach for native first.」

## 1.2 L1｜行内展开

### 标记结构

```html
<details class="reveal">
  <summary class="reveal-head">
    <span class="reveal-tag">具体做法</span>
    <span class="reveal-count">3 项</span>
    <span class="reveal-cue" aria-hidden="true"></span>
  </summary>
  <div class="reveal-body">
    <ul class="pts">…</ul>
  </div>
</details>
```

`summary` 里放三样：结构标签（13px Inter）、条目计数（13px Inter `.50`）、一个 1px 线性图标。

### 样式（实测参数来自 Vercel 生产代码）

```css
/* Vercel pricing FAQ 实测，2026-12-04 抓取
   vercel.com/vc-ap-vercel-marketing/_next/static/immutable/chunks/20ba9fmap6e0r.css */
.reveal {
  interpolate-size: allow-keywords;     /* 允许 height 在 0 与 auto 之间插值 */
}
.reveal-head {
  list-style: none;                     /* 去掉默认三角 */
  cursor: pointer;
}
.reveal-head::-webkit-details-marker { display: none; }

.reveal::details-content {
  height: 0;
  overflow: clip;
  transition:
    height .25s cubic-bezier(.645, .045, .355, 1),
    content-visibility .25s cubic-bezier(.645, .045, .355, 1) allow-discrete;
}
.reveal[open]::details-content { height: auto; }
```

**三个要点**：

- `interpolate-size: allow-keywords` 是让 `height` 能在 `0` 和 `auto` 之间过渡的关键。不加这一条，`height: auto` 无法插值，展开就是瞬间跳变。
- `content-visibility` 必须一起过渡，并且加 `allow-discrete`。否则收起时内容会在高度归零前就被卸载，出现闪烁。
- `overflow: clip` 而不是 `hidden`——和 V4 §1.5 的防溢出纪律一致，`clip` 不创建滚动容器。

> Vercel 的完整生产规则（实测原文）：
> ```css
> .f5VlMG_item{interpolate-size:allow-keywords}
> .f5VlMG_item::details-content{transition:height .25s cubic-bezier(.645,.045,.355,1),content-visibility .25s cubic-bezier(.645,.045,.355,1) allow-discrete;height:0;overflow:clip}
> .f5VlMG_item[open]::details-content{height:auto}
> .f5VlMG_question{list-style:none}
> .f5VlMG_question::-webkit-details-marker{display:none}
> .f5VlMG_item:has(.f5VlMG_question:focus-visible){box-shadow:var(--ds-focus-ring);z-index:1}
> ```
> 注意最后一条：Vercel 用 `:has()` 把焦点环加在**整个 details 上**而不是 summary 上，这样焦点环包住整行。值得照做。
> 另外 Vercel 用 `@supports (interpolate-size:allow-keywords)` 和 `motion-safe:` 前缀做渐进增强——不支持的浏览器直接瞬间展开，功能不受影响。

### 缓动曲线的处理

Vercel 用的 `cubic-bezier(.645, .045, .355, 1)` 和 V4 §1.6 规定的全站唯一缓动 `cubic-bezier(.73,.24,.68,.82)` 不是同一条。

**规定：L1/L2 用 V4 的全站缓动**，保持一致。Vercel 的数值作为「这条曲线在这个场景下的实测参照」保留，不直接采用。

```css
.reveal::details-content {
  transition:
    height .25s var(--ease),
    content-visibility .25s var(--ease) allow-discrete;
}
```

时长 `.25s` 采用 Vercel 实测值——展开动作要快，慢了会拖慢阅读节奏。

### 图标

1px 线性，16px，跟随文字颜色（V4 §1.5 图标规范）。**闭合时向下，展开时向上**，用 `rotate(180deg)` 实现，不用两个图标切换。

```css
.reveal-cue{
  width:16px;height:16px;
  background:
    linear-gradient(currentColor,currentColor) 50% 50%/1px 10px no-repeat,
    linear-gradient(currentColor,currentColor) 50% 50%/10px 1px no-repeat;
  /* 一条竖线 + 一条横线 = 加号 */
}
.reveal[open] .reveal-cue{
  background:
    linear-gradient(currentColor,currentColor) 50% 50%/10px 1px no-repeat;
  /* 只剩横线 = 减号 */
}
```

**用加号/减号而不是箭头**，理由：加号横竖两笔，旋转 45° 会变成 ×，容易和「关闭」混淆；箭头在展开时旋转 180° 指向下方，读者会误以为还能继续往下。BBC GEL 的规范是箭头（闭合向下、展开向上），本方案改用加减号，因为本站的展开是「原地延伸」而非「向下翻页」。

### 焦点可见

```css
.reveal:has(.reveal-head:focus-visible){
  box-shadow:0 0 0 1px var(--l-ink);
}
```

键盘用户必须能看见焦点在哪。Vercel 的做法（实测）。

### 收起态的视觉

```
具体做法 · 3 项                                ＋
────────────────────────────────────────────────── 1px，.12 透明
```

- 标签 13px Inter，+0.1em 字距，`.50` 透明
- 计数紧跟标签，间隔 8px
- 图标贴右边缘
- 整行可点，hover 时标签升到 `.75`，下划线从 `.12` 升到 `.50`
- 上下各 24px 留白（8px 基线的 3 倍）

### 展开态

```
具体做法 · 3 项                                －
──────────────────────────────────────────────────
○ 重构切入点：访谈主创后，改用"患癌母亲生命最后 3 年
  留给三个女儿的家庭相册"切入；
○ 互评定标题与克制正文：发前拟 5 版标题请 5 位同事选出
  最体面且想点开的一版（4 人选中最终版）……
○ 评论区互动与视频联动：笔记起量后结合书里细节逐条
  回复评论，同步发 B 站视频。
```

要点列表的规格不变（V4 §3.3）：1px 空心圆 4px、18px 正文、680px 栏宽、行高 2.0。

## 1.3 L2｜卡片延伸

### 与 L1 的区别

L2 同样是 `<details>`，但**卡片的宽度固定，只向下长**。展开时同一行的其他卡片不动。

用在第 6 屏（START）和第 7 屏（HUG）的功能卡。

### 规格

| 元素 | 规格 |
|---|---|
| 卡宽 | 380px（V4 §6.4 规定），展开时**不变宽** |
| 顶线 | 1px，`.12` 透明（V4 §1.5 卡片规范：无圆角无阴影无描边） |
| 收起态内容 | 编号 13px Inter + 标题 24px 宋体 600 + 一句话结果 16px `.75` |
| 展开态追加 | 「怎么用」18px 黑体 + 「解决什么」16px `.75` + 原链按钮 |
| 展开高度 | 自适应，**不等高**（V4 §6.4 规定：不要拉伸对齐） |
| 动画 | 同 L1，`height .25s var(--ease)` |
| 视口内可见 | 收起态 3.1 张（V4 规定），展开时当前卡向下长，下方行被推走 |

### 关键决定：展开时其他卡片不动

卡片是横向排列的（V4 §6.4），所以向下延伸只会推走下方的内容，不会挤压左右邻居。这比「卡片飞出去变成弹窗」更适合功能卡——读者可以同时展开多张做对比。

> 单开 vs 多开的选择依据：[Accordion 组件说明](https://shadtionary.com/content/accordion) —— 「Single-expand keeps only one panel open at a time (common for FAQs). Multi-expand allows several panels open together (common for settings or reference material).」功能卡属于参考材料，**允许多开**。

## 1.4 L3｜侧边抽屉

### 用在哪

只有两处：案例 A 的完整时间线与原链、第 5 屏 9 篇代表作的单篇详情。

这两处的共同点是**内容长且不是每篇都需要读**——招聘方可能只细看其中一篇。

### 标记结构

```html
<dialog class="sheet" id="sheet-caseA" aria-labelledby="sheet-caseA-title">
  <header class="sheet-head">
    <h3 id="sheet-caseA-title">《照见》完整时间线</h3>
    <button class="sheet-close" aria-label="关闭">×</button>
  </header>
  <div class="sheet-body">…预渲染的全部内容…</div>
</dialog>
```

**用 `<dialog>` + `showModal()`**，理由：焦点陷阱、Esc 关闭、背景 inert、`::backdrop` 样式，全部原生提供。自己写一遍几乎必然写错。

> 依据：同上 pattern reference —— 「with .showModal() provides focus trap and Esc handling natively. Use it.」

### 几何

```css
.sheet{
  position:fixed; top:0; right:0; bottom:0;
  width:min(560px, 100vw);
  margin:0;
  border:0;
  border-left:1px solid var(--l-12);
  background:var(--l-face);
  padding:0;
}
.sheet[open]{ }
```

- 宽度 `min(560px, 100vw)`——560px 是 680px 正文栏宽的 82%，抽屉里的正文仍用 18px，但栏宽收到 480px（引文栏宽），行长 26 字
- 无圆角（V4 §1.5）
- 左侧 1px 细线，`.12` 透明
- 打开时页面其余部分加 `::backdrop`：`rgba(14,14,12,.4)`，无模糊（V4 禁大面积 `filter: blur()`，滚轮会卡）

### 动效：GSAP Flip 共享元素

这是全站唯一的「飞行」动效。案例卡片里的图飞进抽屉成为主图，读者能看出内容从哪来。

```js
gsap.registerPlugin(Flip);

function openSheet(card, sheet){
  if (animating) return;
  animating = true;
  const opening = !sheet.open;

  // 1. 旧内容淡出，避免尺寸变化被看见
  gsap.to(card.querySelectorAll('.card-visible'), {
    opacity: 0, duration: reduce ? 0 : .14, ease: 'power1.out',
    onComplete: flip
  });

  function flip(){
    // 2. First：记录卡片当前几何（含圆角）
    const state = Flip.getState(card, { props: 'borderRadius' });
    // 3. Last：切到抽屉布局（纯 CSS class，不算像素坐标）
    card.classList.add('is-flying');
    sheet.showModal();
    // 4. Invert + Play
    const incoming = sheet.querySelectorAll('.sheet-stagger');
    gsap.set(incoming, { opacity: 0 });
    Flip.from(state, {
      duration: reduce ? 0 : .55,
      ease: 'power3.inOut',
      scale: true,          // 用 transform 过渡，不干扰 margin:auto 居中
      absolute: true,       // 飞出文档流，邻居不塌
      onComplete(){
        card.classList.remove('is-flying');
        animating = false;
        sheet.querySelector('.sheet-close').focus({ preventScroll: true });
      }
    });
    // 5. 几何落定后，新内容依次淡入
    gsap.to(incoming, {
      opacity: 1, duration: reduce ? 0 : .35,
      delay: reduce ? 0 : .32, stagger: reduce ? 0 : .05, ease: 'power2.out'
    });
  }
}
```

**五个关键点**：

| 写法 | 为什么必须这样 |
|---|---|
| `Flip.getState(card, { props: 'borderRadius' })` | 默认只记录位置/尺寸/旋转/斜切。圆角要额外声明才跟着过渡 |
| `scale: true` | 用 transform 缩放过渡，不干扰 `margin: auto` 居中 |
| `absolute: true` | 卡片飞出文档流期间，其余卡片不会塌进它的格子 |
| 旧内容先淡出 `.14s` | 否则文字会在容器变形时跳字 |
| 新内容 `delay .32s` + `stagger .05s` | 等几何基本落定再出内容，文字不会在飞行途中乱闪 |

> 参数来源：[Flip Card to Modal: GSAP Flip Shared-Element Animation](https://webdevpuneet.com/ui-snippets/flip-card-modal/)（duration .55 / ease power3.inOut / 淡出 .14 / 淡入 delay .32 + stagger .05）；[GSAP Flip 官方文档](https://gsap.com/community/docs/v3/Plugins/Flip)（`getState` / `from` / `absolute` / `scale` / `props` / `nested` / `toggleClass` / `fade` 的语义）。

### slot 包装

卡片必须包一层 slot，否则 `position: fixed` 的卡片离开文档流后，网格里它的格子会塌，别的卡片会跳进来。

```html
<div class="card-slot">      <!-- 持有格子与宽高比 -->
  <article class="card">…</article>
</div>
```

```css
.card-slot{ position:relative; aspect-ratio:4/5; }
.card{ position:absolute; inset:0; }
```

### 关闭的三种方式

1. 点关闭按钮
2. 点 `::backdrop`
3. 按 Esc

三种都必须能关。`showModal()` 原生支持 Esc。

### 焦点管理

- 打开时焦点移入抽屉（落在关闭按钮上）
- 打开期间焦点困在抽屉内（`showModal()` 原生）
- 关闭后焦点回到触发它的卡片

---

# 第 2 部分｜逐屏改造清单

## 2.1 第 3 屏（改动最大）

### 子区 B｜数据条

**不改。** 四个数字必须第一眼可见（§0.1）。

### 子区 C｜案例 A《照见》

| 原 V4 写法 | 改为 |
|---|---|
| 「遇到的难题」段落常驻 | **常驻**（这是问题陈述，读者判断要不要继续看的前提） |
| 「具体做法」三条要点常驻 | **L1 行内展开**，收起时显示 `具体做法 · 3 项` |
| 「结果与改进」三条复盘常驻 | **L1 行内展开**，收起时显示 `结果与改进 · 3 项`，并**保留第一行结论**（100.9 万曝光 / 15.6% / 1,665）常驻 |
| 金句常驻 | **常驻**（金句是这一屏的记忆点） |
| 两个外链按钮常驻 | **常驻**（§0.1：原链是否存在必须露出） |
| 右侧 575×719 竖图 | **常驻**，作为 L3 抽屉的触发入口 |
| —— | **新增 L3 抽屉**：《照见》完整时间线（起量节点、评论区互动记录、UTM 补全过程） |

**改造后的第一眼**（左栏）：

```
案例 A
《照见》零投流 100.9 万曝光        30px 宋体 600
──────────────────────────────
遇到的难题                        13px 标签
荷赛纪实摄影书《照见》题材严肃……   18px 正文，680px
──────────────────────────────
具体做法 · 3 项                          ＋
──────────────────────────────
结果与改进 · 3 项                        ＋
《照见》自然破圈：小红书零投流拿到 100.9 万曝光、
15.6% 点击率、净增粉 1,665；             ← 这一行常驻
──────────────────────────────
│ 爱不是在消费苦难，是把苦难重新讲一遍。   22px 宋体 + 2px 竖线
──────────────────────────────
[小红书原笔记 ↗]  [B 站视频 ↗]  [完整时间线 →]
```

正文从 6 段压到 2 段 + 2 个折叠行，第一眼高度减少约 55%。

### 子区 D｜案例 B 文学奖

四栏 284px，每栏收起时只留标题 + 结果行：

```
71 家书店同步联动            跨界嘉宾流程统筹
──────────────              ──────────────
零预算触达 71 家并带动约      用轻量金句短视频延展
50 家同步发布。              奖项传播声量。
卡点与解法 · 2 项      ＋     现场与会后 · 2 项      ＋
```

展开后才是「真实卡点 / 具体解法 / 结果与复盘」三段式。

**四栏独立展开，互不影响**（多开）。

## 2.2 第 4 屏｜播客

| 元素 | 处理 |
|---|---|
| 节目表格 4 行 × 2 列 | **常驻**（表格本身就是摘要） |
| 三段试听的时间码与标题 | **常驻** |
| 每段的摘要文字 | **L1 行内展开**，收起显示 `46:13 · 摘要` |

## 2.3 第 5 屏｜AI 新榜

| 元素 | 处理 |
|---|---|
| 剧场主图 | **常驻** |
| 四类主体原创（四行条目） | **常驻**（V4 §5.2 已从卡片改成条目，本身够紧凑） |
| 5 步工作流横向流程图 | **常驻** |
| 方法论三栏大数字 | **常驻** |
| 9 篇代表作大表 | 表格**常驻**，每行末列加 `详情 →` 触发 **L3 抽屉** |

抽屉里放单篇的完整拆解（标题结构、导语写法、数据来源、配图逻辑）。

## 2.4 第 6 屏｜START

四张功能卡改 **L2 卡片延伸**。收起态只有编号 + 标题 + 一句话结果，展开追加「怎么用 / 解决什么」。

## 2.5 第 7 屏｜HUG

同第 6 屏。

## 2.6 第 8 屏｜双拆解

**不改。** 这一屏的任务是展示分析方法，两个拆解的版式必须完全一致（V4 §8 规定），加折叠会破坏对照关系。

## 2.7 第 9 屏｜联系我

**不加任何披露结构。** V4 规定留白 ≥55%、只有邮箱一个入口。加折叠违背这一屏的意图。

## 2.8 第 1、2 屏

**不加任何披露结构。** 第 1 屏是封面，第 2 屏是目录，两屏都没有需要收起的长文。

---

# 第 3 部分｜动效参考总表

| 参考 | 链接 | 提取什么 | 实测/来源 |
|---|---|---|---|
| **Vercel pricing FAQ** | https://vercel.com/pricing | 原生 `<details>` + `::details-content` + `interpolate-size: allow-keywords` + `content-visibility allow-discrete` 的生产实现；`height .25s cubic-bezier(.645,.045,.355,1)`；`overflow: clip`；`:has()` 焦点环；`@supports` + `motion-safe` 渐进增强 | **实测**：`20ba9fmap6e0r.css` 原文见 §1.2 |
| **GSAP Flip 官方文档** | https://gsap.com/community/docs/v3/Plugins/Flip | `Flip.getState(targets, {props})` → DOM 改动 → `Flip.from(state, opts)` 的三步；`absolute` / `scale` / `nested` / `props` / `toggleClass` / `fade` 的语义；`data-flip-id` 关联；`onEnter` / `onLeave` | 官方文档 |
| **Flip Card to Modal** | https://webdevpuneet.com/ui-snippets/flip-card-modal/ | 完整 fade-through 编排：旧内容淡出 `.14s` → 空容器 Flip `.55s power3.inOut` → 新内容 `delay .32s` + `stagger .05s` 淡入；slot 包装；焦点陷阱与焦点归还；`prefers-reduced-motion` 降级；`.is-flying` 提升层级 | 源码 |
| **FLIP Layout Morph** | https://gsapvault.com/effects/flip-layout-morph | grid-to-detail 共享元素：选中的图飞进详情框，邻居同时 reflow 成 strip；`is-moving` 期间解除 `overflow` 裁切；关闭时精确回到原格 | 效果说明 |
| **WAI-ARIA APG Accordion** | https://www.w3.org/WAI/ARIA/apg/patterns/accordion/ | `role=button` 包在 `role=heading` 里且 button 是 heading 内唯一元素；`aria-expanded` / `aria-controls`；panel 可选 `role=region` + `aria-labelledby`；超过约 6 个可同时展开的 panel 时避免用 `region`（landmark 泛滥） | 规范 |
| **MDN `interpolate-size`** | https://developer.mozilla.org/en-US/docs/Web/CSS/interpolate-size | `allow-keywords` / `numeric-only`（默认）；可插值的内在值：`auto` / `min-content` / `max-content` / `fit-content` / `content`(flex-basis)；**继承属性**，可在 `:root` 设；一端必须是 `<length-percentage>`；`calc-size()` 会自动启用 | 文档 |
| **BBC GEL Accordions** | https://bbc.github.io/gel/components/accordions | `aria-expanded` 状态切换；drawer 默认 `hidden`；图标 `rotate(180deg)` 切换；`flex-shrink: 0` 防图标被压缩；`justify-content: space-between` 让文字左、图标右 | 组件文档 |
| **Progressive Disclosure 词条** | https://www.switas.com/zh-CN/glossary/progressive-disclosure | 三条失败模式：藏决策前必需信息 = 隐瞒；标签不说明内部内容 = 迫使全展开；过度嵌套 = 探索；以及 SEO 与辅助技术要求 | 词条 |

---

# 第 4 部分｜给 Gemini 的执行清单

## 4.1 全局

1. 在 `:root` 加 `interpolate-size: allow-keywords`（继承属性，一处生效全站）。用 `@supports (interpolate-size: allow-keywords)` 包住，不支持的浏览器退化为瞬间展开。
2. 所有披露结构包在 `@media (prefers-reduced-motion: no-preference)` 里。开启减少动效的用户看到瞬间展开。
3. L1/L2 的过渡时长统一 `.25s`，缓动统一 `var(--ease)`（V4 §1.6 的 `cubic-bezier(.73,.24,.68,.82)`）。
4. L3 抽屉统一 `.55s` Flip + `.14s` 淡出 + `.32s` delay + `.05s` stagger。**不要给抽屉发明第四种时长。**
5. `overflow` 一律用 `clip`，不用 `hidden`。

## 4.2 逐条

- [ ] 第 3 屏案例 A：「具体做法」「结果与改进」改成 `<details>`，收起时显示 `具体做法 · 3 项` / `结果与改进 · 3 项`
- [ ] 第 3 屏案例 A：「结果与改进」收起时保留第一行结论（100.9 万 / 15.6% / 1,665）常驻
- [ ] 第 3 屏案例 A：新增 L3 抽屉「完整时间线」，由右侧竖图或新增按钮触发
- [ ] 第 3 屏案例 B：四栏每栏收起只留标题 + 结果行，展开显示「卡点 / 解法 / 复盘」三段
- [ ] 第 4 屏：三段试听的摘要改成 `<details>`
- [ ] 第 5 屏：9 篇代表作表每行末列加 `详情 →`，触发 L3 抽屉
- [ ] 第 6/7 屏：四张功能卡改 L2 卡片延伸，卡宽 380px 不变宽
- [ ] 第 1、2、8、9 屏：**不加任何披露结构**

## 4.3 验收

**功能**
- [ ] 所有 `<details>` 零 JS 即可展开（拔掉 JS 也能用）
- [ ] 键盘 Tab 能到每个 `summary`，Enter / Space 能展开
- [ ] 焦点环可见（`:has(.reveal-head:focus-visible)`）
- [ ] 抽屉三种方式都能关：按钮 / backdrop / Esc
- [ ] 抽屉关闭后焦点回到触发的卡片
- [ ] 抽屉打开期间背景不可滚动、不可聚焦

**内容**
- [ ] §0.1 的六类内容**全部第一眼可见**，没有被收进任何折叠
- [ ] 每个折叠的收起态都有条目计数
- [ ] 每个展开入口的字面说明了里面是什么（不出现「更多」「详情」这种空词）
- [ ] 嵌套深度不超过两层
- [ ] 被收起的文字存在于 DOM 里，不是点击时加载

**视觉**
- [ ] 披露结构本身不引入新的卡片样式（仍是 1px 顶线，无圆角无阴影无描边）
- [ ] 图标 1px 线性 16px，加号/减号切换
- [ ] 展开动画 `.25s`，没有瞬间跳变
- [ ] 收起时没有内容闪烁（`content-visibility` 一起过渡）
- [ ] 打开减少动效后所有展开变成瞬间完成

**性能**
- [ ] 抽屉打开/关闭无控制台报错
- [ ] 连续快速点击不出现动画叠加（`animating` 标志位）
- [ ] 滚动帧率不因披露结构下降（无大面积 `filter: blur()`）

---

# 附录｜与 V4 的关系

| 文档 | 管什么 | 冲突时 |
|---|---|---|
| V4 完整设计方案 | 字体、字阶、栏宽、配色、组件、网格、动效系统、导航、转场、逐屏版式 | —— |
| **V5 渐进式披露系统（本文件）** | **哪些文字收起来、怎么收、展开动效** | **以本文件为准** |
| V4 附录 C 实测勘误 | 两个必改数值（rail 距左 14px、首屏 perspective 2200px） | 以附录 C 为准 |

V5 不改 V4 的任何排版数值。折叠结构里的文字仍然遵守 V4 §1.2 的九级字阶和 §1.3 的三种栏宽。
