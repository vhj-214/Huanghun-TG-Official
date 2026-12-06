# 黄昏客户端「黄昏插件功能设置」移植到官方 Telegram Android 13.4.4 核对报告

## 一、仓库与基线

| 项目 | 内容 |
|---|---|
| 官方仓库 | https://github.com/DrKLO/Telegram ，master `7606ec2c4`（update to 13.4.4 (7407)），完整克隆，28 个子模块全部 unshallow |
| 黄昏仓库 | https://github.com/vhj-214/Huanghun-TG ，dev `db23d9d353`（基于官方 13.4.0 `378037ad3`），完整克隆 |
| 新仓库 | https://github.com/vhj-214/Huanghun-TG-Official （private） |
| 分支 | `master`＝官方 13.4.4 完整历史；`huanghun-port`＝移植结果（`927645969f` 全量移植 + `5a5b782762` 钩子修复） |
| 移植方式 | 以官方 13.4.4 为基线，覆盖黄昏 Java/Kotlin 源码、资源、assets、JNI 修改，逐个修复与官方新引擎（tgcalls/webrtc/media3）的接口差异 |

## 二、编译验证

| 检查 | 结果 |
|---|---|
| `:TMessagesProj:compileDebugJavaWithJavac` | **0 错误**（compile89、修复钩子后 compile91 复验） |
| `:TMessagesProj:compileDebugKotlin` | **0 错误**（compile90） |
| CMake 配置（arm64-v8a） | 通过：flac 静态库、exoplayer JNI（ffmpeg/flac/opus）、NativeLoader、tgnet 认证密钥均已纳入 |
| 原生库完整编译 | 本沙箱为 aarch64，NDK 的 clang 为 x86_64，需 qemu 指令模拟，实测约 1 个目标文件/分钟，无法在合理时间内完成；APK 级验证需在 x86_64 Linux 主机执行 `./gradlew :TMessagesProj_App:assembleDebug` |
| 资源链接 | assets 已补齐 4012 个黄昏文件（emoji 3609 个、字体 20 个、宠物 zip、词库、codelng、id_date、黄昏 HTML/JSON、主题等），res 无缺失 |

## 三、逐功能核对

核对方法：以黄昏 `dev` 为基准逐行比对。57 个 hook 辅助类的 **1145 处调用行**全部保留；`NekoConfig` 的 **1002 处直接引用行**逐一比对，仅剩 1 处为引擎限制（见第五节）；128 个配置项全部有代码引用，设置页 14 个子页面类全部存在。

### 3.1 设置入口与页面

| 功能 | 入口/实现 | 核对结果 |
|---|---|---|
| 黄昏插件功能设置 | `NekoSettingsActivity`（字符串 `NekoSettings`=黄昏插件功能设置） | 存在；SettingsActivity、MainTabsActivity、ProfileActivity、LaunchActivity 四个入口均可打开 |
| 功能目录 | `HuanghunFeatureDirectoryActivity` | 存在，可跳转翻译/宠物/通话/密码/黄昏设置/通用/聊天/壁纸/实验/表情/回归等 |
| 通用设置 | `NekoGeneralSettingsActivity`（25 项配置） | 25 项均有生效代码 |
| 聊天设置 | `NekoChatSettingsActivity`（37 项配置） | 37 项均有生效代码 |
| 实验设置 | `NekoExperimentalSettingsActivity`（8 项） | 8 项均有生效代码 |
| 翻译设置 | `NekoTranslatorSettingsActivity`（4 项） | 4 项均有生效代码 |
| 壁纸 | `ThemeActivity.THEME_TYPE_HUANGHUN_WALLPAPER` | 存在 |
| 宠物 | `NekoPetActivity` + `HuanghunPetHelper` + `huanghun_default_pet.zip` | 存在，资源已补齐 |
| 回归 | `HuanghunComebackActivity` + `HuanghunComebackHelper` + `词库.txt` | 存在，资源已补齐 |
| 关注/签到/活跃 | `NekoExtensionsActivity` 的 ATTENTION/SIGN_IN/ACTIVE 分区 | 存在 |
| 视频/本地/隐私/屏蔽/清理 | `NekoExtensionsActivity` 对应分区 | 存在 |
| 密码锁 | `NekoPasscodeSettingsActivity` + `PasscodeHelper` | 存在 |
| 导出/导入/云同步 | `CloudSettingsHelper` | 存在 |
| 重置/重启/关于 | 重置设置、`AppRestartHelper`、`NekoAboutActivity` | 存在 |
| 告别账号 | `NekoPetActivity.showGoodbyeForAccount` | 存在，保留原确认流程 |

### 3.2 通话相关（黄昏定制重点）

