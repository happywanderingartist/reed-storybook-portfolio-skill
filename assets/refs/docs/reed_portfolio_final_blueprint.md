# 胡颀睿（Reed）个人作品集 · 完整版设计方案（V8.0 终极定稿）

> **致所有执行本方案的 AI / 开发者**：
> 1. **必须先看图片与 `.mp4` 原版视频**：仓库 `assets/refs/images/` 内已贴好全部定调图，`assets/refs/motion_videos/` 内已上传 4 段原版 `.mp4` 动效视频——**制作任何动效前，必须先观看对应 `.mp4` 的逐秒运动节奏，严禁凭空臆造**；
> 2. **剧场主图优先直接引用仓库原图**（如 `03_venus_whiteboard.jpg`、`04_pearl_headphones.jpg`），如需微调或新绘，必须严格按本方案每章附带的**「中英文逐像素生图提示词」**生成，严禁自行改成暗黑地牢；
> 3. **中文排版字阶纠偏**：正文统一 **`17px`**（行高 `1.9`，深墨 `#292919`），高对比衬线大标题 **`36–48px`**，核心数据 **`56px` 直接落暖纸 `#dcdcd0`**（配细线分隔，**严禁套圆角白卡片**），关键金句配 **左侧 `2px` 竖线引文块 + 暖金下划线高亮**；
> 4. **文案一字不差**：`portfolio_copy_v22_final.md` 里的 `01–07` 全部文字、数字、表格与原链必须 100% 完整呈现在页面上。

---

## 第 1 页｜开篇封面（明亮蓝天石柱大门 × 飞翔穿梭镜头时间轴）

![The Gate of Heaven](../images/01_gate_of_heaven.jpg) ![Solana Arcade](../images/01_solana_arcade.jpg)

- **参考图与提取元素**：
  - `../images/01_gate_of_heaven.jpg` → **提取**：明亮清晨蓝天白云、远景雪山、左右巨型古典石柱大门、前景虚化白花橄榄枝与 `1px` 细白星轨线；
  - `../images/01_solana_arcade.jpg` → **提取**：门内古典拱廊里的现代混搭氛围；
  - **必看原版视频**：`assets/refs/motion_videos/02_alethia_3d_scroll.mp4`（学习其“前景加速向两侧退散 + 核心体向镜头急速冲刺”的飞翔质感）。
- **镜头与时间轴精确绑定（`ScrollTrigger scrub: 1`，总长 `260vh`，`perspective: 950px`）**：
  - **`0%`（静止开屏）**：明亮蓝天白云与雪山透过石柱大门映入眼帘，前景白色橄榄枝轻柔呼吸微晃（`4.7s`），金色浮尘缓缓上升；「胡颀睿 · REED」静静落于底部留白区，绝不遮挡门洞。
  - **`0% → 55%`（推门飞入）**：滚轮向下推进——`L1` 前景花枝与云絮（`z:+180px → +720px`）向屏幕两侧极速飞掠出镜；`L2` 左右石柱门扇向两边滑开并迎面放大（`scale: 1 → 2.4`），镜头产生真实的**失重飞翔穿门感**；同时 `L4` 雪山蓝天稳步推近。
  - **`55% → 100%`（无缝切入第 2 屏）**：穿过门洞瞬间，暖光逐渐沉入深邃暗调油画星尘，第 2 屏的**《抱银鼠的女子》与发光旋转圆章目录**直接从门洞正中央 Z 轴深处（`z:-480px → 0px, scale:0.75 → 1`）迎面飞来接管全屏！

---

## 第 2 页｜全站目录（图 `18` 旋转圆章目录）

![图18 旋转圆章目录](../images/02_pin18_rotating_medallions.png) ![JAN VAN EYCK 龟裂质感](../images/05_jan_van_eyck_cracked.png)

