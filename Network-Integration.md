# ME、Flux 与其他网络兼容

## AE 分支与存储接口

AE2UEL 与 AE2S 二选一；AE2S 还需要 Cleanroom / Java 25 / AppliedCompatibility，气体使用该分支的原生 MekEng。
[[安装与依赖|Getting-Started]] 列出组合，[[AE2S 兼容说明|AE2S-Compatibility]] 介绍各分支的安装组合和可用功能。

存储型多方块可用 `ae_storage_access_port` 直接接入 ME；`storage_interaction_assembly` 是无 GUI 的管道容器，不能直接接 ME 导线。
两者与控制器共享实际库存，详见 [[存储访问接口|Storage-Interfaces]]。

## ME 连接共享仓（1.4.1+）

注册名：`mmce_complement:me_connection_share_hatch`。将其写入已成型机器并连接有电的 AE 网络后，同机未接入外部网络的 ME 仓室会自动共享该网络。共享仓自身不消耗频道；被共享仓室仍按原规则计费。已连接其他网络的仓室不会被强制合并；多个共享仓连接不同网络时配方检查失败，断线或拆机后临时连接会自动清理。

## 无线通量网络仓

- `mmce_complement:flux_input_hatch`
- `mmce_complement:flux_output_hatch`

仅在 Flux Networks API 完整存在时注册。分别把 Flux 网络作为机器能源输入或输出端。

两者均支持网络 ID、名称、优先级、浪涌/禁用限制和区块加载等 Flux Networks 设置。1.4.0 新建方块的默认值是：

- 内部缓存：`10,000 FE`
- 传输速率：`800,000 FE/t`

## ME 机械能源与魔力总线

- `me_energy_input_bus` / `me_energy_output_bus`
- `me_mana_input_bus` / `me_mana_output_bus`

能源总线要求 AE2 Extended Life 与 CrazyAE 的能源存储通道。魔力总线还要求 CrazyAE 魔力通道以及 Modular Magic 的机器魔力能力。缺失任一关键类时，对应组件不会注册。

## ME 机械矿物词典输入总线

注册名：`mmce_complement:me_ore_dict_input_bus`。

GUI 基于 MMCE 的 ME 机械物品输入总线，左侧附加：

- 白名单表达式
- 黑名单表达式
- 主动拉取开关（默认关闭）
- 永久保留库存（默认 0）

没有矿物词典名的物品永远不会被拉取。

### 过滤表达式

支持：

- `*`：通配符
- `|`：或
- `&`：与
- `!`：非

白名单和黑名单共同作用。例如：

```text
白名单：ore*
黑名单：oreIron|oreCopper
```

会允许除铁矿石、铜矿石以外的其他 `ore*` 矿物词典物品。

### 待机模式

关闭主动拉取时，已有标记继续保留，但总线不从网络抽取；实际仓内仍有内容时会尝试推回 ME 网络。主动拉取按钮、待机行为、固定为 1 的标记显示和永久保留库存与其他三种库存输入总线完全一致。

### 主动拉取模式

开启后，总线动态扫描网络：

1. 过滤掉没有矿物词典名或不符合表达式的物品。
2. 按 ME 网络中的数量排序。
3. 自动把最多的 16 种写入总线的幽灵配置，并将对应可用库存拉入实际仓室。
4. 抽取时确保网络剩余数量不低于“永久保留库存”，网络状态变化时允许类型轮换。

标记数量只表示“选择这种类型”，始终显示为 1 且不可修改；右侧实际仓室仍显示真实数量。关闭主动拉取时会停止抽取，并把剩余实际物品推回 ME 网络。客户端 GUI 会同步更新，无需退出重开。

物品、流体、气体库存总线的完整差异见 [[ME 库存输入总线|ME-Inventory-Buses]]。混合输入/输出能力见 [[ME 机械总成|ME-Assemblies]]。

## ME 样板与频道

- [[ME 机械样板供应器 II|ME-Pattern-Provider-II]]：144 个样板槽，9 个独立物品槽和 3 个独立流体槽，并兼容原版样板镜像及 Whimcraft 库存共享总线。
- [[ME 频道输入仓|ME-Channel]]：待机时不占频道，配方运行时按 `.addMEChannelInput(int)` 动态占用频道。

## 多个数据接口

MMCE 原有机器可以同时收集多个数据接口。数据输入总成是本模组提供的特殊合并仓：在其所属配方组的数据数值检查中，它的对应数值优先级最高。普通智能数据接口之间的处理仍遵循 MMCE 自身规则。
