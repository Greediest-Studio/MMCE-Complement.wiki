# 组件与注册名总览

所有注册名均以 `mmce_complement:` 开头。表中的“变体”表示同一个方块 ID 通过 metadata/blockstate 提供多个等级。

AE2UEL 与 AE2S 二选一；AE2S 需要官方 AppliedCompatibility。下表的气体、能量和魔力功能还需对应通道及兼容 API；AE2S 本身不提供 CrazyAE 的能源与魔力通道。详见 [[安装说明|Getting-Started]]。

## 存储与数据样板

| 组件 | 注册路径 | 说明 |
| --- | --- | --- |
| 多方块存储控制器 | `<机器路径>_storage_controller`，沿用机器命名空间 | JSON `variant: storage` 动态注册 |
| ME 存储访问端口 | `ae_storage_access_port` | 直接接 ME，带原生存储总线设置 |
| 存储交互总成 | `storage_interaction_assembly` | 管道容器，无 GUI、不接 ME 导线 |
| ME 数据机械样板供应器 | `me_data_pattern_provider` | 36 槽，单样板数据标记 |
| ME 数据机械样板供应器 II | `me_data_pattern_provider_ii` | 144 槽，单样板数据标记 |

上述固定路径以 `mmce_complement:` 为命名空间；动态控制器例外。参见 [[存储器|Multiblock-Storage]]、[[存储接口|Storage-Interfaces]] 和 [[样板供应器|ME-Pattern-Provider-II]]。

## 通用与性能组件

| 组件 | 注册路径 | 变体/备注 |
| --- | --- | --- |
| 机械外壳 | `blockcasing` | `meta0`～`meta5`，可变色 |
| 机械视窗 | `machine_glass` | 可作为模块化结构方块 |
| 线程仓 | `thread_hatch` | 6 级，仅对工厂基础普通线程生效 |
| 超频仓 | `overclock_hatch` | 6 级 |
| 加速仓 | `accelerator_hatch` | 8 级 |
| 批处理仓 | `batch_hatch` | 1 级，GUI 配置最大批处理时间 |
| 红石控制仓 | `redstone_control_hatch` | 1 级，红石阈值暂停机器 |
| 红石信号输入仓 | `redstone_signal_input_hatch` | 1 级，命名红石数据输入 |
| 红石信号输出仓 | `redstone_signal_output_hatch` | 1 级，命名红石数据输出 |

## 流体与总成

| 组件 | 注册路径 | 变体/备注 |
| --- | --- | --- |
| 四重流体输入仓 | `quad_fluid_input_hatch_tiny` | 8 级，4 槽 |
| 四重流体输出仓 | `quad_fluid_output_hatch_tiny` | 8 级，4 槽 |
| 九重流体输入仓 | `nine_fluid_input_hatch_normal` | 中型起共 6 级，9 槽 |
| 九重流体输出仓 | `nine_fluid_output_hatch_normal` | 中型起共 6 级，9 槽 |
| 数据输入总成 | `data_input_assembly_hatch` | 小型～超级共 5 级 |
| 输入总成 | `input_assembly_hatch` | 小型～超级共 5 级 |
| 输出总成 | `output_assembly_hatch` | 小型～超级共 5 级 |
| 自循环总成 | `self_cycle_assembly_hatch` | 单级，巨型总成规格 |
| 流体释能输入仓 | `liquid_energizer_hatch` | 8 级 |
| 过滤物品输出仓 | `filtered_item_output_hatch` | 单槽容量 `2,147,483,647` |
| 过滤流体输出仓 | `filtered_fluid_output_hatch` | 单槽容量 `2,147,483,647 mB` |

## 网络组件

