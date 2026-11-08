# 1.6.2 功能与兼容说明

本页描述当前 1.6.2 源码及本次构建，不表示已有同名旧 JAR 自动包含后续修复。整合包使用时应核对实际文件和构建来源。

## 多方块存储器

- 机器 JSON 支持 `variant: storage`，可声明物品槽、流体槽与 Mekanism 气体槽，使用专用存储控制器。
- 复用 MMCE 结构、附属模块和输入/输出组件；控制器不执行配方。
- `ae_storage_access_port` 提供直接 ME 访问和原生存储总线设置；`storage_interaction_assembly` 仅提供管道能力，无 GUI、不接 ME 导线。
- 直接接口与控制器使用相同库存；同一机器在同一网络的多个直接 ME 端口去重，结构失效后封存内容。
- AE 存取及外部修改通知沿用修复后的同步路径；读档阶段的存储总线保存回调推迟到正常 tick。

详见 [[多方块存储器|Multiblock-Storage]] 和 [[存储访问接口|Storage-Interfaces]]。

## 存储控制器脚本

`IMachineStorageController` 继承 MMCE 的 `IMachineController`，通过 `asStorageController()` 获取，支持：

- 三类容量、类型存在检查、总量统计、槽位快照和唯一编号。
- 物品/流体/气体模拟及实际存取，直接修改权威库存。
- `setMaxItemSlots`、`setMaxFluidSlots`、`setMaxGasSlots` 动态修改已开启类型的槽数。
- `setFluidCapacityInSlot` / `setGasCapacityInSlot` 修改单槽容量，另有批量默认容量设置。
- 配置按单台控制器持久化；缩减时拒绝移除有内容的末尾槽或截断现有内容。

完整签名、返回值和服务端线程要求见 [[存储控制器 API|Storage-Controller-CraftTweaker]]。

## AE2UEL / AE2S

共用机器定义和脚本，ME 存储端口分别使用对应分支实现。AE2S 原生气体存储接入 MekEng / Applied Mekanistics，不依赖 UEL 气体键。安装依赖与验证范围见 [[AE2S 兼容说明|AE2S-Compatibility]]。

## 附属模块

更新组件收集，生效模块内的 MMCE 及附属组件按原组件规则参与输入、输出和配方检查。结构检测与主结构共用同步检查流程；配方模块条件在开始前与结束边界读取快照，不再独立逐 tick 扫描模块区域。支持成型模型的隐藏及分离渲染。

旧的 [[1.5.0|Version-1.5.0]]、[[1.4.5|Version-1.4.5]]、[[1.4.4|Version-1.4.4]] 和 [[1.4.0|Version-1.4.0]] 页面保留为历史记录。

## 本次验证

`build reobfRuntimeHarnessJar` 构建成功；203 项测试中 202 通过、1 项跳过。
该可选 UEL 气体测试另在 `-Ptest_ae_storage_gas` 环境单独启用并通过，覆盖动态槽数/容量和数量通知。
包含 UEL Java 8 回归、AE2S Java 25 回归、共享 ZenScript 编译与执行，以及原生气体键和存储总线监视器测试。
验证了非空缩容拒绝、单槽容量、NBT 恢复、缓存管道引用、排序数量守恒及既有 AE2S 端口读取动态容量。
本次未重新进行游戏内安装包验收，历史验收报告不能代表当前产物已实机运行。
