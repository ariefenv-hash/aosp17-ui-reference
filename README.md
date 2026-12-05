# 谷歌应用构建 & 小创意游戏 UI 借鉴点 · 核对稿

> 检索日期：**2026-12-05**（2026-12-05 按用户二次强调修订基准口径）· 来源 26 条 · **主基准：AOSP `android-17.0.0_r1`**
> 用途：**立项核对 + 建仓归档**。本稿已推送至 `aosp17-ui-reference` 仓。
> 核对方式：在第四节「待核对清单」逐条标 **要 / 不要 / 待定**，回我一句即可；确认后我再建仓、推送、配 Pages。

---

## ⛔ 全局基准铁律（用户 2026-12-05 二次强调 · 长期有效 · 跨仓库通用）

**一切参照基准 = AOSP 源码，版本锁定 `android-17.0.0_r1`（tag `94b4c163`，26Q2-release）。**

1. **官方 Web 版不是基准**：`@material/web`、Material Design 3 官网的 Web 组件 / 曲线 / 令牌表，是**为浏览器做过取舍的二次改造**（官方 Web conversion table 只是「用曲线尽量模拟弹簧」的等效近似）。可看效果、找线索，**不得当作真值，不得据此判定「源码就是这样」**。
2. **真值来源**：AOSP `frameworks/base`（含 `packages/SystemUI`、`packages/EasterEgg/landroid`）、`packages/apps/ThemePicker` / `WallpaperPicker2`、MDC-Android、androidx Compose material3、MCU 的 **Kotlin / Java / XML / res** 原文；常量、状态机、动效 spec 逐字照抄。
3. **类原生系统也可看**：Pixel 出厂实现、LineageOS 等类原生 ROM 的 framework / SystemUI 实现属同源旁证，可交叉验证；与 AOSP 冲突时**仍以 AOSP 17 为准**。
4. **取证通道**：国内镜像 TUNA / USTC / **BFSU** 的 `git ls-remote` + `git clone --filter=blob:none` 按需取 blob；`android.googlesource.com` / `cs.android.com` 被出口策略 403，不走 Gitiles / `?format=TEXT` 单文件接口；GitHub `aosp-mirror` 停更（2025-11-12）且无 17 tag，不可用于 AOSP 17。
5. **已落地的本地真源**：`ariefenv-hash/md3e-aosp-sources` → `A17_SOURCES.tsv` / `aosp17/`（103 文件，逐文件 sha256 见 `manifest.a17.sha256`）。
6. 语义冲突（如「平滑不突兀」与源码 spring 过冲）时：**先按源码落地并标注差异**，交用户裁决；不擅自用 Web 版或自创参数替换。

> 本条已同步写入：`md3` #18 §15、`md3/docs/aosp-porting-discipline.md`、`md3e-aosp-sources` README、`md3e-try` README（铁律 6 升级）。

---

## 零、基准口径 · 三层证据（最高优先级）

| 层 | 内容 | 用法 |
|---|---|---|
| **A · 真值** | AOSP `android-17.0.0_r1`：`frameworks/base`（含 SystemUI / EasterEgg landroid）、ThemePicker / WallpaperPicker2、MDC-Android、androidx Compose material3、MCU 的 Kotlin / Java / XML / res | **逐字照抄**，常量 / 状态机 / 动效 spec 以此为准 |
| **B · 同源旁证** | 类原生系统：Pixel 出厂实现、LineageOS 等类原生 ROM 的 framework / SystemUI | 交叉验证；冲突以 A 为准 |
| **C · 旁证（非真值）** | Material Design 3 官网、`@material/web`、官方 Web 曲线 / 令牌表、开发者博客 | 看效果找线索；**已有取舍，不得当基准** |
| **D · 灵感** | 行业媒体与独立游戏案例 | 只取交互与信息架构，不取数值 |

> 下文凡标 **[Web·取舍]** 的条目均属 C 层，落地前必须回到 A 层源码复核。

---

## 一、谷歌应用构建侧 [C 层 · 官方文档，含取舍，须回 AOSP17 复核]（M3 Expressive / Android 官方）

