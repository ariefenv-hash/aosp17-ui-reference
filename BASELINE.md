# 基准与取证通道 · AOSP android-17.0.0_r1

> 全局基准铁律全文见 [README.md](README.md) 第零节前。本文件只给「去哪儿取真值」。

## 一、版本锁

| 项 | 值 |
|---|---|
| tag | `android-17.0.0_r1` |
| commit | `94b4c163`（26Q2-release，2026-05-21） |
| manifest 中正式 tag 数 | 3061（14.* 71 / 15.* 34 / 16.* 4 / **17.0.0_r1 1** / 18.* 0） |

## 二、主锚点（A 层）

| 仓内路径 | 用途 |
|---|---|
| `aosp17/apps_ThemePicker/.../ColorOptionIconView.kt` | 动态取色三色拼盘 / 四象限 |
| `aosp17/apps_WallpaperPicker2/...` | 壁纸选择、OptionBounceable |
| `frameworks/base/packages/SystemUI/` | 涟漪、通知 shade、Monet 角色 |
| `frameworks/base/packages/EasterEgg/src/com/android/egg/landroid/` | 星空彩蛋（14→17 渐进：11/13/14/15 文件） |
| `frameworks/base/core/java/.../RippleShader.java` 等 | 涟漪 shader 常量 |
| `mdc-android/1.14.0`、`androidx/androidx-main`、`material-color-utilities/main` | 组件 / Compose MotionTokens / HCT |

本地真源：`ariefenv-hash/md3e-aosp-sources`，`A17_SOURCES.tsv` 103 文件，`manifest.a17.sha256` 逐文件校验 0 失配。

## 三、类原生系统（B 层）

Pixel 出厂 framework / SystemUI 实现、LineageOS 等类原生 ROM 属同源旁证。可用来解释真机观感与交叉验证；**与 AOSP 17 冲突时以 AOSP 为准**，并在交付文档标注差异来源。

## 四、取证通道（本侧实测 2026-12-05）

- ✅ 通：TUNA / USTC / **BFSU** 的 `info/refs?service=git-upload-pack`（200）、`git ls-remote` 查 `android-17.0.0_r1` 三家命中、`git clone --filter=blob:none` partial clone `frameworks/base` 得 64,869 路径并按需取 `Universe.kt` 原文
- ❌ 挡：`android.googlesource.com` 全路径 403 `policy_default_denied`；`cs.android.com` / `source.android.com` / `dl.google.com` / `maven.google.com` 同；Gitiles `?format=TEXT` 单文件接口不可用
- ❌ 不可用：GitHub `aosp-mirror/platform_frameworks_base` 停更 2025-11-12，最高 `android-16.0.0_r3`，**无 17 tag**
- ⚠️ `git://` 9418 端口 TCP 假通、实际 reset；大仓全量 clone 不稳，长任务走 CI

## 五、C 层（明确降级）

Material Design 3 官网、`@material/web`、Web conversion table、开发者博客：**为浏览器做过取舍的二次改造**。可看效果、找线索，不得当真值。原核对稿中所有「官方 Web 曲线表 / 组件形态」条目已按此降级。