| 组件 | 注册路径 | 注册条件 |
| --- | --- | --- |
| 无线通量网络输入仓 | `flux_input_hatch` | Flux Networks |
| 无线通量网络输出仓 | `flux_output_hatch` | Flux Networks |
| ME 机械能源输入总线 | `me_energy_input_bus` | 所选 AE 分支 + CrazyAE 能源通道 |
| ME 机械能源输出总线 | `me_energy_output_bus` | 所选 AE 分支 + CrazyAE 能源通道 |
| ME 机械魔力输入总线 | `me_mana_input_bus` | 所选 AE 分支 + CrazyAE + Modular Magic |
| ME 机械魔力输出总线 | `me_mana_output_bus` | 所选 AE 分支 + CrazyAE + Modular Magic |
| ME 机械矿物词典输入总线 | `me_ore_dict_input_bus` | 所选 AE 分支 + MMCE ME 物品总线 |
| ME 机械物品库存输入总线 | `me_item_inventory_input_bus` | 所选 AE 分支 + MMCE ME 物品组件 |
| ME 机械流体库存输入总线 | `me_fluid_inventory_input_bus` | 所选 AE 分支 + MMCE ME 流体组件 |
| ME 机械气体库存输入总线 | `me_gas_inventory_input_bus` | 所选 AE 分支 + Mekanism + Mekanism Energistics |
| ME 机械输入总成 | `me_input_assembly` | 所选 AE 分支 + Mekanism Energistics，16 个混合槽 |
| ME 机械库存输入总成 | `me_inventory_input_assembly` | 同上，主动拉取与永久保留库存 |
| ME 机械输出总成 | `me_output_assembly` | 同上，16 个混合输出槽 |
| ME 机械全暴露总成 | `me_full_exposure_assembly` | 同上，无过滤器，全库存暴露 |
| ME 机械样板供应器 II | `me_pattern_provider_ii` | 所选 AE 分支 + MMCE ME 物品组件，144 个样板槽 |
| ME 频道输入仓 | `me_channel_input_hatch` | 所选 AE 分支 + MMCE ME 物品组件，配方运行时动态占用频道 |
| ME 连接共享仓 | `me_connection_share_hatch` | 所选 AE 分支；[使用说明](Network-Integration) |

## MMCE Addons 组件

| 组件 | 注册路径 | 注册条件 |
| --- | --- | --- |
| 可配置生物群系检测仓 | `configurable_biome_provider` | MMCE Addons |
| 可配置维度检测仓 | `configurable_dimension_provider` | MMCE Addons |

## 红石仓室

| 组件 | 注册路径 | 用途 |
| --- | --- | --- |
| 红石控制仓 | `redstone_control_hatch` | 按仓室自身红石信号和阈值暂停机器 |
| 红石信号输入仓 | `redstone_signal_input_hatch` | 读取并聚合同名红石数据值 |
| 红石信号输出仓 | `redstone_signal_output_hatch` | 将控制器脚本数值输出为红石强度 |

详细接线、阈值、聚合方式和脚本示例见[[红石仓室与数据接口|Redstone-Hatches]]。

## 工具

| 物品 | 注册路径 | 用途 |
| --- | --- | --- |
| 附属模块区域选择工具 | `attachment_construct_tool` | 与 MMCE 原工具共享选区，并导出可直接放入 `modules` 的对象 |
| 机械绑定工具 | `mechanical_binding_tool` | MMCE Addons；潜行右键记录当前维度和生物群系 |

## 等级命名

- 流体系列：微型、小型、中型、强化、大型、巨型、超级、真空。
- 九重系列从中型开始，没有微型和小型。
- 总成系列：小型、中型、大型、巨型、超级。
- 某些旧 metadata 为保持存档兼容并不按显示顺序连续。用注册名 + 正确 metadata 引用，不要随意重排已有存档中的方块。

详细使用方式见 [[ME 库存输入总线|ME-Inventory-Buses]]、[[ME 机械总成|ME-Assemblies]]、[[ME 机械样板供应器 II|ME-Pattern-Provider-II]]、[[ME 频道输入仓|ME-Channel]]和[[红石控制与信号接口|Redstone-Hatches]]。
