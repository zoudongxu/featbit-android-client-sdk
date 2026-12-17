# Android 示例的构建与接入

Kotlin 和 Java 示例共用独立的 Gradle 工程、[咖啡馆业务规则](./README.md)和[交互规范](./interaction-design.md)。两者都用原生 Android Views，通过本地 Maven 仓库使用相同的 SDK AAR，只调用公开接口。

<a id="build-and-launch-contract"></a>
## 构建与运行

工具链为 JDK 17、Android SDK 34、最低 API 21、Java 11 字节码、AGP 8.5.2、Gradle 8.7 和 Kotlin 1.9.25。可通过 `ANDROID_HOME` 或仅在本机的 `samples/local.properties` 中的 `sdk.dir` 指定 Android SDK。

以下命令适用于 Windows PowerShell，均从 SDK 仓库根目录执行。Linux 和 macOS 将 `.\gradlew.bat` 替换成 `bash gradlew`，将 `.\samples\gradlew.bat` 替换成 `bash samples/gradlew`。

1. 先在本地生成 SDK 和 Maven 元数据。

```powershell
.\gradlew.bat :sdk:publishReleasePublicationToLocalTestRepository
```

2. 构建和安装 Kotlin 示例。

```powershell
.\gradlew.bat -p samples :kotlin:assembleDebug :kotlin:assembleRelease
.\gradlew.bat -p samples :kotlin:installDebug
```

3. 或在 Android Studio 中打开 `samples/`，选择 `kotlin` 或 `java`，在模拟器或真机运行。两个示例的 Release 包均启用 R8，并使用调试密钥签名，仅用于本地演示。

默认从 `build/test-repository/` 解析 `co.featbit:featbit-client-android:0.3.0`。报缺少依赖时，先重新生成本地包。若要换版本或位置，使用 `-PsdkVersion=<版本>` 和 `-PtestRepository=<本地仓库绝对路径>`，并保证两个示例与生成的包版本一致。

## 工程与共享资源

| 路径 | 用途 |
| --- | --- |
| `samples/kotlin/` | Kotlin 应用，`SampleSession.kt` 通过挂起适配器、Flow 和公开订阅接入 SDK |
| `samples/java/` | Java 应用，`SampleSession.java` 通过 `Operation.observe` 和显式结果接入 SDK |
| `samples/shared/res/` | 共同的 XML 布局、文案、主题和图形，不引用语言特定的自定义视图 |
| `samples/shared/assets/` | 咖啡图片、开关和用户等示例数据 |

两个模块独立编译，只共用资源。启动器 **FeatBit Café Kotlin** 对应 `co.featbit.sample.kotlin`，**FeatBit Café Java** 对应 `co.featbit.sample.java`。可以同时安装，连接草稿、存储、业务选择和历史相互独立。在 Inspect 中查看实现语言和 `client.getVersion()`。

<a id="sdk-integration-details"></a>
## 接入细节

- 应用层只持有一个活动客户端。页面按生命周期添加和解除订阅，退出页面不关闭客户端。使用订阅的初始值或适配器的初始通知渲染，避免先查询再订阅时遗漏更新。
- 操作不能阻塞主线程。移除观察者或取消协程等待不会取消底层操作。检查注册失败和外层结果，发生冲突时等待现有操作结束。
- 列表用 `allVariations()` 查看快照。只有业务展示和主动点击 **Evaluate flag** 才执行对应的类型化读取。普通重绘不产生重复事件。
- 先用公开构建器校验配置。替换时解除旧订阅、关闭旧客户端、处理清理和未发送结果，再创建新实例。通过客户端代次拒绝旧回调。
- 本地修改和移除操作保存到应用内快照。返回本地演示时重建 TestData。更新和移除调用相应操作，恢复全部使用一次 `replace`，区分已提交和仅保存。真实连接初始配置不使用预置值，便于观察缓存和默认值。
- 密钥只保留在当前进程，不能写入偏好设置和保存状态。网络与系统调度交由 SDK，示例不需要额外的前台服务、唤醒锁、测试接收器或自定义同步实现。
- 数值采用与 `BigDecimal.valueOf` 一致的转换方式，按十进制和 `HALF_UP` 规则计算价格。

### 切换用户与超时

启动就绪等待 5 秒。切换用户时，身份切换和等待就绪共用 5 秒。SDK 的请求与关闭超时保留默认 10 秒和 5 秒。Kotlin 外层等待需为结果传递留出时间，例如给 5 秒操作设置 6 秒适配器等待。等待超时后仍需核实原操作结果。

1. 应用自行保存当前用户。调用 `identifyContext` 后保留旧选择，将之前的主动读取标为过期。切换期间暂停通知引起的业务刷新，阻止冲突操作。
2. 身份切换失败或超时，保留旧用户和选择面板，显示可重试错误。切换成功后更新用户和数据，使用剩余时长调用 `awaitReady`。若预算耗尽，直接显示等待就绪超时。
3. 等待就绪失败或超时后保留已切换的用户并关闭面板。不要通过开关值推断身份，也无需为切换用户重建客户端。Kotlin 使用保留结果的适配器，Java 使用主线程回调，均需隔离旧请求。

## 推送失败时转轮询

两种实现都由 `ConnectionDraft` 保存草稿，`CafeForms` 管理界面，`SampleSession.liveOptions()` 创建 SDK 选项。草稿默认关闭回退，在进程内跨页面、模式和屏幕旋转保存。按提交时的快照构建配置，规则参见[效果图](./ui-connection-fallback-proposal.png)。

