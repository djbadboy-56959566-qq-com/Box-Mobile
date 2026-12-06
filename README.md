# Box-Mobile — 黑盒子手机版（竖屏）

从 [takagen99/Box](https://github.com/takagen99/Box)（黑盒子，T 版）fork，改成竖屏手机版。
上游基线：`258a5fe`（2026-02-27）。

## 和黑盒子 TV 版的区别

- 竖屏：首页、详情、历史、收藏、聚合搜索、应用列表等 12 个 Activity 由强制横屏
  （`sensorLandscape`）改成竖屏（`sensorPortrait`）；播放页、直播页改成自由旋转
  （`sensor`），看视频时仍可横屏全屏，播放器自带的竖/横切换按钮继续有效。
- 首页海报一排 3 个（竖屏手机），横屏 TV 版是 5/6 个。
- `layout-port/` 里放了竖屏专用布局：首页、分类页、详情页（海报在上、信息在下，
  顶栏窄边距、日期隐藏）。其他布局沿用 TV 版。
- `App.java` 里删掉了“竖屏宽高互换成横屏”的 AutoSize 逻辑，竖屏按真实尺寸缩放，
  否则 UI 会按横屏比例放大溢出。
- 黑色皮肤、设置、聚合搜索、阿里云盘挂载、多 jar、直播 EPG、Kodi 入口等功能
  原样保留，没有重做皮肤，也没有改成 Material 3。

## 包名（能和电视版同时装）

| 版本 | 包名 |
| --- | --- |
| 黑盒子手机版（通用） | `com.github.tvbox.osc.tk.mobile` |
| 黑盒子手机版（海信，v1 未编） | `com.github.hisense.osc.tk.mobile` |
| 黑盒子 TV 版 | `com.github.tvbox.osc.tk` |

## v1 范围

- 只编通用版 + java 版（normal），arm64 + armeabi 两个包，Android 5.0+。
- python 版、海信版不在 v1，后续再加。
- 空壳：不内置任何影视资源和数据源，用户自己填点播源、直播源。

## 构建

推到 `main` 或手动触发工作流 `Box-Mobile Build`，Java 17，
编 `assembleArm64GenericNormalRelease` + `assembleArmeabiGenericNormalRelease`，
产物在 Artifact `Box-Mobile` 里。

## 签名

Release APK 用合集共用的测试 key 签名：`.github/workflows/TVBoxOSC.jks`，
别名 `TVBoxOSC`，两个密码都是 `TVBoxOSC`（和合集工作流签白/黑盒子同一把 key，
已公开在合集仓库里）。构建工作流里 `Release Apk Sign` 一步注入签名配置
（v1+v2 签名），`Verify APK signature (apksigner)` 一步校验签名，验不过就失败。

## 已知限制
- 只有首页、分类、详情做了竖屏专用布局；设置页、搜索页、直播页等沿用 TV 版布局，
  竖屏下能用，但部分弹窗、筛选界面仍是 TV 尺寸，需要真机验证后继续调。
- 播放页横屏全屏依赖播放器自身的旋转切换，竖屏下视频是竖向 letterbox。

## 上游默认设置（原 README 保留）

`/src/main/java/com/github/tvbox/osc/base/App.java` 里 `initParams()`：

- HOME_REC 2（历史）、PLAY_TYPE 1（IJK）、IJK_CODEC 硬解码
- HOME_SHOW_SOURCE true、HOME_NUM 2、DOH_URL 2、SEARCH_VIEW 2
