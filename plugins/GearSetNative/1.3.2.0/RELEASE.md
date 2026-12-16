# 无限套装 1.3.2.0

国服 7.59　·　卫月 15.0.4.2 / API 15　·　2026-12-16

## 同款装备切换修复

当兵装库里有多件同款装备时，旧版可能因为其中一件染色或投影不同，连已经保存好的那件也不让穿。现在，只要身上对应部位或兵装库中有足够的完全匹配装备，就可以通过这项检查。

- 匹配会核对品质、投影、两处染色和魔晶石。两枚相同的戒指仍然需要两件实物。
- 找不到匹配装备时，窗口底部会说明部位和原因，方便核对。
- 仍由游戏执行整套换装。插件随后核对实际穿戴，如果穿上了属性不同的同款，不会提示成功或自动重试。

## 更新

在卫月插件安装器中刷新仓库并更新「无限套装」。原有档案和专用槽可以继续使用，无须重新保存。使用本地开发版时，请避免同时启用两个版本。

[安装包](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.2.0/GearSetNative.zip) · [对应源码](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.2.0/GearSetNative-1.3.2.0-source.zip) · [SHA-256](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.2.0/SHA256SUMS.txt)

作者 TheFuckWorld。插件及修改组件依 GNU AGPL v3 分发，许可和来源见安装包内的 LICENSE-AGPL-3.0.txt 和 SOURCE_CN.txt。
