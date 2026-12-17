# FeatBit 咖啡馆 · Android 示例

[运行指南](./implementation-guide.md) · [后台配置与验收](./setup-and-acceptance.md) · [Kotlin 验证记录](./kotlin/VERIFICATION.md) · [Java 验证记录](./java/VERIFICATION.md)

这个原生示例用一杯咖啡演示开关如何改变页面、文案、价格和菜单。可以先在本地修改，再连接自己的 FeatBit 环境观察真实分流。订单仅做模拟，不涉及支付、购物车、账号后台或实际履约。

[Kotlin](./kotlin) 和 [Java](./java/README.md) 使用同一套设计、业务规则和验收场景，各自实现 SDK 接入。界面保持英文，下面保留对应按钮名称，便于查找。设计基于 2026 年 10 月 3 日版本。

## 第一次运行

准备 JDK 17 和 Android SDK Platform 34。应用最低支持 API 21，首次运行推荐 API 34 模拟器。

### 1. 在本机生成 SDK

在 SDK 仓库根目录执行对应系统的命令。示例默认从 `build/test-repository/` 解析 `0.3.0`。修改 SDK 后需要重新运行。

**Windows PowerShell**

```powershell
.\gradlew.bat :sdk:publishReleasePublicationToLocalTestRepository
```

**Linux 和 macOS**

```bash
bash gradlew :sdk:publishReleasePublicationToLocalTestRepository
```

### 2. 打开独立示例工程

