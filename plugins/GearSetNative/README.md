# 无限套装

<img src="1.3.2.0/icon.png" alt="无限套装" width="96" height="96">

**1.3.2.0**　·　TheFuckWorld　·　国服 7.59　·　卫月 API 15

把各职业的常用装备保存到当前角色的本地档案中，按名称、编号或职业查找，单击整行即可切换。

## 安装

在卫月设置的「自定义插件仓库」添加以下地址，刷新后搜索 **无限套装**。

```text
https://raw.githubusercontent.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/main/repo.json
```

已经订阅此仓库的玩家直接刷新即可。使用同名本地开发版时，请先备份配置、停用旧加载位置并重启游戏，避免同时加载两个版本。

## 1.3.2 更新

修复多件同款装备导致的换装误拦截。只要能找到与档案完全匹配的实物，其他同款的不同染色、投影、品质或魔晶石就不会阻止切换。未找到时请查看窗口下方的具体原因。已有套装无需重新保存。

## 首次使用

1. 用 `/gearnative`、原生套装列表外侧的按钮或列表右键菜单打开窗口。
2. 选择一个不再使用、当前未穿戴的原生套装作为专用槽。**换装会改写该槽的职业和装备**，原始记录会备份。
3. 穿好装备，点击「保存当前套装」。左键切换，右键查看、更新、改名、排序或删除本地档案。
4. 「设置 → 数据管理」可备份或迁移档案。更换专用槽或卸载前，如需还原，请先切到另一套，再恢复并核对原生套装。

当前版本使用国服 7.59、卫月 15.0.4.2 的指定构建。版本校验未通过时，原生界面和写入功能会停用。

[安装包](1.3.2.0/GearSetNative.zip) · [发布说明](1.3.2.0/RELEASE.md) · [SHA-256](1.3.2.0/SHA256SUMS.txt) · [对应源码（AGPL v3）](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.2.0/GearSetNative-1.3.2.0-source.zip)
