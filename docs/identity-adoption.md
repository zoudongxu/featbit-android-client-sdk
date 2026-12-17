# 切换用户与等待开关就绪

切换账号时，SDK 先切换身份，再为新用户准备开关数据。应用可以一次等待两步完成，也可以分开等待，在身份切换成功后先更新用户名，再显示开关同步状态。

自 2026 年 10 月 6 日起，`FeatBitClient` 直接提供两个单独切换身份的方法，无需额外类型转换。自定义实现也需实现这两个方法。

| API | 成功表示 | SDK 操作超时的含义 |
| --- | --- | --- |
| `identify(user, timeout)` | 已切换用户并满足就绪条件 | 可能已切换，不自动撤销 |
| `identifyAnonymous(timeout)` | 已切换到持久化的匿名用户并满足就绪条件 | 可能仍在准备身份，也可能在等待开关 |
| `identifyContext(user, timeout)` | 已切换用户 | 本次请求未切换身份，之后也不会生效 |
| `identifyAnonymousContext(timeout)` | 已切换到持久化的匿名用户 | 同上 |

四个方法都在 SDK 工作线程准备身份，超时包括排队和准备时间。`identify` 和 `identifyAnonymous` 还要在同一个截止时间前等到开关就绪。方法返回操作对象时，操作可能已完成，也可能仍在执行。立即读取可能得到旧用户的值，请先检查结果。

只切换身份的方法成功后会保留成功结果和 `IdentityReceipt`，即使通知到达时已超过截止时间。回执只证明该客户端曾完成那次切换，不能证明用户现在仍然有效。离线或数据源已终止时，身份也可能切换成功，后续的 `awaitReady` 仍可能失败。

新身份请求会取代尚未完成的准备工作。关闭客户端或身份操作超时后，迟到的准备回调不能再切换用户。被取代的匿名身份准备仍可能生成并保存匿名标识，但不会重置已有标识。

## Kotlin 接入

在协程中执行，避免其他组件同时发起切换。

```kotlin
val adapters = ClientAdapters.getDefault()
val operation = client.identifyContext(userB, 5_000L)
val adopted = adapters.await(operation, 6_000L)
if (adopted.isSuccess) {
    val ready = adapters.await(client.awaitReady(10_000L), 11_000L)
    if (ready.isSuccess) {
        val enabled = client.boolVariation("new-checkout", false)
    }
}
```

切换到匿名用户时先配置 `anonymousEnabled(true)`，把首次调用换成 `client.identifyAnonymousContext(5_000L)`。外层协程等待有独立的截止时间。外层等待超时后，应检查原始 `operation.getResult()` 最终结果，取消等待或移除监听都不能取消实际切换。加长外层等待也不能保证回调已执行。

## Java 接入

```java
Operation<IdentityReceipt> operation = client.identifyContext(userB, 5000L);
Outcome<Registration> observation = operation.observe(adopted -> {
    if (!adopted.isSuccess()) return;
    Outcome<Registration> readinessObservation = client.awaitReady(10000L).observe(ready -> {
        if (!ready.isSuccess()) return;
        boolean enabled = client.boolVariation("new-checkout", false);
    });
    // 检查 readinessObservation 是否注册成功，实际就绪结果由上方回调返回。
});
// 检查 observation 注册结果。即使注册失败，操作也可能继续，可查询保留的结果。
```

应用应串行切换用户，或为每次请求关联独立标识。更晚的请求已经切换用户后，旧回执不能再触发读取。有同时等待身份和就绪需求的现有代码可以继续用 `identify` 或 `identifyAnonymous`。
