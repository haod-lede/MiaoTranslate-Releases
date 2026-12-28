[喵译首页](../../README.md)　·　[使用指南](../translation.md)　·　[技术架构](../architecture.md)　·　[下载 4.3.5](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.5)

# 喵译 4.3.5 界面与操作图集

[小猫与鱼骨](#settings)　·　[桌面菜单](#menus)　·　[取词和复制](#smart)　·　[切换语言](#direction)　·　[检查更新](#updates)

设置、快捷键、右键菜单与贴边图标来自 4.3.5 正式版。短语和复制示例沿用 4.3.3.1 的实际界面。部分早期动画只有两档取词范围，当前版本还可选择「智能」。

<a id="settings"></a>
## 小猫与鱼骨，各调各的

在翻译面板按 **F1**，或点右上角的齿轮。先在「常用设置」调大小，再点 **贴边与透明度**。下面两张图用不同数值展示了每个控件的作用，点击图片可以放大。

| 第一步，分别调整大小 | 第二步，决定放在哪里、多久淡化 |
| :---: | :---: |
| [![小猫大小 50%，鱼骨大小 60%，面板背景透明度 80%](settings.png)](settings.png) | [![小猫只开启自动贴边，鱼骨只开启五秒后淡化，两个工具的透明度也不同](comfort-4.3.5.png)](comfort-4.3.5.png) |
| 用 **−** 或 **+** 调整 40%～100%。点「还原」只恢复当前一行 | 透明度越高，图案越淡。靠近时恢复清晰。面板背景另行调节 |

### 收起后，从边缘找回来

按住 **Ctrl** 把工具拖到屏幕边缘，移开指针，约一秒后就能看到下面的图标。靠近图标可展开，按住 **Ctrl** 拖回屏幕中间可让它留在原地。四条边都可以停放，下图以底边为例。

| <img src="edge-ears.png" width="107" alt="贴在底边的一对猫耳"> | <img src="edge-fish.png" width="68" alt="贴在底边的小鱼骨"> |
| :---: | :---: |
| 小猫的「自动贴边」打开时 | 鱼骨的「自动贴边」打开时 |

### 快捷键与全屏免打扰

| 快捷键 | 桌面交互 | 全屏与退出 |
| :---: | :---: | :---: |
| ![显示小猫唤醒、常驻和临时悬停的快捷键](shortcuts.png) | ![怎样切换模式、喂食和贴边](desktop-guide.png) | ![桌面交互页下半部分的全屏免打扰和退出说明](desktop-guide-end.png) |

临时按住组合键查词，松开即恢复。连续阅读用 **Ctrl + Alt + H**，关闭后恢复鱼骨。实际按键以「快捷键」页为准。按 **Esc** 返回。全屏时如需继续取词，可在「贴边与透明度」关闭「全屏免打扰」。

[跟着示例试一次](../translation.md#comfort)　·　[查看贴边和全屏判断](../architecture.md#comfort)

<a id="menus"></a>
### 桌面菜单

| 右键小猫 | 右键鱼骨 |
| :---: | :---: |
| <img src="desktop-menu.png" width="254" alt="小猫菜单含小猫大小、自动贴边、透明度与淡化"> | <img src="fish-menu.png" width="254" alt="鱼骨菜单含鱼骨大小、自动贴边、透明度与淡化"> |
| 快速调整小猫，或让它打个盹 | 快速调整鱼骨，或打开翻译面板 |

「大小」和「自动贴边」只改变当前工具。点「透明度与淡化」进入设置页。两边都可以开关悬停和切换取词范围。

<a id="smart"></a>
## 从一个短语到选中两个字

在主面板右下角选 **智能**。用鱼骨或悬停指向 *The plane will **take off** at noon.* 中的 **take**，卡片把两个词一起高亮。点 **整句** 可以直接读完整译文。

<table>
  <tr>
    <td width="49%" rowspan="2" align="center">
      <img src="smart-controls.png" width="376" alt="喵译主面板中选中了智能取词和鱼骨取词">
    </td>
    <td width="51%" align="center">
      <img src="smart-flight.png" width="380" alt="take off 一起高亮，卡片用 plane 作为线索，译成起飞"><br>
      <strong>短语</strong>　从 plane 判断为「起飞」
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="smart-sentence.png" width="380" alt="切换到整句后，译文是飞机将在中午起飞。"><br>
      <strong>整句</strong>　继续使用刚才识别的原文
    </td>
  </tr>
</table>

| 只复制「中午」 | 识别分开的短语 |
| :---: | :---: |
| ![译文中选中了中午，按钮随之变成复制所选](selected-card.png) | ![turn 与 down 分段高亮，结合 volume 译为调低](smart-split.png) |
| 拖选这两个字，点「复制所选」或按 **Ctrl + C** | 指向 **turn** 或 **down** 看「调低」，指向 **volume** 则查「音量」 |

原文中的绿色高亮标出当前翻译范围。用鼠标拖出的蓝色选区才决定要复制的文字。[试试取词和选区复制](../translation.md#smart)　·　[了解识别和重译过程](../architecture.md#smart)

## 在桌面上切换模式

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

按 **Ctrl + Alt + H** 开启悬停。也可以按住 **Ctrl + Alt + 空格** 临时查看，松开回到原来的模式。旧图展示的是复制整段译文。现在还可以在卡片内拖选原文或译文、双击选词。按钮显示「复制所选」时会复制选区。

| <img src="fish.png" width="78" alt="透明鱼骨悬浮球"> | <img src="finder.png" width="88" alt="拖动鱼骨，识别命中时出现水波"> | <img src="wave.png" width="88" alt="悬停识别水波"> |
| :---: | :---: | :---: |
| 单击鱼骨打开面板 | 看到水波后松手取词 | 悬停时出现水波，等待译文 |

鱼骨和悬停共用「单词 / 智能 / 整句」。在卡片内临时换范围，不会更改下一次取词的设置。拖到空白处松手可停放鱼骨。要把鱼骨放在文字上又不触发翻译，可以用右键或按住 Ctrl 拖动。

## 中英整句增强

| 安装前 | 安装后 |
| :---: | :---: |
| <img src="sentence-pack.png" width="360" alt="查看模型许可，用户勾选确认后可下载或本地导入"> | <img src="sentence-verified.png" width="360" alt="语言包已安装，可以在本机校验并试译"> |
| 阅读许可后，选择下载或本地导入 | 点「校验并试译」检查本机组件 |

基础版无需安装此包也能使用。[查看中英整句指南](../translation.md)

## 小猫的日常

| 打盹 | 喂食 | 吃饱了 | 翻译完成 |
| :---: | :---: | :---: | :---: |
| <img src="nap.png" width="174" alt="小猫打盹"> | <img src="bite.png" width="174" alt="小猫吃鱼骨"> | <img src="fed.png" width="174" alt="小猫吃饱后的回应"> | <img src="kitten.png" width="174" alt="翻译完成后弹出对话气泡"> |
| 移回指针唤醒 | 拖到嘴边松手 | 鱼骨回到原位 | 点气泡复制面板译文 |

<a id="updates"></a>
## 检查更新

<img align="right" src="update-menu.png" width="222" alt="软件更新菜单中，自动检查已开启，空闲时自动安装已关闭">

按 **F1 → 软件更新**，也可以右键系统托盘图标打开「软件更新」。图中是默认设置，发现新版会提醒，安装前先询问。需要空闲时自动安装，可以单独打开最下面的开关。

- **4.3.4 和 4.3.5 体验版**　直接检查更新，或导入 [4.3.5 签名更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.5/MiaoTranslate-4.3.5-update.zip)。
- **4.0 至 4.3.3.2**　先安装 [4.3.4 过渡版](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.4/MiaoTranslate-4.3.4-update.zip)，重启后再检查更新或导入 4.3.5 的签名包。

本地安装请选择「从本地更新包安装」，直接选择 ZIP。完成后查看版本号 **v4.3.5.0**。

[查看版本兼容和升级说明](../../README.md#download)　·　[了解签名校验和失败恢复](../architecture.md#updates)
