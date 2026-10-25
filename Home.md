# Tinker Foundry

[English](Home) | [中文](Home.zh-CN)

Tinker Foundry ports the smelting system from Tinkers' Construct into a standalone mod. It focuses on molten-fluid processing, smelting, alloying, casting, fuel, tanks, channels, and related machines. It does not include the Tinkers' Construct tool system, material traits, modifiers, or the original book.

Source code: [hp3081925122/Tinker-Foundry](https://github.com/hp3081925122/Tinker-Foundry)

## Wiki navigation

- [Recipe Authoring Guide](Recipes)
- [配方编写指南](Recipes.zh-CN)
- [Automatic Fluids and Melting](Automatic-Fluids)
- [自动流体、限制与 JSON 配置](Automatic-Fluids.zh-CN)

## Version scope

Automatic fluid registration and melting cover all four targets below. The detailed recipe JSON guide currently focuses on the two NeoForge targets.

| Target | Minecraft | Loader | Project source |
| --- | --- | --- | --- |
| 1.19.2 | 1.19.2 | Forge 43.5.2 | `1192forge` |
| 1.20.1 | 1.20.1 | Forge 47.4.23 | `1201forge` |
| 1.21.1 | 1.21.1 | NeoForge 21.1.x | `master` target |
| 26.1.2 | 26.1.2 | NeoForge 26.1.2.93 | `2612neoforge` target |

The two NeoForge targets share recipe concepts, but the input notation and the internal NeoForge fluid/item template APIs are not interchangeable. Use the version-specific examples in the recipe guide.
