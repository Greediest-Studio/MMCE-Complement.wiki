# MMCE Complement

MMCE Complement 是 Minecraft 1.12.2 的 [Modular Machinery Community Edition（MMCE）](https://www.curseforge.com/minecraft/mc-mods/modular-machinery-community-edition) 附属模组，提供附属模块、多方块存储器、自动化仓室、性能组件及 CraftTweaker 扩展。文档对应版本 **1.6.2**。

## 开始使用

| 需要了解的内容 | 文档 |
| --- | --- |
| 安装模组、选择依赖 | [[安装与快速开始|Getting-Started]] · [[AE2UEL / AE2S 兼容|AE2S-Compatibility]] |
| 查找方块名称和 ID | [[组件与注册名总览|Components-Overview]] |
| 配置机器结构和升级模块 | [[附属模块|Attachment-Modules]] · [[多方块存储器|Multiblock-Storage]] |
| 编写机器和配方脚本 | [[CraftTweaker 支持|CraftTweaker-API]] |
| 修改全局参数或排查问题 | [[配置文件|Configuration]] · [[故障排查|Troubleshooting]] |

## 组件指南

| 类别 | 文档 |
| --- | --- |
| 存储与自动化 | [[多方块存储器|Multiblock-Storage]] · [[ME 存储端口与管道交互总成|Storage-Interfaces]] |
| 性能与输入输出 | [[性能仓|Performance-Hatches]] · [[多重流体仓|Fluid-Hatches]] · [[输入、输出和自循环总成|Assemblies]] · [[流体释能与过滤输出|Special-Hatches]] |
| ME 与其他网络 | [[网络兼容|Network-Integration]] · [[ME 库存输入总线|ME-Inventory-Buses]] · [[混合 ME 总成|ME-Assemblies]] · [[样板供应器 II|ME-Pattern-Provider-II]] · [[ME 频道输入仓|ME-Channel]] |
| 红石控制 | [[红石仓与命名数据接口|Redstone-Hatches]] |
| 配方扩展 | [[催化剂|Catalysts]] · [[流体输出修改器|Fluid-Output-Modifiers]] · [[气体输出修改器|Gas-Output-Modifiers]] · [[预览 NBT 与提示信息|Preview-NBT]] |

存储器的 ME 存储访问端口提供原生存储总线设置；存储交互总成提供无 GUI 的物品、流体和气体管道接口。两者共享控制器库存，增加接口不会增加存储容量。

## 参考资料

- [[CraftTweaker 支持与完整方法表|CraftTweaker-API]] · [[存储控制器脚本参考|Storage-Controller-CraftTweaker]]
- [[中文功能总览|Chinese-Overview]] · [[English overview|English-Home]]
- [[版本记录|Release-Notes]]
- [下载模组](https://github.com/Greediest-Studio/MMCE-Complement/releases) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/modularmachinery-community-edition-complement)
- [源码与问题反馈](https://github.com/Greediest-Studio/MMCE-Complement)
