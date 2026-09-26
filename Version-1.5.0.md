# MMCE Complement 1.5.0 更新内容

## 依赖与兼容

- 支持 AE2 Extended Life（AE2UEL）或 Applied Energistics 2 - Supergiant（AE2S）作为前置，二者任选其一。
- 可选依赖继续按模组和 API 类动态注册；未安装 MMCE Addons 或 TOPCE 时不会加载对应功能。

## 可配置检测仓

- 新增 `configurable_biome_provider` 可配置生物群系检测仓。
- 新增 `configurable_dimension_provider` 可配置维度检测仓。
- 新增 `mechanical_binding_tool` 机械绑定工具。
- 机械绑定工具潜行右键记录当前维度和生物群系，右键对应仓室写入绑定数据。
- 未绑定时行为与 MMCE Addons 原检测仓一致；绑定后始终检测记录的维度或生物群系。
- 兼容机器外壳动态染色，并为 TOPCE 提供绑定内容显示。

## 稳定性修复

- 修复 ME 机械全暴露总成遍历 AE2 物品列表时的并发修改崩溃。
- 隔离 MMCE Addons 可选类，未安装 Addons 时不会在 Forge 事件扫描阶段触发类加载错误。
