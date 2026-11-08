# MMCE Complement Wiki

MMCE Complement 是面向 Minecraft 1.12.2 的 [Modular Machinery Community Edition（MMCE）](https://www.curseforge.com/minecraft/mc-mods/modular-machinery-community-edition) 附属模组。它为整合包作者提供附属模块结构、配方条件、自动化仓室、高并行处理组件，以及 AE2、Flux Networks 和 Mekanism 等兼容能力。

当前文档对应版本：**1.6.2**。

> 本 Wiki 主要面向整合包作者。玩家可以从“组件总览”开始；机器 JSON 与脚本作者建议依次阅读“快速开始 → 附属模块 → CraftTweaker API → 配置参考”。

## 1.6.2 存储与兼容

- [[多方块存储器：JSON、控制器与自动化|Multiblock-Storage]]
- [[ME 存储访问端口与存储交互总成|Storage-Interfaces]]
- [[存储控制器脚本与动态容量|Storage-Controller-CraftTweaker]]
- [[AE2UEL / AE2S 依赖与验证边界|AE2S-Compatibility]]
- [[1.6.2 功能与兼容说明|Version-1.6.2]]
- [[完整中文总览|Chinese-Overview]] · [[English overview|English-Home]]

存储交互总成只连接管道，无 GUI、不接 ME 导线；直接接 ME 请使用存储访问端口。两者共享控制器实际库存，增加接口不会增加容量。

## 从这里开始

- [[安装、依赖与快速开始|Getting-Started]]
- [[组件与注册名总览|Components-Overview]]
- [[附属模块系统|Attachment-Modules]]
- [[性能仓：线程、超频、加速与批处理|Performance-Hatches]]
- [[多重流体仓|Fluid-Hatches]]
- [[输入、输出、数据与自循环总成|Assemblies]]
- [[ME、Flux 与其他网络兼容|Network-Integration]]
- [[红石仓室与数据接口|Redstone-Hatches]]
- [[物品、流体与气体催化剂|Catalysts]]
- [[ME 库存输入总线|ME-Inventory-Buses]]
- [[ME 机械总成|ME-Assemblies]]
- [[ME 机械样板供应器 II|ME-Pattern-Provider-II]]
- [[ME 频道输入仓|ME-Channel]]
- [[红石控制与信号接口|Redstone-Hatches]]
- [[流体释能与过滤输出仓|Special-Hatches]]
- [[CraftTweaker API|CraftTweaker-API]]
- [[配置文件参考|Configuration]]
- [[常见问题与故障排查|Troubleshooting]]
- [[1.5.0 更新内容|Version-1.5.0]]
- [[1.4.5 更新内容|Version-1.4.5]]
- [[1.4.4 更新内容|Version-1.4.4]]
- [[1.4.0 更新内容|Version-1.4.0]]

## 主要能力

### 附属模块

在原有 MMCE 主结构之外，为同一台机器声明多个可独立检测的多方块模块。模块支持父子依赖、互斥、作为升级、JEI 分页预览、父模块合并预览，以及 CraftTweaker 配方启用条件。

### 高阶仓室

- 线程仓、超频仓、加速仓和批处理仓改变工厂线程、耗能、理论配方时间与单批并行。
- 四重/九重流体输入输出仓减少结构占地并支持 Mekanism 气体。
- 五级输入、输出与数据输入总成把物品和流体能力集中在一个模块化方块中。
- 自循环总成专门处理概率消耗、自增殖和循环配方。
- 流体释能输入仓把整合包配置的流体直接转化为机器能源。
- 过滤物品/流体输出仓以 JEI 幽灵标记实现强制产物分流。

### 网络兼容

按已安装模组动态注册 Flux Networks、AE2 Extended Life 或 AE2S、CrazyAE、Modular Magic 和 Mekanism 相关组件。1.4.0 新增了四种 ME 库存输入总线、四种混合 ME 总成、144 槽样板供应器 II，以及运行时动态占用频道的 ME 频道输入仓。1.5.0 新增 MMCE Addons 的可配置生物群系/维度检测仓与机械绑定工具，并支持 TOPCE 显示绑定内容。未安装对应依赖时，相关可选组件不会注册。

### 可配置检测仓（MMCE Addons）

安装 MMCE Addons 后会注册 `configurable_biome_provider` 和 `configurable_dimension_provider`。机械绑定工具潜行右键可记录当前维度与生物群系；再用记录过的工具右键对应仓室即可写入绑定值。未绑定时仓室读取实际所在位置，绑定后始终读取记录值。安装 The One Probe CE 后，TOP 信息会显示绑定内容。

### 红石与脚本接口

红石控制仓可以按 1～15 的阈值暂停机器；命名红石信号输入/输出仓则把外部红石强度作为脚本可读写的数据。CraftTweaker 同时提供 `.addMEChannelInput(int)`、红石数据注册以及控制器读写 API。

## 重要链接

- [CurseForge 项目页](https://www.curseforge.com/minecraft/mc-mods/modularmachinery-community-edition-complement)
- [GitHub 源码与问题反馈](https://github.com/Greediest-Studio/MMCE-Complement)
- [发布版本](https://github.com/Greediest-Studio/MMCE-Complement/releases)
- [[English summary|English-Home]]