- **参考图与提取元素**：
  - `../images/02_pin18_rotating_medallions.png`（图 `18`）→ **提取**：深邃暗调巨幅名画肖像铺底 + 中心及环绕的 6 枚圆形发光徽章轨道；
  - `../images/05_jan_van_eyck_cracked.png` → **提取**：油画真实龟裂纹理与极简竖线小标。
- **人物与动效**：底图是 **达·芬奇《抱银鼠的女子》切奇莉亚** 巨幅肖像；圆环上 6 枚圆章（对应第 3–8 页主角）沿轨道**持续平滑公转**，转至正前方中央的徽章自动放大至 `1.25×` 并亮起暖金光环（内部头像反向自转以保持永远正立），下方同步浮现章节大标题；鼠标悬停停驻、点击平滑直达对应页；**严禁在下方加多余的方框按钮**。

---

## 第 3 页｜`01` 个人概览 + `02` 单向空间（维纳斯白板会议）

![维纳斯白板开会](../images/03_venus_whiteboard.jpg)

- **参考图与提取元素**：
  - **直接采用原图 `../images/03_venus_whiteboard.jpg` 构图（严禁画成暗绿地牢！）**：明亮暖紫红/米白墙面现代会议室，**《维纳斯的诞生》维纳斯**站在立式白板前持黑笔画出《照见》`100.9 万` 上升曲线，**《最后的晚餐》门徒** 围坐在白色长桌旁（桌上摆矿泉水瓶、纸巾盒、打开的笔记本电脑、牛皮纸捆好的精装书）；
  - **必看原版视频**：`assets/refs/motion_videos/03_9to5_publication.mp4`（项目图展台 `16° → 0°` 翻平）与 `04_gsap_timeline_swap.mp4`（暖金高光依次扫过）。
- **排版与衔接**：
  - 上半屏剧场：白板曲线随滚轮生长，桌面纸页微动；底部暖纸 `#dcdcd0` 解释栏以圆角纸幕（`28px`）向上平滑叠接。
  - 下半屏正文（**`17px` 正文 / `36–48px` 衬线标题 / 无死板方框**）：`4:8` 概览与 4 组 `56px` 大数字直接落暖纸（配 `1px` 细线分隔）→ 左文右图（案例 A《照见》+ 翻平截图展台）→ 上导语下 4 栏横排（案例 B 书店文学奖 4 件事，难题/解法/结果首词加粗 + 左侧 `2px` 竖线引文块）。

---

## 第 4 页｜`03` 播客《螺丝在拧紧》Vol.116（戴耳机的珍珠少女）

![戴耳机少女](../images/04_pearl_headphones.jpg)

- **参考图与提取元素**：`../images/04_pearl_headphones.jpg`（古典贵女戴银灰监听大耳机刷手机神态）+ `../images/08_emochi_couch.jpg`（人物上方极简播客悬浮气泡）+ *Caravaggio* 深墨绒布暗场与 `1px` 细引线。
- **人物与场景**：**维米尔《戴珍珠耳环的少女》**（蓝黄头巾 + 左耳珍珠耳环），头巾外架银灰监听大耳机、手托刷小宇宙的手机；背后深墨绒布暗场配温暖侧逆光。
- **动效与排版**：耳机外圈同心声波环缓慢呼吸扩散；下方深墨色解释栏（左 5 列完整节目表格，右 7 列 4 枚声波节点 `10:51 / 46:13 / 01:05:08 / 01:27:32` + `17px` 总结段）；页尾以 **SVG 百叶窗遮罩** 揭开第 5 页。

---

## 第 5 页｜`04` AI 新榜（抱银鼠的女子 × Working! CRT）

![抱银鼠女子敲键盘](../images/05_keyboard_girl.jpg) ![Working CRT](../images/05_up08_working_crt.png) ![sevenform](../images/05_sevenform_type.png)

