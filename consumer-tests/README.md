# Android 独立接入与设备验证

这里的 Java 和 Kotlin 工程用于检验从本地 Maven 仓库取得的 SDK AAR。要看完整应用，请打开[咖啡馆示例](../samples/README.md)。详细操作和常见问题见[手动验证指南](../docs/manual-verification.md)。

## 在 Android Studio 运行

1. 在 SDK 仓库根目录执行 `bash gradlew :sdk:publishReleasePublicationToLocalTestRepository`。Windows 使用 `.\gradlew.bat :sdk:publishReleasePublicationToLocalTestRepository`。
2. 把 `consumer-tests` 作为独立项目打开，Gradle JDK 选择 17，等待同步结束。
3. 启动 API 21 或以上的模拟器，或连接已开启 USB 调试的设备。
4. 选择 `java` 或 `kotlin` 模块、`debug` 变体和目标设备并运行。若没有运行配置，创建对应模块的 Android App 配置，启动方式选择默认 Activity。
5. 页面先运行 `ModelSmoke.verify()`，再异步运行 `RuntimeSmoke.verify()`，显示 `PASS` 或 `FAIL`。重试后会更新检查数量和完成时间。在 Logcat 中按 `FeatBitConsumer` 筛选结果和失败堆栈。两种语言需分别运行。

默认页面使用本地 TestData 和自定义客户端，不连接 SDK 传输服务。检查模型、开关读取、用户切换、离线与上线、订阅和关闭。Kotlin 另测挂起函数与 Flow，并记录 5,000 条数据的转换和堆内存情况。JVM 测试覆盖模型和未激活时的数据变更。设备运行时检查要求实际启动页面。

默认页面通过只说明上述本地行为通过。网络、事件投递和完整协议符合性需要单独验证。当前 AAR 在本地测试时也安装真实的生命周期、网络和空闲状态观察器。

## 多版本与 R8 验证

从根目录执行 `python3 tools/acceptance.py --serial emulator-5554`。脚本为 Java 及 Kotlin 1.9.24、1.9.25、2.2.10 分别创建独立工程与 Gradle Wrapper，只解析本次构建的 SDK，运行 lint、Debug、R8 和 JUnit，并安装两种构建。共享的 `ReleaseContract` 验证版本、不可变状态和 StrictMode 下的同步读取。Kotlin 还会运行 `AttributeSmoke` 与平台测试。

交互工程默认使用 Kotlin 1.9.25、AGP 8.5.2 和 Gradle 8.7。Debug 包自动签名，直接构建的 Release 包开启 R8 但未签名。第七阶段脚本为生成的 Release 包使用本地测试密钥，指定 `--serial` 后在设备上运行。调试版结果不能替代 R8 实机结果，测试签名也不能用于正式发布。详见[工具链与发布命令](../docs/release.md)及[验证记录](../docs/verification.md)。

<a id="phase-3-persistence-checks"></a>
## 第三阶段 · 持久化与匿名身份

启动 Kotlin 测试应用，等待 `PHASE3_PASS`，强制停止后再启动。出现 `previousProcessData=true` 说明替换前已读到上个进程的缓存和匿名标识。

测试使用 `noBackupFilesDir` 下的独立目录和 Android 的 AtomicFile，无需网络。每次会保留一份快照供下次使用。清理缓存保留当前值和匿名标识，后续写入可能重新填充缓存。真机备份还原和原子写入各阶段的进程终止要另外验证。

<a id="phase-5-event-checks"></a>
## 第五阶段 · 事件投递

先将最新 AAR 放入本地仓库，重新构建两个接入工程。按[第四阶段说明](../docs/phase-4.md)启动测试用评估服务，安装 Debug 包后执行以下命令。

```powershell
adb reverse tcp:5189 tcp:5189
adb shell am start -S -n co.featbit.consumer.java/.SmokeActivity --ez phase5 true
adb shell am start -S -n co.featbit.consumer.kotlin/.SmokeActivity --ez phase5 true
adb logcat -d -s FeatBitConsumer:I '*:S'
```

两个模块都应输出 `PHASE5_PASS`。测试覆盖通过工厂创建客户端、就绪前上报、去重、远端评估、私有属性、主动发送、离线抑制与恢复、关闭时发送。Java 使用回调，Kotlin 使用挂起适配器。

设备页面不检查服务端存储。需通过独立的 JVM 联调导出和目标服务的领域校验器检查过滤后的请求和消息内容。测试无需连接生产数据库或消息队列。结束后用 `adb reverse --remove tcp:5189` 移除本次端口转发。

## 第六阶段 · 生命周期

用 `-Pphase6Probe=true` 构建并安装 Kotlin 测试包，在根目录运行 `python3 tools/platform_device_checks.py`。可以用 `--adb` 指定工具路径。测试接收器只用于设备验证，默认在 Debug 和 Release 中都不注册，也不包含在 SDK AAR 中。事件测试不能替代生命周期和 Doze 验证。模拟器设置及验证范围见[第六阶段说明](../docs/phase-6.md)。
