# Android SDK 集成指南

[Kotlin 快速开始](../README.md) · [Java 快速开始](../README.java.md) · [切换身份与等待就绪](./identity-adoption.md)

## 安装和客户端生命周期

支持 Android API 21 及以上，使用 Java 11 字节码。本地开发时使用 `build/test-repository/` 或 `tools/acceptance.py` 输出的独立 Maven 仓库。将下方路径改为实际位置，仓库和依赖分别配在对应的 Gradle 配置中。

```kotlin
repositories { maven { url = uri("/absolute/path/to/acceptance/repository") }; google(); mavenCentral() }
dependencies { implementation("co.featbit:featbit-client-android:0.3.0") }
```

保留合并清单中的 AndroidX Startup 进程生命周期初始化器。`INTERNET` 和 `ACCESS_NETWORK_STATE` 为普通清单权限。无需前台服务、唤醒锁或电池优化豁免。

应用层持有一个客户端，旋转屏幕或读取开关时复用。创建和远端就绪分两个阶段。先检查 `Outcome.isSuccess` 再取值。监听回调在主线程执行，请快速返回。Kotlin 取消协程等待会移除等待关系，底层工作继续。

**Java 示例**使用 `co.featbit.android.api` 包下的类型。

```java
User user = User.builder("example-user").name("示例用户").build().getValue();
Outcome<ClientOptions> options = ClientOptions.builder().user(user).sdkKey("CLIENT_SDK_KEY")
    .streamingUrl("wss://evaluation.example.com")
    .eventsUrl("https://events.example.com").build();
if (!options.isSuccess()) throw new IllegalArgumentException("SDK 配置无效");
ClientFactory.getDefault().create(applicationContext, options.getValue()).observe(created -> {
    if (!created.isSuccess()) return; // 检查 created.getCode()
    FeatBitClient client = created.getValue(); // 在应用层保存该实例
    client.awaitReady(5000).observe(ready -> {
        boolean enabled = client.boolVariation("new-checkout", false);
        // 超时只会结束本次等待，后续同步仍可能成功。
    });
});
```

**Kotlin 示例**在应用级协程内执行。

```kotlin
val user = User.builder("example-user").name("示例用户").build().value!!
val options = ClientOptions.builder().user(user).sdkKey("CLIENT_SDK_KEY")
    .streamingUrl("wss://evaluation.example.com")
    .eventsUrl("https://events.example.com").build()
check(options.isSuccess)
val adapters = ClientAdapters.getDefault() // co.featbit.android.kotlin
val created = adapters.await(ClientFactory.getDefault().create(applicationContext, options.value!!), 6000)
check(created.isSuccess)
val client = created.value!!
val ready = adapters.await(client.awaitReady(5000), 6000)
val enabled = client.boolVariation("new-checkout", false)
```

示例密钥和域名均为占位值。移动端只使用客户端密钥。用户定向、分群和实验分配由服务端计算。读取开关、查询状态和版本时均不需要磁盘或网络访问。

<a id="reads-status-and-subscriptions"></a>
## 读取、状态与订阅

- 详情方法会给出 `MATCH`、`CLIENT_NOT_READY`、`FLAG_NOT_FOUND`、`WRONG_TYPE` 或 `ERROR`。通用 `variation` 按声明的类型返回不可变的 `FbValue`。布尔、数字、字符串和 JSON 方法要求声明匹配。
- JSON 解析保留 JSON 的空值。`jsonTextVariation` 返回原文，不校验语法。数值使用有限的 Double，不能保证完整保留 Long 精度。
- 类型或解析失败时返回原始默认值和 `WRONG_TYPE`。符合条件的远端读取仍可能记录分配到的变体事件，事件协议不包含本地错误原因。
- 单个开关的 `insightsEnabled=false` 会抑制其评估事件，读取和自定义事件不受影响。旧服务端缺少该字段时默认允许，仍受全局事件设置限制。自定义数据源可用 `FlagRecord.Builder.insightsEnabled(false)`。
- `allVariations()` 获取不可变快照且不收集评估事件。以下片段展示订阅和清理顺序，接入时检查每次注册结果。

```java
String version = client.getVersion(); // 未创建客户端时可以调用 SdkInfo.getVersion()
ConnectionInformation state = client.getConnectionInformation();
Registration status = client.subscribeStatus(next -> renderStatus(next)).getValue();
ChangeSubscription changes = client.subscribeFlag("new-checkout", change -> renderFlag()).getValue();
// 用 changes.getInitialValues() 渲染，避免先读再注册时漏掉更新。
changes.getRegistration().close();
status.close();
```

