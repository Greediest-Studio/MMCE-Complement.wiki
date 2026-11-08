# 安装、依赖与快速开始

当前文档对应 **MMCE Complement 1.6.2 / Minecraft 1.12.2**。从[发布页](https://github.com/Greediest-Studio/MMCE-Complement/releases)下载客户端和服务端使用的安装 JAR `mmce_complement-1.6.2.jar`，安装时使用普通 JAR，sources 和 dev 文件供开发使用。

## 选择 AE 分支

| 环境 | 必需组合 | 气体网络扩展 |
| --- | --- | --- |
| AE2UEL | 兼容 MMCE 的 Forge 1.12.2 环境、MMCE、AE2 Extended Life、MixinBooter，以及 MMCE 自身要求的依赖 | Mekanism + 对应 UEL 的 Mekanism Energistics |
| AE2S / Supergiant | Cleanroom 0.6.8+、Java 25、MMCE、AE2S、官方 AppliedCompatibility 1.0.1、MixinBooter，以及 MMCE 自身要求的依赖 | Mekanism + 原生 MekEng / Applied Mekanistics 1.2.1 |

**AE2UEL 和 AE2S 二选一**。AppliedCompatibility 在 AE2S 环境注册旧 AE ID 是正常桥接行为，不需要再安装 UEL。各分支的依赖组合与可用功能见 [[AE2S 兼容说明|AE2S-Compatibility]]。

CraftTweaker 2 和特定 MMCE 版本要求的 GeckoLib 等前置应按 MMCE 的依赖安装。GeckoLib 对 Complement 本身不是额外的强依赖。仅在机器内部或普通管道使用气体时需要 Mekanism；将气体接入 ME 时再增加对应分支的网络扩展。

## 可选兼容

| 功能 | 条件 |
| --- | --- |
| ME 物品/流体库存总线、数据/二级样板供应器、频道仓、连接共享仓、存储访问端口 | 所选 AE 分支及 MMCE 兼容 API；AE2S 还需要 AppliedCompatibility |
| 气体库存总线和混合 ME 总成 | Mekanism + 所选 AE 分支的气体扩展及 MMCE 兼容 API |
| 普通流体仓/总成、存储交互总成的气体能力 | Mekanism |
| 无线通量仓 | Flux Networks |
| 能源总线 | CrazyAE 对应能源通道及其兼容 API |
| 魔力总线 | CrazyAE、MMCE 内置 Modular Magic API 及其对应通道 |
| 可配置生物群系/维度检测仓、机械绑定工具 | MMCE Addons |
| 检测仓绑定信息展示 | The One Probe CE |
| 配方/结构预览 | JEI 或 HEI，依 MMCE 环境 |

组件按模组与实际 API 类动态注册。机器 JSON 引用的方块必须在两端都存在。可选功能更多说明见 [[组件总览|Components-Overview]]。

## 第一次使用

1. 安装相同版本的模组和依赖到客户端、服务端。
2. 启动生成 `config/mmce_complement.cfg`；停服后修改性能倍率等配置。
3. 在 MMCE machinery 目录编写机器 JSON，将仓室作为普通结构 `parts` 引用。
4. 附属结构写入顶层 `modules`；存储机器增加 `variant` 和 `storage` 字段。
5. 新增控制器或注册名后完整重启，使用 JEI/HEI 或选择工具核对结构和朝向。

```json
{ "x": 1, "y": 0, "z": 0, "elements": ["mmce_complement:batch_hatch"] }
```

带等级方块应使用 MMCE 正确的 metadata 写法。以 JEI、结构导出或实际注册信息为准，不根据创造栏排序猜测。

## 常用指南

- [[附属模块：依赖、冲突、仓室与模型|Attachment-Modules]]
- [[多方块存储器：定义、控制器与自动化|Multiblock-Storage]]
- [[存储接口：ME 端口和管道交互总成|Storage-Interfaces]]
- [[存储脚本：查询、存取、唯一槽位与动态容量|Storage-Controller-CraftTweaker]]
- [[配置文件参考|Configuration]] · [[故障排查|Troubleshooting]]

从旧版本升级后检查形成/拆除、区块重载、ME 网络重算与脚本。存储控制器保存实际内容，搬运或替换前先转移库存。