**1. 基线已经换代** [Web·取舍]
Material 3 Expressive 于 2026-12-02 进入稳定版，官方停止维护 Material 2；悬浮工具栏、分离式按钮、按钮组、波浪形进度指示器一并转正，还开放了「全应用统一自定义字体」。[18][17]
→ 新仓库以 **AOSP17 framework / MDC-Android / androidx 源码**为唯一基线；官网「稳定版」只是发布状态播报，组件形态与数值一律回源码核对，不预留 M2 兼容层。

**2. 表达力度有官方分档**
三档 `foundational / excellent / transformational`，官方明确建议**目标 excellent 或 transformational**；自适应一栏的要求是「响应式 + 百分比边距 → 断点（225dp）之后要**加价值** → 有条件时给大屏专属设计」，不是简单等比缩放。[15]
→ 可拿这三档当新仓库的自评尺。

**3. 动效物理系统 · Web 曲线表只是「取舍后的等效近似」** [Web·取舍]

Motion physics 真值是 AOSP / MDC-Android / androidx Compose material3 里的 **spring spec（阻尼 + 刚度）**，Kotlin / Java 常量为准。官方给 Web 的 conversion table 明写「Web 端尽可能用弹簧，否则用**模拟弹簧且不打断手势的曲线**」——它是浏览器端的近似，不是源码。[22]

| Web 等效曲线（仅实现旁证，非真值） | 时长 |
|---|---|
| Expressive fast spatial `0.42, 1.67, 0.21, 0.90` | 350ms |
| Expressive default spatial `0.38, 1.21, 0.22, 1.00` | 500ms |
| Standard slow spatial `0.27, 1.06, 0.18, 1.00` | 750ms |
| Standard fast effects `0.31, 0.94, 0.34, 1.00` | 150ms |
| Standard default effects `0.34, 0.80, 0.34, 1.00` | 200ms |
| Standard slow effects `0.34, 0.88, 0.34, 1.00` | 300ms |

✅ **冲突点 A 重新定性（按 2026-12-05 全局铁律）**：上一稿把「官方过冲 vs 你要的单调收住」当成待裁决项，是**拿 Web 版取舍当基准**了。正确做法是：
- 先去 AOSP17 / androidx Compose material3 `MotionTokens` / MDC-Android `tokens.xml` 读 spring 常量；Android 侧两套官方缓动令牌（MDC View 体系 `0.1,0.7,0.1,1` / `0.3,0,0.8,0.2` 与 androidx Compose Expressive `0.05,0.7,0.1,1` / `0.3,0,0.8,0.15`）按被移植组件的源库取值，见 `md3e-try` 铁律 6；
- 按源码落地，**若与「平滑不突兀」的实机观感冲突，标注差异交你裁决**，不擅自换 Web 曲线或自创参数；
- 类原生 ROM 的同源实现可用来解释「为什么真机上不突兀」。

**4. 可变字体轴做动态反馈**
官方把「动态字重 / 动态字宽 / 两者同时」列为表达性反馈手段，明确说不只第一方适用，第三方用 Roboto Flex 这类同样可变轴集也行。[8][17]
→ 资源仓 `md3e-try` 第 39 轮那个「可变字体游乐场 42 项」正好是可抄的真源。

**5. 分组容器（不是网格卡片）** [Web·取舍]
组件容器用灵活布局动态分配空间：可以均分求对称，也可以**策略性排布来建立视觉层级、强调重点、用动态视觉提示引导互动**。[8]
→ 对应你之前明确不要的「文字左边一条彩色竖标」那套 M3 惯用形式，官方其实给了别的解法。

**6. 新组件四个** [Web·取舍，形态与逐值 token 须回 MDC-Android / AOSP17 源码]
- **Toolbar**：承载高频操作，可与 FAB 配对 [17]
- **Split Button**：两段固定内隙 2dp，尾段 chevron 展开时旋转 180°、菜单贴尾段边缘；MD/LG/XL 在按下或展开时**尾段形变完美圆形**；每段最小触控 48dp [24][29]
- **Button Group**：注意它就是上一轮星墟「启动页点击后变平铺」踩过的挤压组，抄的时候要连 measure 语义一起抄
- **波浪形进度指示器**：可调波形与粗细 [17]

**7. 形状库 35 种 + 内置 shape morph**，另有更深的色调调色板与更广的令牌集、简化后的排版比例。[8][17]

