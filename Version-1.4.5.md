# MMCE Complement 1.4.5 更新内容

## CraftTweaker 配方扩展

- 新增 `.addFluidModifier()`，可修改流体输出的种类、数量和 NBT。
- 新增 `.addGasModifier()`，可修改 Mekanism 气体输出的种类和数量。
- 统一使用 `.setPreViewNBT(IData)` 为物品、流体和气体输入/输出设置 JEI 预览 NBT；气体 NBT 仅为显示元数据。
- 新增 `.addGasTooltip(String...)` 和 `.setGasTooltip(String...)`，用于自定义 JEI 气体悬浮提示。

详细语法和限制见 [[CraftTweaker API|CraftTweaker-API]]。
