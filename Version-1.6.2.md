# 1.6.2

## 多方块存储器

- 机器 JSON 可使用 `variant: storage`，配置物品槽、流体槽和 Mekanism 气体槽。
- 存储控制器沿用 MMCE 的结构、附属模块与输入输出组件，负责保存库存。
- ME 存储访问端口直接接入 ME，并提供原生存储总线的过滤、访问模式和优先级设置。
- 存储交互总成向管道提供同一份物品、流体与气体库存，无 GUI。
- 库存变化同步到控制器、仓室与 ME 终端；同一网络中的多个直接端口对相同存储器去重计数。

使用方法见 [[多方块存储器|Multiblock-Storage]] 与 [[存储接口|Storage-Interfaces]]。

## CraftTweaker

`IMachineStorageController` 继承 `IMachineController`，支持容量查询、内容检查、模拟或实际存取、槽位快照与唯一编号。

`setMaxItemSlots`、`setMaxFluidSlots`、`setMaxGasSlots` 可动态调整单台机器的槽数。物品缩槽先搬入保留区空槽，溢出物从控制器掉落；流体与气体缩槽要求末尾槽为空。单槽和批量容量方法可调整流体、气体的存储上限，设置随控制器保存。

完整方法表和示例见 [[CraftTweaker 支持|CraftTweaker-API]]。

## 兼容与结构

- 支持 AE2UEL 与 AE2S，两者共用机器定义和脚本；ME 气体分别接入对应分支的气体网络扩展。
- 生效附属模块中的 MMCE 及附属组件按原组件规则参与输入、输出和配方检查。
- 模块结构检测随主结构进行，配方模块条件在开始前和结束边界读取模块状态。
- 附属模块支持成型模型的隐藏与分离渲染。

依赖组合见 [[AE2UEL / AE2S 兼容|AE2S-Compatibility]]，结构设置见 [[附属模块|Attachment-Modules]]。
