# FeatBit Android 客户端（Java）

[Kotlin 接入](./README.md) · [Java 接入](./README.java.md) · [运行示例](./samples/implementation-guide.md) · [集成与排错](./docs/integration.md)

适用于 Android API 21 及以上的应用。SDK 使用 Kotlin 编写，提供兼容 Java 的接口，字节码目标为 Java 11。

用新版结账页做灰度发布时，在 [FeatBit](https://github.com/featbit/featbit) 后台设置分流比例。服务端按用户和规则计算开关值，应用从本地读取结果。`true` 和 `false` 分别展示什么，由应用代码决定。用户付款成功时，再上报一次购买事件。

## 安装

### 使用本仓库构建的版本

准备 JDK 17 和 Android SDK 34。克隆 [本仓库](https://github.com/zoudongxu/featbit-android-client-sdk) 后，运行下面的命令，将 SDK 写入本机的 `build/test-repository/`。Windows 使用 `.\gradlew.bat` 替换 `bash gradlew`。

```sh
# 在 SDK 仓库根目录执行。
bash gradlew :sdk:publishReleasePublicationToLocalTestRepository
```

把下面的路径换成实际绝对路径，合并到应用项目的 `settings.gradle.kts`。本地版本与上游版本使用相同的依赖坐标，优先配置本地仓库，交接时一并提供完整的 Maven 仓库目录。

```kotlin
dependencyResolutionManagement {
    repositories {
        maven { url = uri("/absolute/path/to/featbit-android-client-sdk/build/test-repository") }
        google()
        mavenCentral()
    }
}
```

在应用模块的 `build.gradle.kts` 中添加依赖。

```kotlin
dependencies {
    implementation("co.featbit:featbit-client-android:0.3.0")
}
```

<details>
<summary>直接使用 Maven Central 上的官方版本</summary>

在应用的 `settings.gradle.kts` 中启用 Maven Central。

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

在应用模块的 `build.gradle.kts` 添加以下依赖。这种方式获取的是上游发布的包。本仓库后续的自定义改动需要单独构建。

```kotlin
dependencies {
    implementation("co.featbit:featbit-client-android:0.3.0")
}
```

</details>

从旧版升级时，可参考 [0.2.0 发布说明与迁移指南](./docs/release-notes-0.2.0.md)。

## 快速接入

1. 在对应项目与环境中取得[客户端密钥](https://docs.featbit.co/sdk/faq#how-to-get-the-environment-secret)和 [SDK 服务地址](https://docs.featbit.co/sdk/faq#how-to-get-the-sdk-urls)。服务端密钥不能放入应用。以下域名和密钥均为占位值。
2. 在后台创建布尔开关 `new-checkout`。用稳定的用户标识替换 `a-unique-key-of-user`。如果按安装分流，就使用首次生成后持久化的安装标识，避免每次打开页面重新随机分组。
3. 在应用层为当前用户保留一个客户端，页面读取时直接复用。下面用 HTTP 轮询同步开关，无需额外的 WebSocket 连接。启用事件收集时还需配置 `eventsUrl`。

```java
import android.content.Context;
import android.util.Log;
import co.featbit.android.api.ClientFactory;
import co.featbit.android.api.ClientOptions;
import co.featbit.android.api.FeatBitClient;
import co.featbit.android.api.Outcome;
import co.featbit.android.api.Registration;
import co.featbit.android.api.SyncMode;
import co.featbit.android.api.User;

// 在应用层持有一个 FeatureFlags 实例。
public final class FeatureFlags {
    private FeatBitClient client;

    // 在应用初始化时调用一次。
    public void start(Context context) {
        Outcome<User> user = User.builder("a-unique-key-of-user").name("Bob").build();
        if (!user.isSuccess()) {
            Log.e("FeatBit", "用户信息无效，错误码 " + user.getCode());
            return;
        }

        Outcome<ClientOptions> options = ClientOptions.builder()
                .sdkKey("your_client_sdk_key")
                .mode(SyncMode.POLLING)
                .pollingUrl("https://evaluation.example.com")
                .pollingIntervalMillis(30_000)
                .eventsUrl("https://events.example.com")
                .user(user.getValue())
                .build();
        if (!options.isSuccess()) {
            Log.e("FeatBit", "配置无效，错误码 " + options.getCode());
            return;
        }

        Outcome<Registration> creationObserver = ClientFactory.getDefault()
                .create(context.getApplicationContext(), options.getValue())
                .observe(created -> {
                    if (!created.isSuccess()) {
                        Log.e("FeatBit", "创建客户端失败，错误码 " + created.getCode());
                        return;
                    }
                    client = created.getValue();

                    Outcome<Registration> readyObserver = client.awaitReady(5_000)
                            .observe(ready -> {
                                if (!ready.isSuccess()) {
                                    Log.w("FeatBit", "等待就绪结束，状态码 " + ready.getCode());
                                    // 等待超时后仍会继续同步。
                                }
                                boolean enabled = client.boolVariation("new-checkout", false);
                                // 根据 enabled 显示新版或旧版结账页。
                            });
                    if (!readyObserver.isSuccess()) {
                        Log.e("FeatBit", "注册就绪回调失败，错误码 " + readyObserver.getCode());
                    }
                });
        if (!creationObserver.isSuccess()) {
            Log.e("FeatBit", "注册创建回调失败，错误码 " + creationObserver.getCode());
        }
    }
}
```

在应用层创建一个 `FeatureFlags` 实例并调用一次 `start(context)`。构建器直接返回 `Outcome<T>`，先检查 `isSuccess()`，再取 `getValue()`。异步方法返回 `Operation<T>`。

`observe(...)` 有两个结果。返回值说明回调是否注册成功，回调参数才是这次操作的结果。关闭 `Registration` 只会移除回调。操作尚未完成时 `getResult()` 返回 `null`，请勿在主线程循环等待。

下文片段分别放入应用方法，假设已有 `FeatBitClient client` 和校验通过的 `User user`，并已导入 `co.featbit.android.api.*`。

创建成功表示可以操作客户端。在线模式下，`awaitReady(5_000)` 最多等待 5 秒确认远端数据。超时只结束本次等待，之后仍可能同步成功。首次打开、断网或开关缺失时，应用要能使用传入的默认值。

## 选择同步方式

| 方式 | 适用场景 | 配置 |
| --- | --- | --- |
| HTTP 轮询 | 允许开关稍后生效，或希望避免额外长连接 | `SyncMode.POLLING` 和 `pollingUrl`，前台默认 30 秒，最短 1 秒 |
| WebSocket 推送 | 希望尽快收到更新 | 默认模式，提供 `streamingUrl` |
| 推送失败时转轮询 | 需要兼顾时效及网络兼容性 | 同时提供两个地址并开启 `pollingFallback(true)` |

### HTTP 轮询

```java
Outcome<ClientOptions> options = ClientOptions.builder()
        .sdkKey("your_client_sdk_key")
        .mode(SyncMode.POLLING)
        .pollingUrl("https://evaluation.example.com")
        .pollingIntervalMillis(30_000)
        .eventsUrl("https://events.example.com")
        .user(user)
        .build();
```

### WebSocket 推送

```java
Outcome<ClientOptions> options = ClientOptions.builder()
        .sdkKey("your_client_sdk_key")
        .streamingUrl("wss://evaluation.example.com")
        .eventsUrl("https://events.example.com")
        .user(user)
        .build();
```

### 推送失败时转轮询

默认关闭。启用后，推送失败时可切换到轮询，恢复后可切回推送。使用 `client.getConnectionInformation()` 查看配置模式和当前实际模式。

```java
Outcome<ClientOptions> options = ClientOptions.builder()
        .sdkKey("your_client_sdk_key")
        .streamingUrl("wss://evaluation.example.com")
        .pollingUrl("https://evaluation.example.com")
        .pollingFallback(true)
        .eventsUrl("https://events.example.com")
        .user(user)
        .build();
```

本地联调时，模拟器地址和明文网络限制见 [Android 网络设置](./docs/integration.md#android-cleartext-connections)。

## 用户与分流

用户的 `key` 和 `name` 都不能为空。可增加国家、平台或版本等属性，供后台规则判断。涉及新版功能时，先让应用包含新功能，再通过规则限制支持的版本。

```java
Outcome<AttributeValue> country = AttributeValue.text("FR");
if (!country.isSuccess()) {
    throw new IllegalArgumentException("国家属性无效，错误码 " + country.getCode());
}
Outcome<User> result = User.builder("unique-key-for-bob")
        .name("Bob")
        .attribute("country", country.getValue())
        .build();
if (!result.isSuccess()) {
    throw new IllegalArgumentException("用户信息无效，错误码 " + result.getCode());
}
User user = result.getValue();
```

自定义属性默认可进入分析事件。可在选项中用 `privateAttribute("country")` 或 `allAttributesPrivate(true)` 过滤事件属性。该设置仍允许属性参与同步请求和本地缓存。请只传需要的字段。

### 登录或切换账号

调用 `identify` 传入新用户的完整信息和属性。旧用户的同步响应无法覆盖新用户数据。需要匿名身份时，可显式设置 `anonymousEnabled(true)`。退出登录与重置身份的区别见[身份管理](./docs/integration.md#identity-local-storage-and-mode-changes)。

```java
Outcome<User> nextUser = User.builder("another-unique-key-of-user").name("Alice").build();
if (!nextUser.isSuccess()) {
    throw new IllegalArgumentException("用户信息无效，错误码 " + nextUser.getCode());
}
Outcome<Registration> observer = client.identify(nextUser.getValue(), 5_000).observe(result -> {
    if (!result.isSuccess()) {
        // 检查 result.getCode()。
    }
});
if (!observer.isSuccess()) {
    // 回调注册失败，检查 observer.getCode()。
}
```

## 读取开关

读取同步完成的值时无需网络或磁盘访问。每次读取都要提供开关键和默认值。排查为什么返回 `false` 时，用带 `Detail` 的方法查看具体原因。

```java
boolean enabled = client.boolVariation("new-checkout", false);
EvaluationDetail<Boolean> detail = client.boolVariationDetail("new-checkout", false);
String message = client.stringVariation("welcome-message", "欢迎使用");
double discount = client.numberVariation("discount", 0.0);
```

| 数据类型 | 读取值 | 查看判断详情 |
| --- | --- | --- |
| 布尔值 | `boolVariation` | `boolVariationDetail` |
| 文本 | `stringVariation` | `stringVariationDetail` |
| 数值 | `numberVariation` | `numberVariationDetail` |
| JSON 对象 | `jsonVariation` | `jsonVariationDetail` |
| JSON 文本 | `jsonTextVariation` | `jsonTextVariationDetail` |
| 通用值 `FbValue` | `variation` | `variationDetail` |

`MATCH` 表示命中，`CLIENT_NOT_READY` 表示尚未就绪，`FLAG_NOT_FOUND` 表示未找到，`WRONG_TYPE` 表示类型不符。`allVariations()` 返回全部开关快照，不采集评估事件。

### 预置初始值

应用已经有初始开关时，可以用 `bootstrap` 提前提供本地值。远端数据到达后会更新本地值。预置值可读并不代表已连接服务端。

```java
Outcome<BootstrapFlag> flag = BootstrapFlag.create("new-checkout", "true", ValueType.BOOLEAN);
if (!flag.isSuccess()) {
    throw new IllegalArgumentException("初始开关无效，错误码 " + flag.getCode());
}
Outcome<ClientOptions> options = ClientOptions.builder()
        .sdkKey("your_client_sdk_key")
        .streamingUrl("wss://evaluation.example.com")
        .eventsUrl("https://events.example.com")
        .user(user)
        .bootstrap(java.util.Collections.singletonList(flag.getValue()))
        .build();
```

## 事件上报与 A/B 测试

**只统计功能使用次数**时，在功能真正启动成功的回调里调用一次 `client.track("recording_started")`。事件名与后台指标的事件键保持一致。这一步无需为该功能专门创建开关。同一用户实际操作三次，按人数去重算一个人。SDK 在同一事件组内会合并用户信息、事件名和数值都相同的记录，三次调用可能只发出一条。精确计次应与独立业务流水核对。

**比较两种方案的转化**时，先在展示页面时读取实验绑定的开关，再在真实业务成功时上报指标。下例的两个操作发生在不同时间。

```java
boolean enabled = client.boolVariation("new-checkout", false);
// 根据 enabled 展示分配到的结账页。

// 以下代码放在支付成功回调里，每笔成功订单只调用一次。
Outcome<TrackResult> tracked = client.track("purchase", 12.5);
if (!tracked.isSuccess()) {
    // 检查 tracked.getCode()。
}
```

即使操作成功，也要检查 `TrackResult`。`ACCEPTED` 表示已入队，`DEDUPLICATED` 表示重复合并，`SUPPRESSED` 表示未采集。

`track("purchase")` 默认数值为 `1.0`，`12.5` 是一次事件携带的数值。SDK 不会自动捕获点击或浏览。事件先进入内存队列，进程退出时可能丢失。联调时可请求立即发送并检查返回结果。

```java
Outcome<Registration> observer = client.flush().observe(result -> {
    if (result.isSuccess()) {
        FlushResult delivery = result.getValue();
        // 可能为 EMPTY、ALL_DELIVERED 或 PROCESSED_WITH_LOSS。
    } else {
        // 检查 result.getCode()，例如 DISABLED、DEFERRED 或 TIMED_OUT。
    }
});
if (!observer.isSuccess()) {
    // 回调注册失败，检查 observer.getCode()。
}
```

`EMPTY` 表示没有待发送事件，`ALL_DELIVERED` 表示该批次已全部发送，`PROCESSED_WITH_LOSS` 表示发生了丢失。还需在目标环境核对实际入库和分析结果。

在线时默认采集开关评估和业务事件。创建客户端前设置 `disableEvents(true)` 可关闭收集，此时可省略事件地址，开关仍可同步和读取，`track` 被抑制，`flush` 返回 `DISABLED`。

## 等待与监听

### 等待就绪

在线客户端等待远端确认。离线和自定义本地数据源有各自的本地就绪结果。

```java
Outcome<Registration> observer = client.awaitReady(5_000).observe(ready -> {
    if (ready.isSuccess()) {
        boolean enabled = client.boolVariation("new-checkout", false);
        // 更新应用状态。
    } else {
        // 检查 ready.getCode()，例如 TIMED_OUT 或 TERMINAL_FAILURE。
    }
});
if (!observer.isSuccess()) {
    // 回调注册失败，检查 observer.getCode()。
}
```

### 监听开关变化

可以监听全部开关或指定开关。先检查注册结果，用注册时的快照渲染首屏，页面退出时注销监听。回调运行在 Android 主线程，避免阻塞。注销订阅后客户端仍可继续使用。

```java
Outcome<ChangeSubscription> allChanges = client.subscribeChanges(change -> {
    // 检查 change.getKeys() 和 change.getAllFlagsChanged()。
});
if (!allChanges.isSuccess()) {
    // 检查 allChanges.getCode()。
    return;
}
Outcome<ChangeSubscription> checkoutChanges = client.subscribeFlag("new-checkout", change -> {
    boolean enabled = client.boolVariation("new-checkout", false);
    // 刷新结账页。
});
if (!checkoutChanges.isSuccess()) {
    allChanges.getValue().getRegistration().close();
    // 检查 checkoutChanges.getCode()。
    return;
}

ChangeSubscription checkoutSubscription = checkoutChanges.getValue();
java.util.Map<String, EvaluationDetail<String>> initialValues =
        checkoutSubscription.getInitialValues();
// 先用注册订阅时取得的 initialValues 渲染页面。

// 页面停止监听时取消订阅。
checkoutSubscription.getRegistration().close();
allChanges.getValue().getRegistration().close();
```

Kotlin 也可使用 `ClientAdapters` 的 `changes`、`flagChanges` 和 `status` 数据流。

## 网络、缓存与生命周期

- 默认启用持久化缓存，按环境和完整用户信息隔离。可通过 `cacheEnabled(false)` 关闭。临时断网时保留可用值，网络恢复后自动重试可恢复的错误。
- SDK 根据应用前后台、网络状态和设备空闲状态调整同步。后台轮询需开启 `backgroundPolling(true)` 并提供轮询地址，默认及最短间隔为 15 分钟，实际执行受系统调度影响。常规事件发送在后台暂停。
- 通过 `getConnectionInformation()` 或 `subscribeStatus(...)` 区分本地有值、连接失败和生命周期暂停。详见[状态与订阅](./docs/integration.md#reads-status-and-subscriptions)。

### 主动离线

创建时设置 `offline(true)`，或调用以下方法。离线时使用内存、预置值或匹配的缓存，无匹配值时使用默认值。离线期间停止新增分析事件，已接收的事件在队列容量内保留。

```java
Outcome<Registration> observer = client.setOffline(5_000).observe(result -> {
    if (!result.isSuccess()) {
        // 检查 result.getCode()。
    }
});
if (!observer.isSuccess()) {
    // 回调注册失败，检查 observer.getCode()。
}
```

调用 `client.setOnline(5_000)` 恢复在线意图，需要有效的在线配置。需要确认远端值时，再调用 `awaitReady`。

### 诊断日志

默认级别是 `WARN`，需要设置日志接收器才会输出。可选级别是 `NONE`、`ERROR`、`WARN`、`INFO` 和 `DEBUG`。接收器应快速返回。关闭日志后仍可读取操作结果。

```java
ClientOptions.Builder builder = ClientOptions.builder()
        .logLevel(LogLevel.WARN)
        .logger((level, diagnostic) ->
                android.util.Log.d("FeatBit", level + ": " + diagnostic.getCode()));
// 调用 build() 前还需设置用户、客户端密钥和服务地址。
```

### 释放资源

应用不再使用客户端时调用 `close`，检查未发送事件和清理结果。关闭时只会在限定时间内尝试最后一次发送。屏幕旋转无需关闭应用级客户端，也不能依赖系统在进程被杀时调用关闭方法。

```java
Outcome<Registration> observer = client.close().observe(result -> {
    if (result.isSuccess()) {
        CloseResult summary = result.getValue();
        // 检查 summary.getUndeliveredEvents() 和 summary.getCleanupComplete()。
    } else {
        // 检查 result.getCode()。
    }
});
if (!observer.isSuccess()) {
    // 回调注册失败，检查 observer.getCode()。
}
```

## 示例与开发资料

- [Kotlin 示例](./samples/kotlin) 与 [Java 示例](./samples/java/README.md) 演示本地数据、真实连接、切换用户和上报事件。参阅[示例说明](./samples/README.md)和[运行步骤](./samples/implementation-guide.md)。
- [集成与配置](./docs/integration.md) · [开发与构建](./DEVELOPMENT.md) · [独立接入测试](./consumer-tests/README.md) · [上游发布检查](./docs/release.md)
- [常见问题](https://docs.featbit.co/sdk/faq) · [上游问题反馈](https://github.com/featbit/featbit-android-client-sdk/issues/new) · [MIT 许可证](./LICENSE)