```kotlin
val version = client.getVersion()
val state = client.getConnectionInformation()
val statusJob = scope.launch { adapters.status(client).collect { renderStatus(it) } }
// 界面停止观察时取消任务，同时移除订阅。
statusJob.cancel()
```

`configuredMode` 代表配置的模式，`effectiveMode` 包括回退和后台切换后的实际模式。多个暂停原因可能并存。本地缓存、预置值和 TestData 只能提供本地可用性。成功与失败时间可为空，按当前用户记录，切换时重置。恢复探测错误 `candidateFailure` 与当前轮询错误分开。事件错误不改变同步状态。状态流可能合并中间状态，关闭后可以查询的历史状态不能作为服务健康检查。

<a id="identity-local-storage-and-mode-changes"></a>
## 身份、本地存储与在线模式

下列代码分别演示切换身份、离线和恢复在线。实际接入应等待前一项完成再发起下一项，尤其是 Java 回调示例。

```java
client.identify(User.builder("signed-in-user").name("已登录用户").build().getValue(), 5000)
    .observe(result -> handleIdentityResult(result));
client.setOffline(5000).observe(result -> handleModeResult(result));
boolean offline = client.isOffline();
client.setOnline(5000).observe(result -> handleModeResult(result));
```

```kotlin
val changed = adapters.await(client.identify(nextUser, 5000), 6000)
val offline = adapters.await(client.setOffline(5000), 6000)
val online = adapters.await(client.setOnline(5000), 6000)
val synchronized = adapters.await(client.awaitReady(5000), 6000)
```

离线创建可以不提供地址或密钥，但配置不足时无法切回在线，也不会发起请求。恢复在线后仍需等待远端确认。离线期间不采集新事件，之前入队的事件在容量范围内保留。旧响应不能改变新用户数据。网络和前后台仍会独立暂停同步。终止性错误要通过新建客户端重试。

### 地址与网络

推送使用 `ws` 或 `wss`，轮询与事件使用 `http` 或 `https`。协议名大小写不影响校验和缓存，路径大小写和转义保留。地址必须有主机，不能包含用户凭据、查询参数或片段。离线创建会将在线地址检查推迟到切换在线时。

<a id="android-cleartext-connections"></a>
### Android 明文网络设置

优先使用 HTTPS 和 WSS。SDK 在 Debug 和 Release 均接受合法的 HTTP 与 WS 地址，是否放行由宿主应用的 Android 网络安全策略决定。仅本地调试需要明文时，如果使用 `android:networkSecurityConfig`，请只为需要的测试主机放行。无单独网络安全配置的调试应用可在调试清单的 `<application>` 上设置 `android:usesCleartextTraffic="true"`。SDK AAR 不会改写宿主策略。示例允许明文联调，HTTPS 和 WSS 仍验证证书。

模拟器的 `localhost` 指向模拟器自身。要访问开发机，请用 `10.0.2.2`，或执行 `adb reverse tcp:5100 tcp:5100` 后访问 `localhost:5100`。真机需使用可达的主机地址或端口转发。

### 匿名身份和缓存

- 显式启用 `anonymousEnabled(true)` 后，传入的用户优先。没有指定用户时使用随机生成并保存的匿名标识。登录用 `identify(user, timeout)`，退出登录用 `identifyAnonymous(timeout)`，主动轮换标识用 `resetAnonymousIdentity(timeout)`。SDK 不会用硬件生成身份或自行关联账号。
- 缓存和匿名文件保存在 `noBackupFilesDir` 下，普通系统备份不包含这些文件。SDK 没有加密这些文件。缓存按完整用户上下文和环境匹配。默认每个命名空间保留 5 个上下文，优先淘汰最久未使用的历史项。历史快照 7 天未选用或更新后过期，不影响当前正在读取的快照。
- 启动和切换用户时，有效缓存优先于 `bootstrap`，包括空快照和包含归档标记的快照。关闭 `cacheEnabled` 后，内存仍按相同保留策略为每个客户端维护用户快照。`clearCache` 可选择 `CURRENT_CONTEXT` 或 `NAMESPACE`，保留当前评估数据和匿名身份，后续同步可能重新填充缓存。
- `maxCachedUsers(5)`、`userCacheTtlMillis(604800000L)` 和 `fullSyncIntervalMillis(86400000L)` 都需正值。内置同步在启动、切换用户和每个全量刷新周期请求完整数据，周期有 ±10% 浮动。归档记录只保留键和版本标记，恢复时需要有效的新记录。缓存格式 v3 可在访问时读取并压缩 v1/v2 快照。旧 SDK 读取 v3 会按未命中处理。

