# FeatBit 咖啡馆 Java 示例

与 [Kotlin 示例](../kotlin) 共用界面设计与素材。用 Android Studio 打开 `samples/`，选择 `java` 运行配置。启动器名称为 **FeatBit Café Java**，包名为 `co.featbit.sample.java`。两款示例可以同时安装。

## 构建与运行

准备 JDK 17 和 Android SDK Platform 34，在仓库根目录执行以下命令。

```powershell
.\gradlew.bat :sdk:publishReleasePublicationToLocalTestRepository
.\samples\gradlew.bat -p samples :java:installDebug
```

在 Linux 或 macOS 上分别使用 `bash gradlew` 和 `bash samples/gradlew` 执行相同任务。应用默认进入本地演示，无需密钥。连接真实服务时，在连接页填写服务地址和客户端密钥，配置仅保存在当前进程内。

## 设计和资源

参阅[示例总览](../README.md)、[交互说明](../interaction-design.md)、[视觉规范](../DESIGN.md)和[验收场景](../setup-and-acceptance.md)。

[页面总览](../ui-overview-v2.png) · [结账方案](../ui-checkout.png) · [连接与用户](../ui-connection-users.png) · [开关编辑](../ui-flag-editing.png) · [推送转轮询](../ui-connection-fallback-proposal.png)

`build.gradle.kts` 引入 `../shared/res` 和 `../shared/assets`，复用布局、颜色、主题、文案、图标、咖啡图片、开关和用户数据。两个示例各有启动器名称。Java 模块独立调用本地 Maven 仓库中的 SDK AAR 和传递依赖，不依赖 Kotlin 示例代码或额外封装。

## 源码导航

源码位于 [src/main/java/co/featbit/sample/java/](./src/main/java/co/featbit/sample/java/)。

| 文件 | 职责 |
| --- | --- |
| `CafeApplication.java` | 管理应用级会话 |
| `SampleSession.java` | 创建与关闭客户端、处理异步结果、订阅、身份切换、测试数据、开关读取、事件上报和主动发送。随页面生命周期注册或解除观察 |
| `CafeModel.java` | 定义数据模型，校验菜单与 JSON，处理十进制定价 |
| `MainActivity.java` | 负责演示、开关、检查和详情页的导航与渲染 |
| `CafeForms.java` | 管理连接草稿、用户选择、本地编辑与确认 |
| `CafeViews.java` | 按共同的视觉规范构建原生视图 |

## 验证

```powershell
.\gradlew.bat spotlessApply
.\gradlew.bat spotlessCheck
.\samples\gradlew.bat -p samples :java:testDebugUnitTest :java:lintDebug :java:lintRelease
.\samples\gradlew.bat -p samples :java:assembleDebug :java:assembleRelease :java:assembleDebugAndroidTest
```

设备测试和受控联调命令见 [Java 运行指南](../implementation-guide.md#java-sample)。示例的 Release 构建启用 R8，使用调试密钥签名，仅供本地演示。实际验证记录和剩余限制见[验证报告](./VERIFICATION.md)。
