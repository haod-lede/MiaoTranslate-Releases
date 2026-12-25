[喵译首页](../../README.md)　·　[技术架构](../architecture.md)　·　[下载 4.3.2](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.2)

# 在桌面上用喵译

语言选择与重译示例来自 4.3.2 的实际窗口控件。设置首页和语言包页使用 4.3.0 的控件与示例背景，其余动画、单词与整句对比和桌面菜单沿用 4.2.0 的演示画面。

点击或拖动底部的玻璃滑条，松开时切换模式。按住滑条时按 Esc 可以取消这次操作。

<p align="center">
  <img src="motion.gif" width="790" alt="水珠高光滑到选中的位置，鱼骨移动时游动，找到文字才出现水波">
</p>

<a id="direction"></a>
## 在卡片上从英语换到日语

| 面板收起时的鱼骨结果 | 换成日语后的悬停结果 |
| :---: | :---: |
| ![鱼骨默认中译英，可点击英语、复制或面板](direction-fish.png) | ![悬停卡片用同一原文重译为日语](direction-japanese.png) |

点卡片上方 **英语 ⌄**，输入 `ja` 搜索，选 **日语**。再点 **日语 ⌄** 可换回英语，或在底部 **恢复默认**。悬停和鱼骨共用这项选择，按原文语种分别记忆。

<p align="center">
  <img src="direction-choices.png" width="360" alt="目标语言列表。顶部搜索语言名称或缩写，底部恢复默认英语">
</p>

[试试不同语言分别记忆](../translation.md#direction)　·　[查看卡片重译流程](../architecture.md#direction)

## 从看见文字到复制译文

| 单词 | 整句 |
| :---: | :---: |
| ![单词 cat 译为猫](word.png) | ![完整句子的译文为小猫坐在窗边。](sentence.png) |
| 指向具体的词，结合上下文查义 | 以标点和上下文确定句子边界 |

按 **Ctrl + Alt + H** 开启悬停。只有在卡片显示 **Ctrl + C** 时，这组按键才用于复制悬停译文。按下后得到译文本身，不含语种和标题。卡片上的「复制」也可以直接点击。

| <img src="fish.png" width="78" alt="透明鱼骨悬浮球"> | <img src="finder.png" width="88" alt="拖动鱼骨，识别命中时出现水波"> | <img src="wave.png" width="88" alt="悬停识别水波"> |
| :---: | :---: | :---: |
| 单击鱼骨打开面板 | 看到水波后松手取词 | 悬停时出现水波，等待译文 |

鱼骨和悬停共用「单词 / 整句」。拖到空白处松手可停放鱼骨。要把鱼骨放在文字上但不翻译，可以用右键或按住 Ctrl 拖动。

<a id="settings"></a>
## 从齿轮进入设置

按 **F1** 或点右上角齿轮。把鼠标移进说明页，用滚轮、PgUp 或 PgDn 上下查看，按 Esc 返回。

<table>
  <tr>
    <th>设置</th><th>快捷键</th><th>桌面交互</th>
  </tr>
  <tr>
    <td width="33%"><img src="settings.png" alt="背景透明度、悬停复制、中英整句增强和软件更新"></td>
    <td width="33%"><img src="shortcuts.png" alt="按使用场景分组的当前快捷键"></td>
    <td width="34%"><img src="desktop-guide.png" alt="滚动阅读桌面操作和喂食说明"></td>
  </tr>
</table>

### 中英整句增强

| 安装前 | 安装后 |
| :---: | :---: |
| <img src="sentence-pack.png" width="360" alt="查看模型许可，用户勾选确认后可下载或本地导入"> | <img src="sentence-verified.png" width="360" alt="语言包已安装，可以在本机校验并试译"> |
| 阅读许可后，选择下载或本地导入 | 点「校验并试译」检查本机组件 |

基础版无需安装此包也能使用。[查看中英整句指南](../translation.md)

### 桌面菜单

<p align="center">
  <img src="desktop-menu.png" width="695" alt="右键小猫，展开取词范围子菜单，选择单词或整句">
</p>

右键小猫或鱼骨也能切换悬停翻译和取词范围。收起主面板后，仍可用桌面工具。

## 小猫的日常

| 打盹 | 喂食 | 吃饱了 | 翻译完成 |
| :---: | :---: | :---: | :---: |
| <img src="nap.png" width="174" alt="小猫打盹"> | <img src="bite.png" width="174" alt="小猫吃鱼骨"> | <img src="fed.png" width="174" alt="小猫吃饱后的回应"> | <img src="kitten.png" width="174" alt="翻译完成后弹出对话气泡"> |
| 移回指针唤醒 | 拖到嘴边松手 | 鱼骨回到原位 | 点气泡复制面板译文 |

## 检查更新

<img align="right" src="update-menu.png" width="222" alt="软件更新菜单中的手动检查、本地安装及两个自动更新选项">

点「设置 → 软件更新」，也可以右键系统托盘图标打开「软件更新」。默认会检查新版本，安装前先询问。要手动导入 [4.3.2 签名更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.2/MiaoTranslate-4.3.2-update.zip)，请在 4.0 及之后的旧版中选择「从本地更新包安装」，直接选 ZIP。

[查看版本兼容和升级说明](../../README.md#download)　·　[了解签名校验和失败恢复](../architecture.md#updates)
