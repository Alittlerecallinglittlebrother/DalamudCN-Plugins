# 无限套装 1.3.3.0

国服 7.59　·　卫月 15.0.4.2 / API 15　·　2026-12-16

## 换装与面部配饰

- 兵装库中有多件同款防具或首饰时，如果原生换装穿上了另一件，插件会重新核对品质、投影、两路染色和魔晶石。只有找到完全匹配的实物才尝试补换，每个部位最多一次，不消耗染剂。
- 确认穿戴结果稳定但仍有差异时，提前提示具体部位，缩短等待。手动切到其他原生套装或进入战斗后会停止后续补换。
- 保存或更新套装时会记录面部配饰。在「查看装备」中可以查看配饰，悬停装备可查看染色名称。

## 升级提醒

**升级前请在「设置 → 数据管理」导出档案。** 刷新卫月插件安装器并更新「无限套装」。旧套装仍能使用。需要补录眼镜时，请先核对整套装备及配饰，再右键更新该套装。

写入面部配饰后，旧版无法读取含有新字段的档案。已有旧档首次升级时，会在角色目录留存 `before-facewear-v1.json`。降级前请另存新版数据，退出游戏后使用对应角色的旧档副本。请勿覆盖专用槽账本。

本版已完成离线回归。原生补换、眼镜佩戴与卸下仍待国服实机验证。请等窗口完成核对后再整理装备，穿戴有差异时请勿覆盖原档。

[安装包](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.3.0/GearSetNative.zip) · [对应源码](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.3.0/GearSetNative-1.3.3.0-source.zip) · [SHA-256](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.3.0/SHA256SUMS.txt)

作者 TheFuckWorld。插件及修改组件依 GNU AGPL v3 分发，许可和来源见安装包内的 LICENSE-AGPL-3.0.txt 和 SOURCE_CN.txt。
