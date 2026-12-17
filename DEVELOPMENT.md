# FeatBit Android SDK 开发与构建

SDK 使用 Kotlin 编写，为 Java 和 Kotlin 提供公共接口。最低支持 Android API 21。应用接入请先读 [Kotlin 指南](./README.md)或 [Java 指南](./README.java.md)。

本仓库的默认开发版本为 `0.3.0`。自行构建的 AAR、Maven Central 上的同版本包以及已在设备上验证过的版本应分别记录。上游过往版本的实机与服务端验证范围见[验证历史](./docs/verification.md)。在新环境中，事件入库、用户更新和实验归因都需要独立验证。

## 构建与检查

在仓库根目录使用 JDK 17 和 Android SDK 34。Windows 可用 `.\gradlew.bat` 替换 `bash gradlew`。

```sh
bash gradlew :sdk:assembleDebug :sdk:assembleRelease :sdk:testDebugUnitTest :sdk:lintRelease :sdk:publishReleasePublicationToLocalTestRepository
python3 tools/check_api.py
bash gradlew -p consumer-tests :java:assembleRelease :java:testDebugUnitTest :kotlin:assembleRelease :kotlin:testDebugUnitTest
```

AAR 输出至 `sdk/build/outputs/aar/`，本地测试仓库位于 `build/test-repository/`，依赖坐标为 `co.featbit:featbit-client-android:0.3.0`。这些命令只写入本地。应用接入时请检查实际解析的依赖来源。

### 代码格式

根项目的 Spotless 统一检查 SDK、测试、示例、独立接入工程和 Gradle Kotlin 脚本。Kotlin 使用 ktfmt 的 Kotlin 风格，Java 使用 google-java-format 的 AOSP 风格。版本固定在 `build.gradle.kts`，编辑器设置见 `.editorconfig`。生成代码、构建产物和第三方文件不在检查范围内。

```sh
bash gradlew spotlessApply  # 按项目规范格式化源码
bash gradlew spotlessCheck  # 只检查格式，持续集成也会执行
```

### 接入与设备验证

- `python3 tools/acceptance.py` 分别验证 Java 和多个 Kotlin 编译器版本。指定 `--serial emulator-5554` 可安装并执行调试版和 R8 测试包。Kotlin 2.2.10 接入工程另需构建工具 35.0.0，SDK 本身仍使用 Kotlin 1.9.25。
- Windows 启动模拟器后，先用 `.\tools\run-live-acceptance.ps1 -CheckOnly` 检查依赖，去掉参数后运行全套测试。参阅 [Windows 验证说明](./docs/release.md#windows-full-live-and-emulator-acceptance)。
- Linux 和 macOS 先运行 `bash tools/run-live-acceptance.sh --check-only`，启动模拟器后去掉参数执行。脚本通过 Python 管理测试服务。参阅 [Linux 和 macOS 验证说明](./docs/release.md#linuxmacos-full-live-and-emulator-acceptance)。
- `consumer-tests/` 提供独立接入测试和 R8 检查。可交互的原生应用在 `samples/` 下。SDK 无需依赖 OpenFeature。

## 功能与技术资料

当前实现包含本地读取、预置值、测试与自定义数据源、用户切换、匿名身份、持久化缓存、订阅、协程适配及限时关闭。在线模式支持推送、轮询、自动重连、按需回退和后台轮询。分析事件支持属性过滤、容量限制、重试、主动发送和关闭前发送。启用在线分析需要配置 `eventsUrl`。

| 内容 | 资料 |
| --- | --- |
| 开发计划与架构 | [实现计划](./plan.md) · [架构说明](./architecture.md) · [集成指南](./docs/integration.md) |
| 构建与本地运行 | [第一阶段的决策与构建](./docs/phase-1.md) · [第二阶段的本地运行](./docs/phase-2.md) |
| 身份与同步 | [第三阶段的缓存与身份](./docs/phase-3.md) · [第四阶段的在线同步](./docs/phase-4.md) |
| 事件与设备 | [第五阶段的事件、隐私和关闭](./docs/phase-5.md) · [第六阶段的生命周期和后台策略](./docs/phase-6.md) |
| 验收与发布 | [第七阶段的验证证据](./docs/phase-7.md) · [发布准备与工具链](./docs/release.md) · [规范覆盖情况](./docs/conformance.md) |
| 手动操作 | [Android Studio 和模拟器验证](./docs/manual-verification.md) · [开发交接与进度](./docs/handoff.md) |
