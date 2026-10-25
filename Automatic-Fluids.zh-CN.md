# 自动流体与自动熔炼

[English](Automatic-Fluids) | [中文](Automatic-Fluids.zh-CN) | [首页](Home.zh-CN)

适用于 Forge 1.19.2/1.20.1 和 NeoForge 1.21.1/26.1.2。

中文配置示例：

```json
{
  "material": "tin",
  "color": "#FFD5DDE0",
  "temperature": 1100
}
```

## 自动熔融流体与自动熔炼

按 `forge:` / `c:` 材料标签，为粒、锭、块、粗矿、粗矿块、矿石、粉、板和宝石补全缺失的熔融流体与熔炼配方，已有带标签的外部流体和已有配方优先。新流体包含静止/流动变体、可放置方块和桶；矿石与粗矿沿用冶炼炉/铸造炉的增产规则。

### 自动生成的限制

- 只根据标签识别，不根据注册名或外观猜测。缺失或错误标签需要整合包修正或手写配方。
- 流体在启动时注册；晚加载的世界数据包和服务端脚本不能通过 `/reload` 新增流体。双端启动资源及配置必须一致，修改后完全重启。
- 条件、空、循环和仅含可选引用的物品标签不能可靠确认启动材料。仅含可选引用的外部流体标签可能预留一个未使用的备用流体，正式加载后的配方仍优先复用实际绑定的外部流体。
- 同一材料映射到多个不同源流体时，自动配方会因歧义而跳过；同一流体的静止/流动变体会归一。本体基础工艺的明确材料引用按稳定顺序选择已标记的源流体。
- 未知材料使用通用熔融材质、默认颜色和温度，并非真实物性。装备回收仍需明确成分配方；可用 `tinker_foundry:melting/automatic_blacklist` 标签排除自动熔炼物品。

### JSON 注册流体

在 `config/tinker_foundry/fluids/` 及子目录中，每个 `.json` 文件填写上面的 `material`、`color`、`temperature` 三项即可；温度为非负的开尔文整数。即使没有物品标签也能显式注册流体，但自动熔炼配方仍需输入物品标签。已有带标签外部流体优先复用，其固有颜色和温度不被改写；本模组生成流体的 JSON 色温优先于标签内元数据。

名称不写入配置，使用资源包 `assets/tinker_foundry/lang/zh_cn.json`：

```json
{
  "fluid_type.tinker_foundry.molten.tin": "熔融锡",
  "item.tinker_foundry.molten.tin_bucket": "熔融锡桶"
}
```

配置材料不自动生成翻译。文件按相对路径排序，同材料第一份有效配置生效；坏文件跳过并记录日志。首次创建目录会生成默认不生效的 `example.json.disabled` 和说明。双端配置需一致，修改后完全重启。

[Wiki / 使用文档](https://github.com/hp3081925122/Tinker-Foundry/wiki) · [Source / 源码](https://github.com/hp3081925122/Tinker-Foundry)
