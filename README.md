<div align="center">

# MimiCat

你敲一个键，桌边的小猫也伸爪敲一下。

<img src="./MimiCat.png" width="800" alt="暹罗猫伸爪握鼠标，美短虎斑歪头微笑，黑猫正敲下 Q 键">

**[下载 MimiCat.dmg](https://github.com/yuzuleung/MimiCat/releases/latest/download/MimiCat.dmg)**　·　[版本记录与文件校验](https://github.com/yuzuleung/MimiCat/releases)　·　[反馈问题](https://github.com/yuzuleung/MimiCat/issues)

[v2.1.1](https://github.com/yuzuleung/MimiCat/releases/tag/v2.1.1)　·　macOS 12 及以上　·　Apple 芯片和 Intel　·　中文 / 日本語 / English

</div>

**2.1.1 更新**　小猫的外观和互动方式保持不变。安装包比 2.1 小约 4.5%，小猫打字时也省去了反复测量键盘文字的步骤。从 2.1 更新时，先退出 MimiCat，再替换「应用程序」里的旧版。如果键盘没有反应，请看下方的「常见问题」。

## 领一只回桌面

1. 下载上方的 **MimiCat.dmg**，双击打开。把 **MimiCat** 拖进 **Applications（应用程序）**，然后推出磁盘映像。
2. 从「应用程序」打开 MimiCat。第一次可以选 **Not now**，先移动鼠标或触控板，看小猫伸爪操作自己的鼠标。
3. 右键点小猫，或点菜单栏里的 🐾。从 **Language → 中文** 切换界面语言，从 **Choose a cat** 挑选暹罗猫、美短虎斑或黑猫。

> **首次打开时请留意**　当前版本使用本地签名，未经 Apple Developer ID 签名和公证。若 macOS 提示无法验证开发者，请先确认下载来源和版本页的 SHA-256。只有在信任这个版本时，才按 [Apple 的说明](https://support.apple.com/zh-cn/102445) 在「系统设置 → 隐私与安全性」中为 MimiCat 选择「仍要打开」。如果文件损坏、校验不符或系统报告恶意软件，请停止安装。

## 让它跟着你打字

在 🐾 菜单中点 **Enable keyboard interaction…（开启键盘互动）**。在 Mac 的「系统设置 → 隐私与安全性 → 输入监控」中允许 **MimiCat**，按系统提示退出并重新打开。macOS 12 可在「系统偏好设置 → 安全性与隐私 → 隐私」里找到这项设置。[查看 Apple 的权限说明](https://support.apple.com/zh-cn/guide/mac-help/mchl4cedafb6/mac)

打开备忘录，按一下 **Q**。小猫会低头看向 Q，伸爪敲下去，键帽也会弹起来。

<div align="center">
  <img src="./marks.gif" width="43%" alt="输入问号、感叹号和省略号时，小猫露出不同的表情">
  <img src="./mood.gif" width="43%" alt="美短被点了三下脑袋，生气后又被摸开心了">
</div>

| 试试看 | 小猫的反应 |
| --- | --- |
| 按下 `Shift + /` 或 `Shift + 1` | 歪头疑惑，或者吃一惊 |
| 连敲三次句号，或按 `Option + ;` | 脑袋旁边逐个冒出三个点 |
| 把光标放到它身上，慢慢左右移动 | 顺着手的方向蹭一蹭，摸得又快又久就会大笑 |
| 快速点三下脑袋 | 它会闹脾气。轻轻摸几秒就能哄好 |
| 让键盘和鼠标休息 30 秒 | 它会闭眼打盹，等你回来 |

小键盘按美式 QWERTY 的物理键位响应。粘贴文字、输入法候选词和自定义键位可能不会触发表情。

## 调到刚刚好

直接拖动小猫就能换位置。在 **Cat size（小猫大小）** 中拖动滑块，猫和键盘会一起缩放，范围为 **30% 到 130%**。下次打开时，它会记住位置、大小、猫咪和语言。如果找不到小猫，点 🐾 → **Bring cat back**。

## 键盘隐私

开启输入监控后，MimiCat 可以感知其他应用中的按键。动画只在本机使用物理键位、组合键和指针动作。应用不读取输入框里的文字，不保存按键历史，也不联网。

**默认会短暂显示你按下的键。** 共享屏幕或录制视频前，建议打开 **Privacy mode (hide keys)**，隐藏按键名称、键位高亮和标点反应。要停止接收键鼠事件，选择 **Pause interaction**，或在系统设置中撤销权限。

## 常见问题

**鼠标能动，打字没反应？** 先在普通文本框中试一下，确认互动没有暂停。密码框或系统安全输入可能暂时阻止键盘联动。更新后如果仍无反应，可在「输入监控」中移除旧的 MimiCat，重新添加「应用程序」里的新版本，再退出并重新打开。

**如何更新或卸载？** 先从 🐾 选择 **Quit MimiCat**。更新时用新版本替换原应用。卸载时将 MimiCat 移到废纸篓，并从「输入监控」中移除它。

---

MimiCat 为闭源软件，欢迎下载安装使用。此仓库只提供使用说明、预览和编译好的应用。安装请选 Releases 中的 **MimiCat.dmg**，GitHub 自动生成的 Source code 压缩包只包含本页说明和预览文件。
