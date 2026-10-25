# Tinker Foundry

[English](Home) | [中文](Home.zh-CN)

Tinker Foundry 将匠魂的冶炼系统迁移为一个独立模组，主要提供熔融流体处理、熔炼、合金、浇注、燃料、储罐、流道和相关机器。不包含匠魂工具系统、材料词条、强化系统或原版匠魂手册。

源代码：[hp3081925122/Tinker-Foundry](https://github.com/hp3081925122/Tinker-Foundry)

## Wiki 导航

- [Recipe Authoring Guide](Recipes)
- [配方编写指南](Recipes.zh-CN)
- [Automatic Fluids and Melting](Automatic-Fluids)
- [自动流体、限制与 JSON 配置](Automatic-Fluids.zh-CN)

## 版本范围

自动流体注册与自动熔炼文档覆盖以下四个目标；详细配方 JSON 指南目前主要介绍两个 NeoForge 版本。

| 目标 | Minecraft | 加载器 | 项目源码 |
| --- | --- | --- | --- |
| 1.19.2 | 1.19.2 | Forge 43.5.2 | `1192forge` |
| 1.20.1 | 1.20.1 | Forge 47.4.23 | `1201forge` |
| 1.21.1 | 1.21.1 | NeoForge 21.1.x | `master` 目标 |
| 26.1.2 | 26.1.2 | NeoForge 26.1.2.93 | `2612neoforge` 目标 |

两个 NeoForge 版本的配方概念一致，但输入写法以及 NeoForge 内部的流体/物品模板 API 不可直接混用。请按照配方指南中对应版本的示例编写。
