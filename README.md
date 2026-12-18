# MKAgent官方插件市场

这里维护 MKAgent 使用的 Orca 插件目录。客户端默认读取 `main` 分支的 [orca-catalog.json](./orca-catalog.json)。[orca-marketplace.json](./orca-marketplace.json) 供只支持旧版格式的客户端使用。

## 收录范围

本市场收录 [Orca 官方目录](https://github.com/stablyai/orca-plugins/tree/1f83362d55dffd628a94405e9048ddf0426067bb) 的 46 个插件。每个条目保留原始插件标识、仓库、发布记录和内容校验值，插件代码由原仓库提供，授权以各插件自己的许可证为准。

兼容目录仅保留原版旧目录中与当前目录对应的 5 个插件。鸿蒙版另行读取 [Orca 社区目录](https://github.com/stablyai/orca-community-plugins)，社区插件保留独立的来源和发布者信息。

## 添加来源

在支持 Orca 插件目录的客户端中选择「插件 → 来源」，填写仓库地址 `https://github.com/HanversionOvO/MKAgent-PluginMarket.git`，分支为 `main`。已内置本市场的 MKAgent 无需重复添加。

## 发布插件

1. 在插件仓库准备 `orca-plugin.json`，确认插件标识、版本和最低兼容版本。
2. 在 `orca-catalog.json` 的 `plugins` 数组中登记唯一标识 `publisher.id`、Git 来源 `source` 和版本列表 `releases`。同一仓库包含多个插件时，使用 `source.path` 指向插件目录。
3. 将新版本放在列表开头，提供 `version`、完整的 `commit`、按 Orca 规则计算的 `contentHash`、`execution` 和 `minimumOrca`。保留兼容旧客户端的历史版本。
4. 使用 Orca 的目录格式校验发布内容。仅将能由旧版客户端正确定位的条目同步到兼容目录，省略版本记录和子目录字段。

插件代码由条目中的源仓库提供。目录中的版本记录固定到具体提交，便于复核安装内容。
