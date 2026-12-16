# 无限套装 1.3.6.0

国服 7.59　·　卫月 API 15　·　2026-12-16

## 卫月更新后无法打开窗口

本版适配卫月 **15.0.4.3**，同时保留 **15.0.4.2** 支持。两个版本使用同一个安装包，沿用原有套装和专用槽授权。

如果旧版提示「当前客户端或卫月版本未经核验」，请刷新卫月插件安装器，更新「无限套装」至 1.3.6.0。刚更新过卫月的玩家请完整重启游戏，再输入 `/gearnative status` 查看实际版本、运行模式和核验原因。无需为版本提示删除档案或重新绑定专用槽。

## 兼容性与保护

- 经过核验的组合为卫月 15.0.4.2 搭配 ClientStructs 7.58.1.9773，以及卫月 15.0.4.3 搭配 ClientStructs 7.58.1.9792。插件会核对实际组件构建、游戏版本、主程序摘要和结构布局。
- 如果仅装备结构核验失败，仍可使用原生窗口管理本地档案，穿戴读取、专用槽操作和换装暂停。
- 如果原生界面无法通过核验，只要卫月仍能加载插件并提供所需接口，就可从「打开」或 `/gearnative` 进入只读列表，按名称或编号查询本地套装。

同一安装包已通过两套依赖的离线加载检查。游戏内窗口交互、换装和重登仍待实机验证。

[安装包](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.6.0/GearSetNative.zip) · [对应源码](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.6.0/GearSetNative-1.3.6.0-source.zip) · [SHA-256](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.6.0/SHA256SUMS.txt)

作者 TheFuckWorld。插件及修改组件依 GNU AGPL v3 分发，许可和来源见安装包内的 LICENSE-AGPL-3.0.txt 和 SOURCE_CN.txt。