| 功能 | 生效链路 | 核对结果 |
|---|---|---|
| 虚拟摄像头开关 | `NekoConfig.huanghunCallVirtualCameraEnabled` → `VideoCapturerDevice` 创建 `HuanghunVirtualCameraCapturer` | 已接通 |
| 视频原声 | `NekoConfig.huanghunCallVirtualVideoSound` → `HuanghunVirtualCameraAudioSource.mixInto` ← `WebRtcAudioRecord` 反射混入上行 | 已接通（官方 webrtc 模块内以反射调用，无编译耦合） |
| 虚拟摄像头控制 | `VoIPFragment` 上一个/暂停/下一个按钮 → `HuanghunVirtualCameraCapturer` | 已接通 |
| 默认前/后摄像头 | `NekoConfig.huanghunCallDefaultCamera` → `VoIPService.onStartCommand` | 本次修复恢复 |
| 呼叫前询问 | `NekoConfig.askBeforeCall` → `VoIPHelper.startCall` 确认对话框 | 本次修复恢复 |
| 距离传感器开关 | `NekoConfig.disableProximityEvents` → `VoIPService` 注册与 `onSensorChanged` | 本次修复恢复 |
| 振动开关 | `NekoConfig.disableVibration` → `VoIPService` 接通震动反馈 | 本次修复恢复 |
| 通话界面（黄昏版） | `VoIPFragment`、`GroupCallActivity`、`VoIPService` 等 | 保留黄昏版本与挂钩 |
| RTMP 直播 | 官方 13.4.4 引擎自带 RTMP（`isRtmpStream`/`rtmp_stream`），黄昏 LivePlayer 已适配官方抽象播放器 | 核心能力保留；黄昏独有的“直播结束”文字视图未移植（官方实现替代） |

### 3.3 Stories / 直播故事

| 功能 | 实现 | 核对结果 |
|---|---|---|
| 直播故事播放 | 官方 13.4.4 抽象 `LivePlayer` + `RtcLivePlayer`/`RtmpLivePlayer`，`LivePlayer.create()` 工厂 | 已适配 |
| 画中画/浮窗 | 黄昏 `LiveStoryPipOverlay` + `LivePlayer.setDisplaySink` 兼容层（RTMP 经 `RtmpStreamVideoSinks` 转 WebRTC sink） | 已接通 |
| 故事录制推流 | `StoryRecorder` 改用 `LivePlayer.create(..., outgoing=true)` | 已适配 |
| 故事 UI 定制 | 黄昏 `StoryViewer`（含 `disableVibration` 震动钩子） | 保留 |

### 3.4 账号与网络

| 功能 | 实现 | 核对结果 |
|---|---|---|
| 认证密钥 | `APP_ID=39125780`、`APP_HASH=38e3ffabfbb8b3436e2bce6a6bb94e42`（黄昏注册） | 已设置为黄昏值（原为官方 4/014b…） |
| 包名 | `com.Huanghun` | 已设置（原为 org.telegram.messenger） |
| 应用名 | 所有语言 `AppName`=黄昏 | 已设置 |
| Firebase 配置 | 黄昏 `google-services.json`（com.Huanghun） | 已替换 |
| Manifest | 黄昏版（协议制作全盘访问、定位、精确闹钟、推送服务、图标、网络安全配置等） | 已替换，并加入官方 media3 组件移除声明 |
| 默认设置/主题 | `HuanghunDefaultSettings`/`HuanghunDefaultTheme` + `huanghun_default_settings.json` | 资源已补齐 |

## 四、官方 13.4.4 专有代码的处理

官方 13.4.4 新增/重写、与黄昏树冲突的文件共 218 个 Java 文件（如 `GalleryAlbums`、`FeedAdCell`、`GlassPillMenuHost`、`AudioRecorderV2Controller` 等）不参与编译，但完整归档在 `TMessagesProj/src/main/java_official_legacy/`，未丢失源码。官方原有的 13.4.4 新特性（媒体3、Dictation、glass/blur3 等）在黄昏界面中部分不可用，属于两套代码合并的取舍。

## 五、已知限制

1. **自定义语音码率**（`customAudioBitrate`）在黄昏中通过旧 libtgvoip 的 `makeGroupNativeInstance` 传入；官方 13.4.4 的 tgcalls 未暴露码率接口，该项在新引擎下无法生效（设置页仍保留，属引擎限制）。
2. **原生库/APK 构建**：本沙箱无法在合理时间内完成 qemu 模拟的 NDK 编译，需在 x86_64 主机验证 `assembleDebug`；Java/Kotlin 层已 0 错误。
3. 少数黄昏仅用于旧引擎/旧界面的配置项（如 `useCustomEmoji`、`sortBy*`、`showIdAndDc` 等）在黄昏 dev 中本就只在设置页出现或由 `NaConfig` 等其他机制驱动，移植后行为与黄昏一致。

## 六、构建方式

```bash
git clone --recursive https://github.com/vhj-214/Huanghun-TG-Official.git
cd Huanghun-TG-Official
git checkout huanghun-port
git submodule update --init --recursive   # 首次需完整拉取全部子模块
./gradlew :TMessagesProj_App:assembleDebug
```

要求：JDK 21+、Android SDK/NDK 27.2.12479018、x86_64 Linux（或 macOS/Windows）。项目依赖 `translator-1.6.1-api.jar` 含 Java 21 classfile（major version 65），JDK 17 编译器无法读取。

附录：[配置项与生效文件对照表](PORT_CFG_TABLE.md)（128 项）
