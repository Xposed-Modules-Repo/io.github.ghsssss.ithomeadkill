# IT之家去广告

隐藏 IT之家 App（`com.ruanmei.ithome`）中各类广告与干扰内容。

## 功能

- 隐藏信息流角标广告卡
- 隐藏置顶卡
- 隐藏事件日历卡
- 隐藏 WebView 推广卡（如"无门槛红包"倒计时）

## 使用

需要 Root + LSPosed。安装后在 LSPosed 中启用本模块并勾选 IT之家作用域，强制停止 IT之家后重新打开。

## 说明

IT之家信息流广告由自家广告引擎下发（不走第三方广告 SDK 客户端渲染），本模块通过视图级拦截实现：识别广告卡片特征（角标文字 / 卡片根 resource-id），将卡片高度置零，不留空位；卡片被复用为普通内容时自动恢复。

- 项目主页：https://github.com/ghsssss/ITHomeAdKill
- 反馈：https://github.com/ghsssss/ITHomeAdKill/issues