- **参考图与提取元素**：`../images/05_keyboard_girl.jpg`（16 世纪少女敲机械键盘）+ `../images/05_up08_working_crt.png`（桌上的米白复古 CRT 显示器正显示《创造亚当》双指触碰 + `Working!`）+ `../images/05_sevenform_type.png`（大字穿插油画构图）+ `../images/05_jan_van_eyck_cracked.png`（龟裂肌理）。
- **人物与场景**：**达·芬奇《抱银鼠的女子》切奇莉亚**怀抱雪白银貂（银貂探头看 CRT 屏幕），双手在发光米白客制化机械键盘上打字，面前摆 **Working! CRT 显示器** 与一叠荧光笔标记文稿。
- **动效与排版**：CRT 屏幕微光呼吸、前景纸页随滚轮上浮；正文分 `2×2` 四类原创块 → 5 步横向流程图（随滚轮点亮）+ 3 栏方法论（`222 篇 → 9 份模板`）→ 全宽 `1px` 横线 9 篇代表作大表。

---

## 第 6 页｜`05` 产品 01 · START 独立页（《雅典学院》青年打卡巡礼）

- **参考图**：`assets/refs/pins/19_885309239276538493.jpg`（古典广场淡影）+ `assets/refs/motion_pins/m18_873557658955176380.jpg`（横向功能画廊）。
- **超精细画面描述（防 AI 乱画）**：
  - **人物**：**拉斐尔《雅典学院》年轻学者**（卷发、古典深红丝绒披风叠米白衬衫，面部保持油画沉静神态与龟裂笔触）。
  - **身上与手中物品（极具体）**：肩背一只**透明 PVC 痛包**（里面清晰装着一只身穿迷你古典斗篷的可爱**棉花娃娃**和两枚演出徽章）；他**右手高举智能手机**（屏幕正处于“同款取景地对比打卡”相机界面），**左手夹着一张带有几何镂空窗格的米白实体「START 演出纪念票根」**；身旁空气中漂浮着一条**微光虚线巡礼地图**，标注「已核验机位」「已闭馆灰标」「物料互换点」。
  - **背后场景**：黄昏暖橘色的欧洲古典石柱广场与剧场外墙，柔和夕阳打在人物肩头。
  - **生图提示词（若需 AI 重绘时使用）**：`Oil painting in the style of Raphael, young scholar from School of Athens with calm deadpan expression, wearing crimson velvet cloak over cream tunic, carrying a transparent ita-bag containing a cute miniature cotton plush doll, holding up a modern smartphone camera in right hand to take a landmark photo, holding a geometric die-cut paper ticket stub in left hand, glowing dotted pilgrimage route pins floating nearby, warm sunset European classical piazza background, fine craquelure oil texture, editorial museum lighting.`
- **排版与动效**：巡礼虚线随滚轮向前延伸点亮；正文「一句话定位大字 → 并排双表（痛点表 ｜ `Mapstr / Wanderlog` 竞品表）→ 4 列横向滑动功能卡」。

---

## 第 7 页｜`05` 产品 02 · HUG 独立页（古典牧羊女与不枯萎玻璃盆栽小树）

![FOCUS 鼠尾草绿](../images/07_hug_focus_sage.jpg) ![Self Doubt](../images/07_hug_self_doubt.jpg)

- **参考图与提取元素**：`../images/07_hug_focus_sage.jpg`（鼠尾草绿与浅暖灰温柔色调）+ `../images/07_hug_self_doubt.jpg`（手部温柔捧物与穿插字）+ `04_gsap_timeline_swap.mp4`。
- **超精细画面描述（防 AI 乱画）**：
  - **人物**：**布格罗/米勒风格古典油画牧羊女**（盘发、亚麻长裙，神情极其松弛宁静地坐在亚麻软垫上）。
  - **手中与身旁物品（极具体）**：双手轻捧着一只**温热米白陶瓷水杯**（升起极淡热气）；身旁矮木几上放着一只**透明玻璃微缩生态盆栽，里面生长着一棵微微发光、树梢挂着 7 颗晶莹露水的「永不枯萎小树」**，旁边安静躺着一张印有「安心休息卡」的暖黄厚棉纸卡与合上的小树洞日记本。
  - **背后场景**：鼠尾草绿与暖灰交织的古典木窗，清晨斜阳透过窗格温柔照在树叶上。
  - **生图提示词**：`Oil painting in the style of Bouguereau, serene classical maiden sitting comfortably on linen cushion, holding a warm ceramic mug with both hands, beside her on a wooden side table sits a glowing miniature tree inside a glass terrarium with glistening dewdrops on its leaves, a warm cream rest-card and closed linen journal nearby, soft sage-green sunlit window background, calm healing quiet-luxury atmosphere, visible oil brushstrokes.`