| 当前选择 | 构建器参数 |
| --- | --- |
| 推送，关闭回退 | `mode(STREAMING)`、`streamingUrl(...)`、`pollingFallback(false)` |
| 推送，开启回退 | `mode(STREAMING)`、`streamingUrl(...)`、`pollingUrl(...)`、`pollingFallback(true)` |
| 直接轮询 | `mode(POLLING)`、`pollingUrl(...)`、`pollingFallback(false)`，省略推送地址 |

直接轮询时提交开启回退会收到 `fallback_requires_streaming`。只校验当前使用的地址，未激活的草稿不能阻止应用设置。本地模式忽略所有真实连接草稿。回退选择不影响用户、密钥和事件设置。

持续 30 秒的前台临时故障窗口、轮询、冷却和恢复探测都由 SDK 控制。恢复同步成功后自动回到推送，HTTP 401、403 和终止性错误不会通过回退绕开。

检查页读取活动客户端的 `ConnectionInformation`。示例未启用后台轮询，因此配置为推送、实际为轮询且恢复状态非 `NONE` 时可以识别回退。如果加入后台轮询，还需区分实际切换原因。探测失败、初始等待和远端确认各自独立。表单检查与受控故障恢复验证的范围见[验证记录](./kotlin/VERIFICATION.md)与[验收场景](./setup-and-acceptance.md)。

<a id="java-sample"></a>
## Java 示例

Java 模块不含 Kotlin 源文件或 Kotlin Android 插件，直接引入两个共享资源目录。Gson 解析示例 JSON，SDK 构建器校验提交值。`CafeModel.java` 管理业务数据，`SampleSession.java` 持有客户端，`MainActivity.java`、`CafeViews.java` 和 `CafeForms.java` 负责界面。

`Operation.observe` 在主线程通知。注册被拒绝时，先查 `getResult()`，必要时重新观察同一个操作，避免重复执行业务动作。操作完成后关闭注册。页面在 `onStart` 注册，在 `onStop` 移除。旧客户端已经排队的回调和旧的首次就绪结果都要按代次过滤。

```powershell
.\samples\gradlew.bat -p samples :java:assembleDebug :java:assembleRelease
.\samples\gradlew.bat -p samples :java:testDebugUnitTest :java:lintDebug :java:lintRelease
.\samples\gradlew.bat -p samples :java:installDebug :java:assembleDebugAndroidTest
adb install -r samples/java/build/outputs/apk/androidTest/debug/java-debug-androidTest.apk
adb shell am instrument -w co.featbit.sample.java.test/androidx.test.runner.AndroidJUnitRunner
# 联调时在另一个终端启动公共协议测试服务。
python samples/tools/protocol_fixture.py
adb shell am instrument -w -e live true co.featbit.sample.java.test/androidx.test.runner.AndroidJUnitRunner
```

参阅 [Java 源码导航](./java/README.md)和[验证记录](./java/VERIFICATION.md)。

<a id="endpoints-and-local-development"></a>
## 地址和本地联调

- `wss://evaluation.example.com`、`https://evaluation.example.com` 和 `https://events.example.com` 都是占位地址。按实际部署填入端口和路径前缀。
- 模拟器使用 `10.0.2.2` 访问开发机，`localhost` 指向模拟器自身。真机使用可达的局域网地址或域名，检查服务监听与防火墙配置。
- 推送支持 `ws://`、`wss://`，轮询和事件支持 `http://`、`https://`。示例清单允许明文联调，HTTPS 和 WSS 仍校验证书。业务应用单独配置[网络安全策略](../docs/integration.md#android-cleartext-connections)。
- 旋转屏幕保留配置，进程重启后需重新输入连接信息。两个应用的本地 SDK 缓存分别保存在各自的沙盒中。

## 验证与受控测试

使用同一个本地 SDK 分别构建并运行 Debug 和 R8 Release。按[共同验收场景](./setup-and-acceptance.md#common-scenario-matrix)核对两个示例。S25 需要在两种构建下检查可见界面，记录应用、SDK 版本、构建类型、设备与系统及证据。独立 API、编译器、AAR 和 R8 兼容性继续由 [consumer-tests](../consumer-tests/README.md) 验证。

对创建或关闭失败、容量拒绝、旧回调竞争等低概率场景使用专项测试或受控服务。核查观察者释放、单客户端复用、延迟结果隔离和应用存储独立性。普通示例包无需添加测试入口或导出的测试接收器。

```powershell
.\gradlew.bat -p samples :kotlin:testDebugUnitTest :kotlin:lintDebug :kotlin:lintRelease
.\gradlew.bat -p samples :kotlin:assembleDebug :kotlin:assembleDebugAndroidTest
# 在另一个终端启动，仅绑定开发机回环地址。
python samples/tools/protocol_fixture.py
# 确保 PATH 中有 adb，模拟器通过 10.0.2.2 连接开发机。
adb install -r samples/kotlin/build/outputs/apk/debug/kotlin-debug.apk
adb install -r samples/kotlin/build/outputs/apk/androidTest/debug/kotlin-debug-androidTest.apk
adb shell am instrument -w -e live true co.featbit.sample.kotlin.test/androidx.test.runner.AndroidJUnitRunner
```

省略 `-e live true` 可跳过依赖测试服务的用例。本地测试无需服务。测试服务只绑定回环地址，使用虚构数据验证 SDK 的实际 HTTP、WebSocket 请求和事件投递，结束后用 Ctrl+C 停止。验证真实部署还需连接对应的 FeatBit 环境。设备测试由单独安装的测试 APK 驱动，截图写入目标应用外部存储下的 `files/screenshots`。
