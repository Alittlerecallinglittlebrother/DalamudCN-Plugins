# 无限套装 1.3.4.0

国服 7.59　·　卫月 15.0.4.2 / API 15　·　2026-12-16

## 专用槽冲突时可以原位修复

如果所有套装都无法切换，主窗口会显示专用槽编号和检测到的变化。已有套装无需删除或重新保存。

1. 如果正在穿戴该专用套装，请先切到另一套原生装备。
2. 点击主窗口下方的「修复专用槽」，核对编号和变化原因。只有确认该槽仍可供插件使用时，才重新授权。
3. 授权完成后，重新点击想穿的套装。之前的点击不会自动执行。

**重新授权会保留旧原件，并把该槽当前的装备另存为今后的恢复点。** 授权本身不会换装。若该槽已另作他用，或关联了投影模板，请改选一套闲置、未穿戴且无投影模板关联的原生套装。

## 其他改进

- 核对原生套装名称时，忽略名称结束符后的无效残留，减少误报。
- 冲突期间暂停新增套装和用当前穿戴覆盖档案，避免保存成功提示掩盖问题。
- 防止多个实例同时处理同一换装请求。导出前核对磁盘档案，防止导出过期内容。

## 更新

升级前请在「设置 → 数据管理」导出档案并保留完整配置目录。刷新卫月插件安装器即可更新。请勿同时启用在线版和开发版。遇到原件或账本损坏时，请保留现有文件，切勿删除未完成记录。

本版已通过离线回归。原生窗口操作、实际换装与重登后的表现仍待国服实机验证。

[安装包](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.4.0/GearSetNative.zip) · [对应源码](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.4.0/GearSetNative-1.3.4.0-source.zip) · [SHA-256](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.4.0/SHA256SUMS.txt)

作者 TheFuckWorld。插件及修改组件依 GNU AGPL v3 分发，许可和来源见安装包内的 LICENSE-AGPL-3.0.txt 和 SOURCE_CN.txt。
