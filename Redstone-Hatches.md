# 红石仓室与数据接口

## 红石控制仓

注册名：`mmce_complement:redstone_control_hatch`。对仓室本身输入红石信号；达到关闭阈值时机器暂停。普通右键将阈值加 1（1–15 循环），Shift + 右键重置为 1。

## 红石信号输入仓

注册名：`mmce_complement:redstone_signal_input_hatch`。读取仓室自身红石强度，并聚合同名输入仓。`operator=0`（默认）取最大值，`1` 取最小值，`2` 求和，结果限制在 0–15。

```zenscript
import mods.mmce_complement.RedstoneInterface;
RedstoneInterface.newRedstone("mymod:my_machine", "temperature").build();
RedstoneInterface.newRedstone("mymod:my_machine", "pressure", 1).build();
RedstoneInterface.newRedstone("mymod:my_machine", "throughput", 2).build();
```

控制器脚本通过 `controller.getRedstone("temperature")` 读取。

## 红石信号输出仓

注册名：`mmce_complement:redstone_signal_output_hatch`。把控制器事件 tick 中设置的同名数值输出为红石强度，可直接连接外部红石电路：

```zenscript
controller.setRedstone("throughput", 15);
```

输出值自动限制在 0–15；输入/输出名称必须与脚本注册名称一致。