### 自动属性

显式开启 `automaticAttributes(true)` 后，SDK 会添加 `featbit.sdk.` 前缀的字符串字段。应用不能再自定义相同前缀的键。

| 字段后缀 | 值 |
| --- | --- |
| `applicationId` | Android 包名 |
| `applicationVersion` | 应用 `versionName`，有值时添加 |
| `osName` | `Android` |
| `osVersion` | `Build.VERSION.RELEASE` |
| `deviceManufacturer` | `Build.MANUFACTURER` |
| `deviceModel` | `Build.MODEL` |
| `version` | SDK 版本 |

缺失或空值会省略。切换身份时重新获取，仅回到前台不会重新获取。旧事件保留原属性，缓存匹配包含实际属性。关闭后不采集这些信息。

## 请求头、隐私与事件

Java 和 Kotlin 提供相同的构建方法。以下请求头仅作演示。

```java
builder.synchronizationHeader("X-Gateway-Key", "fictional-sync-value")
    .eventHeader("X-Gateway-Key", "fictional-event-value")
    .privateAttribute("email").privateAttribute("featbit.sdk.deviceModel");
```

```kotlin
builder.synchronizationHeader("X-Gateway-Key", "fictional-sync-value")
    .eventHeader("X-Gateway-Key", "fictional-event-value")
    .allAttributesPrivate(true)
```

请求头在客户端生命周期内固定，同步和事件分别配置。名称按大小写不敏感去重，拒绝非法字符与协议保留名，包括 `Authorization`、`Host`、`Content-Type`、`Content-Length`、`Connection`、`Upgrade`、`User-Agent`、`X-User-Agent`、`Transfer-Encoding`、`Accept-Encoding` 和 `Sec-WebSocket-*`。所有重定向均不跟随。自定义源无法配置内置同步头和地址，可以单独配置事件头。没有额外的封装元数据接口。

属性过滤默认关闭，按名称精确匹配，在事件保存与去重前生效，也适用于自动属性。用户键、名称、变体和指标仍会保留。同步和缓存继续使用完整属性。已入库的属性不会由此删除，后续用户资料更新与同步也可能重新带入属性。服务端需要能处理过滤后为空的属性集合。

在线默认采集事件并要求 `eventsUrl`。创建时设置 `disableEvents(true)` 将关闭事件构造、队列、投递和周期重试。`track` 返回抑制结果，`flush` 返回 `DISABLED`。开关同步、用户切换、缓存和订阅继续工作，日志和离线设置相互独立。

| 方法 | 需要检查的结果 |
| --- | --- |
| `track("checkout")` 或 `track("purchase", 12.5)` | 先看操作是否成功，再看入队、合并或抑制。同组相同事件保留第一次的时间。进程终止会丢失内存事件 |
| `flush()` | 覆盖调用时已接收且尚未处理完的事件。成功时区分 `ALL_DELIVERED`、`EMPTY` 和 `PROCESSED_WITH_LOSS`，另外处理延迟、禁用、超时及终止性错误。等待超时后投递仍可能继续，重试也可能重复投递 |
| `close()` | 限时尝试最终投递，检查 `undeliveredEvents` 和 `cleanupComplete`。关闭后仍可读取现有数据，不再接纳新工作 |

## 默认配置与生命周期

| 设置 | 默认值与范围 |
| --- | --- |
| 同步模式、离线 | WebSocket 推送、关闭 |
| 轮询回退、后台轮询 | 均关闭 |
| 匿名身份、自动属性 | 均关闭 |
| 事件采集、私有属性 | 启用采集、不做属性过滤 |
| 缓存、切换时发送 | 开启缓存、关闭切换时发送 |
| 启动等待、请求超时、关闭超时 | 5 秒、10 秒、5 秒，最短 1 毫秒 |
| 前台轮询、定时发送 | 均为 30 秒，最短 1 秒 |
| 后台轮询 | 15 分钟，最短 15 分钟 |
| 开关请求宽限期 | 默认 0，最小 0 |
| `eventCapacity` | 默认 10,000，范围 1 到 100,000 |
| `logLevel` | `WARN` |

