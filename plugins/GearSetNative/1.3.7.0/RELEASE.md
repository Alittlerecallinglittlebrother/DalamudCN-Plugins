# 无限套装 1.3.7.0

国服 7.59　·　卫月 API 15（最低 15.0.4.2）　·　2026-12-18

## 修复卫月更新后误入只读模式

部分玩家更新卫月后，版本号仍为 15.0.4.3，但打开插件只看到「卫月构建未适配」。本版改为核对插件实际调用的服务接口、卫月声明的组件依赖与关键状态编号。仅卫月构建标识发生变化时，插件可以继续正常工作。

**从 1.3.6 升级无需删除档案或重新授权专用槽。** 在卫月插件安装器刷新并更新「无限套装」。如果刚更新过卫月，请完整重启游戏，输入 `/gearnative status` 查看实际版本和核验结果。

## 安全检查

- 继续检查游戏版本和主程序摘要、ClientStructs 版本与构建标识、原生窗口和装备结构。原生组件变化后仍可能需要单独适配。
- 若仅装备相关检查失败，保留原生界面的本地档案管理，暂停穿戴读取和换装。若原生界面检查失败，且卫月仍能加载插件并提供所需接口，则提供本地只读列表。

同一安装包已在卫月 15.0.4.2 和两份 15.0.4.3 构建上通过离线加载检查。游戏内窗口操作、换装和重登仍待实机验证。

[安装包](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.7.0/GearSetNative.zip) · [对应源码](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.7.0/GearSetNative-1.3.7.0-source.zip) · [SHA-256](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.3.7.0/SHA256SUMS.txt)

作者 TheFuckWorld。插件及修改组件依 GNU AGPL v3 分发，许可和来源见安装包内的 LICENSE-AGPL-3.0.txt 和 SOURCE_CN.txt。
