# 无限套装 1.3.8.0

国服 7.59　·　卫月 API 15（最低 15.0.4.2）　·　2026-12-18

## 改善不同渠道的卫月兼容性

如果此前打开插件只看到「ClientStructs 构建未适配」，请刷新卫月插件安装器，更新「无限套装」至 1.3.8.0。刚更新过卫月的玩家请完整重启游戏。输入 `/gearnative status` 可查看运行模式、组件版本和核验结果。

**升级无需删除档案或重新绑定专用槽。** 请保留所在渠道配套的卫月和 ClientStructs，避免从其他安装包单独替换 DLL。

## 兼容性检查

- 仅卫月或 ClientStructs 的构建标识改变时，不再直接进入只读模式。插件会核对实际使用的接口、字段位置、状态编号、虚表和关键调用。
- 支持 ClientStructs 7.x，最低 7.58.1.9614。实际版本须与卫月声明的依赖一致，游戏版本和主程序摘要等安全检查仍然保留。
- 仅装备核验失败时仍可通过原生界面管理本地档案，穿戴读取和换装暂停。如果原生界面未通过核验，只要卫月仍能加载插件并提供所需接口，就可打开本地只读列表。

同一安装包已在两套 15.0.4.2 和两套 15.0.4.3 环境中通过离线加载检查。实际游戏内窗口、换装和重登仍待实机验证。

[安装包](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.8.0/GearSetNative.zip) · [对应源码](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.8.0/GearSetNative-1.3.8.0-source.zip) · [SHA-256](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.8.0/SHA256SUMS.txt)

作者 TheFuckWorld。插件及修改组件依 GNU AGPL v3 分发，许可和来源见安装包内的 LICENSE-AGPL-3.0.txt 和 SOURCE_CN.txt。