时长未设置固定上限。事件编码预算 8 MiB，最多 256 组，每批最多 50 条且不超过 256 KiB。每次只发送一个物理请求，最多尝试三次，事件最长保留 24 小时。

后台轮询要求轮询地址且受系统执行和网络条件限制。前台恢复原本的轮询、推送或保留的回退模式。宽限期仅覆盖已经派发的开关任务。启用切换时发送后，其独立上限为 2 秒。系统 Doze 状态会暂停执行，错过的定时任务不补跑。即使开启后台轮询，常规事件发送在后台仍会暂停。详见[平台策略](./phase-6.md)。

## 测试数据与自定义数据源

示例用到的 `TestData` 和 `TestDataFactory` 位于 `co.featbit.android.testing` 包，Java 示例还需要导入 `java.util.Collections`。

```java
TestData data = TestDataFactory.getDefault().create(Collections.singletonList(
    BootstrapFlag.create("new-checkout", "true", ValueType.BOOLEAN).getValue())).getValue();
ClientOptions local = data.clientOptions(user).getValue();
// 按上例用 ClientFactory 创建客户端，再订阅并修改数据。
data.update(BootstrapFlag.create("new-checkout", "false", ValueType.BOOLEAN).getValue());
data.remove("new-checkout"); // 读取会返回默认值，再次更新可恢复。
```

```kotlin
val data = TestDataFactory.getDefault().create(listOf(
    BootstrapFlag.create("new-checkout", "true", ValueType.BOOLEAN).value!!)).value!!
val local = data.clientOptions(user).value!!
// 按上例创建客户端。暂停期间请注意 SAVED_FOR_NEXT_START 结果。
val removed = adapters.await(data.remove("new-checkout"), 2000)
```

TestData 使用独立的本地就绪机制，不连接真实服务、不采集分析事件、不使用正式缓存，也不模拟服务端定向或实验。一个实例同一时间只绑定一个客户端，关闭后可以复用。取消页面订阅和关闭客户端是两个动作。普通客户端可以主动离线，TestData 则是独立的本地数据源。

自定义实现可参考 [Java LocalFactory](../consumer-tests/java/src/main/java/co/featbit/consumer/java/ModelSmoke.java) 和 [Kotlin LocalFactory](../consumer-tests/kotlin/src/main/kotlin/co/featbit/consumer/kotlin/ModelSmoke.kt)。通过 `source(factory)` 实现公共数据源协议，处理启停、会话隔离、全量和增量提交、错误与资源释放。身份切换、暂停、关闭后，旧会话不能继续写入。LOCAL 数据源不能确认远端就绪，REMOTE 缓存需要 SDK 密钥以及区分部署、来源与格式的 `cacheDiscriminator`。内置回退机制不适用，也不支持替换公共存储和平台。

`sink.submit(update)` 在调用线程同步准备并提交，返回已经完成的 `Operation<SourceUpdateResult>`。外层成功时仍要看 `SourceUpdateResult.code`，区分 `COMMITTED`、`INVALID`、`INACTIVE` 和 `CLOSED`。当前实现不会返回 `BACKPRESSURED` 或 `SUPERSEDED`，也没有提交队列。

非重叠调用按调用顺序执行，并发调用按实际提交顺序生效。如有顺序要求，应串行提交，在主线程之外处理大型快照。等待超时无法中断同步提交。完成回调在主线程异步执行，受注册容量限制。注册失败或解除监听均不会撤销提交，仍可查询结果。

## 诊断日志

设置 `logLevel(LogLevel.NONE)` 可静默日志。Java 可用 `logger((level, diagnostic) -> ...)`，Kotlin 可用 `logger { level, diagnostic -> ... }`。默认没有安装日志接收器。日志只包含 SDK 定义的诊断码和安全字段，避免记录外部异常消息、带令牌的地址、凭据和原始用户信息。

相同诊断码每 60 秒最多记录一次，保留 128 个码。事件丢失统计独立于日志限频。关闭日志仍可取得错误结果，不应由日志为空推断发送成功。自定义接收器需要快速返回。详见[验证范围与限制](./phase-7.md)。