1. 在 Android Studio 中选择 **File → Open**，打开包含独立 `settings.gradle.kts` 的 `samples/` 目录。
2. 将 Gradle JDK 设为 17，等待同步。如果依赖 `co.featbit:featbit-client-android` 无法解析，先完成上一步再同步。
3. 选择 `kotlin` 或 `java` 运行配置和 `debug` 变体，选中设备，点击 **Run**。
4. 打开 **FeatBit Café Kotlin** 或 **FeatBit Café Java**。首次进入本地演示，无需密钥或在线服务。连接真实服务前先看[环境配置](./setup-and-acceptance.md)和[网络设置](./implementation-guide.md#endpoints-and-local-development)。

也可以连接设备后从仓库根目录安装。Java 示例把 `:kotlin:installDebug` 换成 `:java:installDebug`。切换 SDK 版本或仓库位置见[构建参数](./implementation-guide.md#build-and-launch-contract)。

```powershell
# Windows PowerShell
.\samples\gradlew.bat -p samples :kotlin:installDebug
```

```bash
# Linux/macOS
bash samples/gradlew -p samples :kotlin:installDebug
```

## 在界面上试一次分流

1. **Demo（演示）** 默认展示 Alex 和紧凑版结账页。点击结账布局旁的详情图标，进入 `sample-new-checkout`。
2. **Flags（开关）** 将布尔值从 `true` 改为 `false`，返回演示页。页面应切换到经典布局，杯型和价格保持不变。点击 **Evaluate flag** 可以查看本次读取的值和原因。
3. **Connection（连接）** 按[后台配置](./setup-and-acceptance.md)准备开关，选择 **Live Connection**，填入客户端密钥和地址，点击 **Apply and reconnect**。
4. 在演示页点击 **Switch** 从 Alex 切换到 Sam。按示例规则，免费用户看到经典布局，专业用户看到紧凑布局。本地演示共用同一份数据，只有实际连接服务端才会按规则分流。
5. 点击 **Place demo order** 模拟下单，到 **Inspect（检查）** 查看事件上报结果，再用 **Flush events** 尝试发送。

![演示、开关与检查三个主页面的设计示意](./ui-overview-v2.png)

上图是设计示意，实际运行状态以应用为准。其余图示包括[两种结账布局](./ui-checkout.png)、[连接与切换用户](./ui-connection-users.png)、[编辑开关](./ui-flag-editing.png)和[推送转轮询](./ui-connection-fallback-proposal.png)。

## 页面与操作细节

### 演示页

- 咖啡商品包含促销文案、杯型、原价与折扣。经典版用纵向单选列表、独立明细和通栏下单按钮。紧凑版用分段选择和合并的金额与下单区。两种布局使用相同的计价和上报逻辑。
- 四处受开关影响的位置均提供详情入口。紧凑版的折扣入口在折扣标签右侧，折扣为零时标签隐藏，入口仍在总价旁。
- 页面始终显示 **Simulated order. No payment.**，表示不会实际付款。

### 开关页

- 列出四个预期开关、类型和值。开关缺失时保留该行，便于查看默认值。列表只读快照，不额外上报评估事件。
- 进入详情后可查看预期类型与默认值。**Current snapshot** 表示当前快照，**Last explicit evaluation** 表示带时间的上一次主动读取。第一次读取前显示 **Not evaluated yet**。相关开关、身份或客户端变化后显示 **Out of date**，需要再次主动读取。
- 结果可能是 `MATCH`、`CLIENT_NOT_READY`、`FLAG_NOT_FOUND`、`WRONG_TYPE` 或 `ERROR`。菜单摘要由示例应用按业务结构生成。
- 本地模式可编辑、移除和恢复开关，**Restore all demo flags** 恢复全部本地初始值。在线模式只读，修改开关请到后台操作。

### 检查页

查看配置模式、实际同步模式、连接状态、暂停原因、本地数据、远端确认、最近成功和失败时间。**Offline mode** 切换当前客户端的离线状态。事件结果与开关同步状态分开展示。

最近活动只在内存中保存有限条目，时间为应用观察到的时间。页面不会推测未公开的缓存来源、队列长度、传输轨迹或投递回执。实现语言和 SDK 版本用于区分验证记录。

### 连接页

- 选择 **Local Demo** 或 **Live Connection**。在线默认使用推送并启用事件。启用事件必须填写事件地址，也可以明确关闭。
- 推送模式下可开启 **Fallback to polling**，默认关闭，启用后需填轮询地址。直接选择轮询时隐藏回退选项。
- 输入错误会显示在字段旁。只有点击 **Apply and reconnect** 后设置才生效。修改创建参数需要关闭旧客户端并建立新实例，旧回调不能覆盖新状态。创建完成、恢复在线和握手成功都不能代替远端数据确认。
- 密钥遮罩显示，活动记录不包含凭据。配置和草稿只在当前进程内保留，旋转屏幕后仍在。重启进程回到本地模式、Alex 和默认开关。

<a id="5-flag-and-business-contract"></a>
## 四个开关和计价规则

| 开关键 | 类型 | 影响 | 读取失败时 | 本地初始值 |
| --- | --- | --- | --- | --- |
| `sample-new-checkout` | 布尔 | 经典或紧凑布局 | `false` | `true` |
| `sample-promo-message` | 文本 | 促销文案 | `Fresh coffee, made for you.` | `A little treat, on us.` |
| `sample-discount-percent` | 数字 | 折扣百分比 | `0` | `10` |
| `sample-menu-config` | JSON | 杯型和默认选择 | 基础菜单 | 基础菜单 |

可直接复制下列基础菜单作为 JSON 开关的值。

```json
{
  "sizes": [
    { "id": "small", "label": "Small" },
    { "id": "regular", "label": "Regular" },
    { "id": "large", "label": "Large" }
  ],
  "defaultSize": "regular"
}
```

- 菜单必须是对象，`sizes` 为非空数组。每项的 `id` 和 `label` 为非空字符串，标识唯一且区分大小写，`defaultSize` 必须指向已有杯型。忽略额外字段。已有选择仍在新菜单中时保留，否则改用新默认杯型。
- JSON 为空、缺字段、类型不符、杯型重复或默认项不存在时，应用提示 **Invalid menu configuration** 并退回基础菜单。合法 JSON 也可能不符合菜单规则，此时不应显示 SDK 类型错误。
- 每种杯型原价均为 5.00 美元。只接受 0 到 100 之间的有限折扣百分比，超出范围按零处理。使用十进制计算，最终金额四舍五入至两位小数。优惠额为原价减去舍入后的总价。10% 折扣显示 4.50 美元，零折扣隐藏优惠装饰，100% 折扣允许模拟下单。
- 点击下单时固定杯型、折扣和显示金额，后续开关变化不会改变该笔订单或对应的事件数值。

## 本地演示与真实连接

| 能力 | 本地演示 | 真实连接 |
| --- | --- | --- |
| 启动 | 直接可用 | 需要环境配置 |
| 数据来源 | TestData | 推送或轮询 |
| 修改开关 | 应用内编辑 | 后台修改 |
| 用户定向 | 所有用户共享测试快照 | 服务端按规则判断 |
| 事件 | 关闭 | 查看实际操作结果 |
| 持久化缓存 | 不使用正式缓存 | 遵循 SDK 配置 |
| 就绪 | 本地可用 | 本地有值和远端已确认分别显示 |

本地演示暂停期间修改可能返回 `SAVED_FOR_NEXT_START`，表示下次启动时应用。只有 `COMMITTED` 表示已生效。同一进程内切换到真实连接再返回，保留本地编辑和移除结果。恢复操作只修改本地测试数据。

真实连接主动离线后仍可读本地值，新增事件会被抑制，已接收事件受队列保留限制。回到在线后仍需等待远端确认。终止性错误需要新建客户端。无远端值且缓存不匹配时使用默认值，不借用本地演示数据。

## 用户、事件与状态

| 用户 | 标识 | 属性 |
| --- | --- | --- |
| Alex | `sample-alex` | `plan=free` |
| Sam | `sample-sam` | `plan=pro` |

切换用户时先调用 `identifyContext`，成功后再用剩余的 5 秒预算等待 `awaitReady`。身份切换成功前保留原用户，切换失败则保留面板。身份已切换但同步超时，保留新用户。一次只处理一个请求。

真实连接下，模拟下单调用 `track("sample-order-completed", 金额)`。普通页面重绘不会下单，也不应反复触发评估。业务预览在初次展示和相关数据变化时读取。

| 操作 | 如何判断 |
| --- | --- |
| `track` | 先检查操作是否成功，再区分 `ACCEPTED`、`DEDUPLICATED`、`SUPPRESSED`。重复的相同事件可能合并 |
| `flush` | 成功时区分 `EMPTY`、`ALL_DELIVERED` 和 `PROCESSED_WITH_LOSS`。失败时查看 `DISABLED`、`DEFERRED`、超时或其他错误 |

入队、发送、服务端持久化与实验归因需要分别核实。事件只保存在内存中，不能根据没有错误日志推断投递成功。

## 两种实现的共同验收范围

- 按[验收清单](./setup-and-acceptance.md)在相同环境检查四种开关、缺失与回退、无效菜单和折扣、真实订阅、用户规则、离线与恢复、事件去重和连接错误。
- 切换页面、旋转屏幕或关闭表单不应中断应用级会话。界面要保留选择、操作反馈和业务状态，过期结果不能覆盖当前数据。关闭未完成或存在未发事件时保留提示。两个安装包各自管理状态。
- 实际检查深浅主题、系统字号、触控区域、系统返回、键盘遮挡和宽窄窗口。视觉采用原生 Android 与 Material 组件、暖色背景、深咖啡色主操作和少量琥珀色点缀。`ui-design.png` 与总览图一致，商品图来自 `shared/assets/cafe-reference.png`。
- 当前范围包括三个主页面、连接配置、两个固定用户、四种开关、离线、事件与诊断。暂未纳入匿名身份重置界面、任意属性或请求头、自定义数据源、全部 SDK 设置、高级后台策略、持久化日志和分析看板。
- 构建、示例演示、真机休眠、数据库与消息队列入库、托管持续集成和版本发布各有独立的验收范围，记录实际执行结果。

[交互说明](./interaction-design.md) · [视觉规范](./DESIGN.md) · [图示说明](./image-prompts.md) · [SDK 交接](../docs/handoff.md) · [集成指南](../docs/integration.md) · [实现计划](../plan.md)
