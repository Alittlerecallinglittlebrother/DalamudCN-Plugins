# 无限套装 1.4.1.0

国服 7.59 · 卫月 API 15 · 2027-01-01

## 在宏里切换已保存的套装

搭配 [Macro Shelf-A 0.9.7.1](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/tree/main/plugins/MacroShelfA) 使用。在宏编辑器里点「插入无限套装」，按编号、名称或职业选择。联动沿用当前角色已授权的一个原生专用槽，不必一直开着套装窗口。

## 改善首次换装和连续点击

- 登录后在空闲时分批预读装备，运行宏时优先读取本次要用的套装。预读不会移动物品、改写套装槽或改变穿戴。
- 遇到错误码 716（游戏正在读取数据）时，只在写入专用槽和发出换装请求之前限时复查。等级不足、缺件和其他穿戴限制仍会阻止换装。
- 手动连续点击时，只保留最后一次尚未提交的选择，最长等待 1.2 秒。宏请求最多等待 180 毫秒发出。已发出的整套换装不会自动重发。
- 输入 `/gearnative status` 可查看兼容性和最近一次换装的耗时。请在演出前排练，给相邻换装至少留出 1.2 秒。

从旧版升级时保留现有档案和专用槽授权。首次设置请使用闲置的原生套装，换装会更新该槽中的职业和装备。

[安装包](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.4.1.0/GearSetNative.zip) · [对应源码](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.4.1.0/GearSetNative-1.4.1.0-source.zip) · [SHA-256](https://github.com/Alittlerecallinglittlebrother/DalamudCN-Plugins/releases/download/GearSetNative-v1.4.1.0/SHA256SUMS.txt)

作者 TheFuckWorld。许可和组件来源见安装包内的 LICENSE-AGPL-3.0.txt 与 SOURCE_CN.txt。