**8. 自适应质量硬指标** [官方规范，非源码实现]
窗口大小类驱动布局；大屏用 Navigation rail / 多窗格 / 后缘面板；**触控目标 ≥48dp**；自定义 drawable 必须有聚焦态。[13] 2027-04 起 Google Play 对可折叠设备强制执行第 3 级自适应基准，不达标会影响上架与曝光。[20]

**9. 游戏大屏专项** [官方规范，非源码实现]
全屏渲染、HUD 安全区不受遮挡、折叠/展开/旋转/多窗口调整时**不丢状态、不偏移触控对齐**，HUD 按比例缩放；第 2 级还要求外接键鼠手柄全程可玩。[30][33]

**10. Google Clock 9.1 改版（双刃案例）**
顶部新增 1/5/10/15 分钟四个快捷预设、开始按钮上移到键盘上方、多计时器改网格 + 顶部滑动手柄切换。[9]
→ 可借鉴「高频操作前置」；同时官方媒体也指出它会**打破肌肉记忆**——这条正好提醒：老界面别轻易挪按钮。

---

## 二、小创意游戏 UI 安排侧

**1. 先定性：游戏 UI 不是网页后台**
优先级固定为 **生存/状态 → 目标/进度 → 即时反馈 → 氛围**；优先用仪表、图标、准星、徽章、告警条、冷却环、库存槽、小地图、世界内标签、紧凑簇，而不是通用数据卡。界面不该解释「一眼就懂的操作」，能靠图标/直接交互就别写文字。[11]

**2. 分区（两套，按朝向选）**
- 横屏：左下移动 / 右下主动作（副动作成弧排布）/ 左上生命护盾 / 顶中目标计时 / 右上暂停与小地图 / **中心保持空** [16]
- 竖屏：底部三分之一放高频操作，顶部放状态，中间留给玩法 [16]
- 顶左目标·波次·距离·计时，顶右分数·货币·连击，屏外目标给方向指示器 [11]

**3. 数字不抖**
分数/计时/弹药/速度/最佳值一律**固定宽度数值容器**；CSS 一行 `font-variant-numeric: tabular-nums` 即可避免 9→10 触发 reflow 与整行跳动（OpenType `tnum`，Inter / Roboto / system-ui / 思源黑体都支持）。[11][27][31]

**4. 状态必须齐全（别只做一个 HUD）**
游戏内 HUD / 暂停恢复 / 设置与无障碍 / 失败重试 / 胜利里程碑 / 加载·空·错误 / 移动端触控 / 调试面板独立门控。[11][16]

**5. 自适应 HUD 的量化规则**
出现 **0–150ms 快**、保持到读数稳定、**400–800ms 慢淡出**；显示与隐藏用**不同阈值**防抖（例：低于 40% 显示、高于 80% 隐藏）；上下文切换要**整簇整体替换**，「部分动部分不动」最破坏空间记忆。[19]

**6. 引导会自己退役**
按「玩家已成功完成若干次」衰减，而不是固定计时器；长期回归的玩家要留一个重新唤回入口。[19]

**7. HUD 自定义是结构要求，不是选项菜单装饰**
全局缩放滑块（回报最高的一档）/ 逐元素显隐 / 全局透明度（带下限）/ 色觉替代色板 / 安全区 inset；**关键状态绝不只靠色相编码**，形状、位置、数值做冗余。[19]

**8. 移动端物理约束**
拇指区、触控目标 ≥44–48 CSS px、相邻控件留足间距、`pointerup / pointercancel / lostpointercapture / blur / visibilitychange` 全处理、只在控制区用 `touch-action`、安全区 inset、字号别纯按视口宽度缩放、别用负字距、必须测最长数值（高分 / 多位数计时 / 长标签）。[11][16]

**9. 视觉克制**
偏好「有意义的几何、边框、刻度、发光点缀、材质线索」的克制面板，少嵌套卡片；有限状态色 + 中性表面；**避免一水儿紫蓝渐变**，除非世界观强支撑。[11]
→ 和你定的「扁平态 + 默认青蓝、不要紫色审美疲劳」一致，这条可以当官方背书。