- **排版与动效**：小树枝叶按 `4.7s` 轻柔呼吸摇曳；正文「一句话定位 → 并排双表（痛点表 ｜ `How We Feel / Finch / Forest` 竞品表）→ 3 列功能区（含可真实点击把步骤缩到 10 秒的按钮演示）」。

---

## 第 8 页｜`06` 产品双拆解 · Lovable × Emochi（杜普医生的机器人解剖 × `up03` 宴会戴 VR）

![杜普医生的解剖课](../images/08_dr_tulp_anatomy.jpg) ![宴会戴VR](../images/01_up03_banquet_vr.png) ![卧榻女神](../images/08_emochi_couch.jpg)

- **参考图与提取元素**：
  - `../images/08_dr_tulp_anatomy.jpg`（伦勃朗《杜普医生的解剖课》主构图）；
  - `../images/01_up03_banquet_vr.png`（**你指定移入本幕的 `up03` 宴会戴 VR 男女**：放在手术台右侧/沉浸体验区，直接对应 Emochi 的虚拟角色沉浸与出戏反差！）；
  - `../images/08_emochi_couch.jpg`（`((OOC: 不要替我说话))` 悬浮对话气泡）；
  - **Codrops 深度重打光**：`https://tympanus.net/Tutorials/RelightingImages/`（鼠标化作冷白手术无影灯实时照亮画面）。
- **人物与场景**：**伦勃朗《杜普医生的解剖课》杜普医生与学者**围观手术台上一台**半透明玻璃外壳 AI 机器人**（夹起发光的 `Supabase` 模块与 `5 Credits` 连线）；右侧席位坐着 **`up03` 戴复古 VR 头显的文艺复兴男女**，头顶浮着 `((OOC: 不要替我说话))` 警示气泡，把“AI 造物解剖（Lovable）+ 虚拟沉浸出戏（Emochi）”一次讲透。
- **排版与衔接**：下方分「拆解 01 Lovable（6 步漏斗 + 左右对照 + `P0/P1` 全表）」与「拆解 02 Emochi（左漏斗代价 + 右 `emochi_home.png` 实拍图 + `P0/P1` 全表）」；页尾日光暖白向上漫开进入第 9 页。

---

## 第 9 页｜`07` 联系我（晨光画室与质感丝绒信封）

![明亮画室](../images/09_morning_studio.jpg) ![丝绒信封](../images/09_velvet_envelope.jpg)

- **参考图与提取元素**：`../images/09_morning_studio.jpg`（明亮晨光画室与大片暖白留白）+ `../images/09_velvet_envelope.jpg`（深酒红丝绒纹理欧式三角盖信封 + 暖金浮雕火漆蜡印 `R` + 毛边棉纸内卡）。
- **人物与场景**：**维米尔《地理学家》风格微笑创作者**立于清晨阳光斜照的复古画室亮窗旁（实木画桌、洗净油画笔筒、半杯手冲咖啡、摊开手账与干花）。
- **动效与转化**：窗纱 `5.3s` 微动；悬停信封火漆微亮上抬 `4px`，点击三角封盖 `rotateX(160deg)` 掀开抽出毛边厚棉纸邀请卡，显出 `1504932532@qq.com` 并一键复制。
