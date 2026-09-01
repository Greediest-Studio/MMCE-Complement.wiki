# MMCE Complement 1.4.4 更新内容

## 催化剂系统

- 新增独立的流体催化剂和 Mekanism 气体催化剂需求类型。
- 三种催化剂均支持配方检查、chance 消耗、RecipeModifier 和 JEI/HEI tooltip。
- 新增 `RecipePrimer.setMaxCatalyst(int)`：限制每次运行实际激活/抽取的催化剂种类数，不限制配方声明的催化剂数量。
- 未达到上限的催化剂按配方顺序继续尝试；缺少的催化剂不占用上限。

详细语法和 JSON 示例见 [[物品、流体与气体催化剂|Catalysts]] 与 [[CraftTweaker API|CraftTweaker-API]]。