**10. 极简 / 叙事案例**
- **Universal Paperclips**：界面伪装成老旧后台数据面板，靠纯数据演进把回形针作坊推到宇宙尺度 [25]
- **A Dark Room / Candy Box 2**：稀疏信息逐步展开，每一条新出现的信息都显得刻意；纯字符也能撑起氛围 [25][32]
- **时间循环 / 因果叙事**：先跑通「最小可用流程」再画全套页面；用**状态变量驱动画面**而不是写死标签文案；把多次循环造成的扰动汇总成一条可见时间线 [26][23]
- **Google Doodle**：核心是「交互密度 vs 技术负载」的平衡，不安装、不占资源，在功能性间隙提供无负担娱乐 [12]

**11. AOSP 彩蛋 landroid 的 HUD（和星墟最同源）**
Android 14 太空彩蛋：**左下**推力百分比 / 坐标 / 速度，**左上**最近恒星名（Android 梗）/ 光谱型 / 半径 / 质量 / 轨道天体数，轨道用蓝线可视化，靠坐标导航到 (0,0) 找恒星，再向外找行星、着陆看信息。[21] Android 17 Beta 4 把入口改成「连星解锁 Logo」，长按 Logo 进太空小游戏。[28]
→ 这套「坐标 + 航志条目 + 轨道线」的信息架构，就是新仓库做彩蛋合集时可直接复用的骨架。**真值在 A 层**：`frameworks/base/packages/EasterEgg/src/com/android/egg/landroid/`（A14 11 → A15 13 → A16 14 → A17 15 文件），`Universe.kt` 的 `GRAVITATION=1e-2f` / `KEPLER_CONSTANT=50f` / `PLANETARY_DENSITY=2.5f` 等常量逐字取源码；本文 21/28 只作效果旁证。

---

## 三、落到新仓库的候选（只列，不定 · 均已按 AOSP17 重锚）

| # | 候选 | 来自 |
|---|---|---|
| C1 | 以 M3 Expressive 稳定版为唯一基线，全应用统一字体变量 | 一·1 / 一·7 |
| C2 | 动效 token 直接读 **AOSP17 / androidx Compose `MotionTokens` / MDC-Android `tokens.xml` 的 spring 常量**；Web 曲线表只留作降级实现旁证 | 一·3 / 零·A |
| C3 | HUD 四分区 + 等宽数值 + 屏外方向指示器 | 二·2 / 二·3 |
| C4 | 自适应 HUD（快显慢隐、双阈值、整簇切换）+ 引导自衰减 | 二·5 / 二·6 |
| C5 | 设置页照 HUD 自定义五项做：缩放 / 逐项显隐 / 透明度 / 色板 / 安全区 | 二·7 |
| C6 | 彩蛋合集用 landroid「坐标 + 航志条目 + 轨道线」做统一外壳 | 二·11 |
| C7 | 可变字体轴随按压做动态字重（抄资源仓第 39 轮游乐场） | 一·4 |
| C8 | 48dp 触控 + 折叠/旋转状态与触控对齐 + 大屏 Navigation rail | 一·8 / 一·9 |

**两个已识别的取舍**
- **冲突点 A（按新铁律已收敛）**：不再拿 Web 过冲曲线当基准；按源码 spring 落地，观感差异标注后交你裁决。
- **冲突点 C（新增）**：原稿把 Material Design 官网 / Web 版当权威基准，已整体降级为 C 层旁证。
- **冲突点 B**：官方「更深的色调调色板 / 更广令牌集」不等于渐变；你已定**扁平态**，这条按你的口径走，不跟官方示例里的紫蓝渐变。[8][11]

---

## 四、待核对清单（请逐条回我 要 / 不要 / 待定）

1. 上面 C1–C8 哪些进新仓库、哪些砍掉？
2. **动效口径确认**：① 按 AOSP17 spring 常量落地（推荐，符合全局铁律）② 源码落地 + 另留一套「平滑单调」可切换 ③ 先出 AOSP17 常量清单再定
3. 新仓库定位：① 纯资料/规范归档仓 ② 可运行的 UI 演示仓（Pages）③ 直接做成彩蛋合集应用（Pages + APK）
4. 仓库名（未指定我就用中文可读名，如 `m3e-ui-reference`）· 公开还是私有
5. 是否配 Pages；是否同时出 APK；是否要自动构建工作流
6. 是否沿用「排除模板文件」的归档口径（metadata.json / .env.example / bun.lock 等）
7. 资料要不要连**来源原文快照**一起入库（本稿 + 26 条来源清单），还是只留本稿
8. 要不要把 `md3e-try` 第 39 轮字体馆、`md3e-aosp-sources` 真源作为交叉引用写进 README
9. 是否要我先按 C1–C8 出一版**静态 UI 预览图**给你看，再决定建仓内容
10. 推送时机：你说「核对一下之后建新仓库发送」——**本轮不建仓**，等你回完这批再动

