# 组件与注册名总览

所有注册名均以 `mmce_complement:` 开头。表中的“变体”表示同一个方块 ID 通过 metadata/blockstate 提供多个等级。

## 通用与性能组件

| 组件 | 注册路径 | 变体/备注 |
| --- | --- | --- |
| 机械外壳 | `blockcasing` | `meta0`～`meta5`，可变色 |
| 机械视窗 | `machine_glass` | 可作为模块化结构方块 |
| 线程仓 | `thread_hatch` | 6 级，仅对工厂基础普通线程生效 |
| 超频仓 | `overclock_hatch` | 6 级 |
| 加速仓 | `accelerator_hatch` | 8 级 |
| 批处理仓 | `batch_hatch` | 1 级，GUI 配置最大批处理时间 |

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
| ME 机械能源输入总线 | `me_energy_input_bus` | AE2 EL + CrazyAE 能源通道 |
| ME 机械能源输出总线 | `me_energy_output_bus` | AE2 EL + CrazyAE 能源通道 |
| ME 机械魔力输入总线 | `me_mana_input_bus` | AE2 EL + CrazyAE + Modular Magic |
| ME 机械魔力输出总线 | `me_mana_output_bus` | AE2 EL + CrazyAE + Modular Magic |
| ME 机械矿物词典输入总线 | `me_ore_dict_input_bus` | AE2 EL + MMCE ME 物品总线 |

## 工具

| 物品 | 注册路径 | 用途 |
| --- | --- | --- |
| 附属模块区域选择工具 | `attachment_construct_tool` | 与 MMCE 原工具共享选区，并导出可直接放入 `modules` 的对象 |

## 等级命名

- 流体系列：微型、小型、中型、强化、大型、巨型、超级、真空。
- 九重系列从中型开始，没有微型和小型。
- 总成系列：小型、中型、大型、巨型、超级。
- 某些旧 metadata 为保持存档兼容并不按显示顺序连续。用注册名 + 正确 metadata 引用，不要随意重排已有存档中的方块。