---

## 五、来源清单（编号对应正文 [N] · 已按零节三层重标）

> **A 层（真值）** = `md3e-aosp-sources` 的 `A17_SOURCES.tsv` / `aosp17/`；**B 层** = 类原生 ROM 同源实现；**C 层** = 下表中标「官方/文档」者，含 Web 取舍；**D 层** = 行业案例，仅灵感。下表「用于」列的条目前若标 `[Web·取舍]`，落地前必须回 A 层源码复核。


| N | 来源 | 等级 | 用于 |
|---|---|---|---|
| 8 | Android Developers《Material 3 富有表现力的设计语言》 | 极高 | 一·4 / 一·5 / 一·7 |
| 9 | 腾讯新闻 / Android Authority「Google Clock 9.1 改版」 | 较高 | 一·10 |
| 10 | TrueSight《游戏 UI 布局设计避坑指南》 | 较低 | 二·1 参照 |
| 11 | Game UI Patterns（HUD / 菜单 / 触控 / 响应式规范） | 较高 | 二·1·2·3·4·8·9 |
| 12 | TrueSight《解构 Google Doodle 的微型交互革命》 | 较低 | 二·10 |
| 13 | Android Developers《第 2 级 — 自适应优化》 | 极高 | 一·8 |
| 14 | CSDN「HUD 四层信息层级 / Stack 布局」 | 较低 | 二·1 参照 |
| 15 | Android Developers《Levels of expression》 | 极高 | 一·2 |
| 16 | floow.design《Game UI Design for Mobile》 | 中等 | 二·2·4·8 |
| 17 | Material Design 3 官网（M3 Expressive / 组件 / 形状库） | 极高 | 一·1·6·7 |
| 18 | IT之家「M3 Expressive 稳定版、M2 停止维护」2026-12-02 | 较高 | 一·1 |
| 19 | GameDesign.gg《HUD Design Principles》 | 中等 | 二·5·6·7 |
| 20 | Android Developers《Google Play 全新自适应质量标准》 | 极高 | 一·8 |
| 21 | 9to5Google《Android 14 easter egg space minigame》 | 中等 | 二·11 |
| 22 | Material Design 3《Motion physics system / Web conversion table》 | 极高 | 一·3 |
| 23 | Talescape《故事仪表板》 | 中等 | 二·10 参照 |
| 24 | GitCode《MaterialSplitButton 完整指南》 | 中等 | 一·6 |
| 25 | 电玩帮《极简字符与数据面板小游戏》 | 中等 | 二·10 |
| 26 | 代码聚汇《把 IP 设定翻译成可交互规则》 | 较低 | 二·10 |
| 27 | AIProductHub「tabular-nums 解决数值抖动」 | 较低 | 二·3 |
| 28 | 17173 / IT之家「Android 17 Beta 4 彩蛋玩法」 | 较低 | 二·11 |
| 29 | split_button_m3e（Flutter M3E Split Button 逐值 token） | 较高 | 一·6 |
| 30 | Android Developers《New large screens & foldables quality for games》 | 极高 | 一·9 |
| 31 | GitHub《HMI 精细化改造方案（等宽数字 + 固定槽位）》 | 较高 | 二·3 |
| 32 | XoomGames《A Dark Room》 | 中等 | 二·10 |
| 33 | Android Developers《游戏的大屏设备质量指南》 | 极高 | 一·8 / 一·9 |

> 权威性说明：`极高` = Google / Material 官方文档；`较高 / 中等` = 行业媒体与设计指南；`较低` = 案例与经验帖，仅作旁证，不作为规范依据。
> 本侧直访部分站点受出口策略限制，以上内容来自检索摘要；标「极高」的官方页如需逐字原文，我可以在建仓时把抓到的正文一并归档。
