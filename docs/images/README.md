[喵译首页](../../README.md)　·　[使用指南](../translation.md)　·　[技术架构](../architecture.md)　·　[下载 4.3.8](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.8)

# 喵译 4.3.8 界面与操作图集

[换毛与互动](#kitten)　·　[翻译弹窗](#popup)　·　[快捷翻译](#quick)　·　[小猫与鱼骨](#settings)　·　[桌面菜单](#menus)　·　[取词和复制](#smart)　·　[切换语言](#direction)　·　[检查更新](#updates)

主面板、翻译弹窗、快捷翻译、设置和右键菜单使用 4.3.8 正式版的界面与示例文字。各组截图采用不同的大小与透明度，方便看清变化。短语和复制示例沿用 4.3.3.1 的实际界面。部分早期动画只有两档取词范围，当前版本还可选择「智能」。

<a id="kitten"></a>
## 从面板到换毛只要点一下

| 面板底栏 | 小猫换毛 |
| :---: | :---: |
| [![原文和译文仍在，面板底栏左侧是桌面小猫](wardrobe-entry.png)](wardrobe-entry.png) | [![小猫换毛页面选中了雾蓝布偶，当前追逐频率为偶尔](wardrobe-page.png)](wardrobe-page.png) |
| 单击左下角 **桌面小猫**。图里正在用鱼骨取词 | 点选品种和颜色，按 **Esc** 返回，鱼骨模式不变 |

### 四种品种，六种毛色

[![小猫外观对照表。每一行是一个品种，每一列是一种毛色](kitten-coats.png)](kitten-coats.png)

按 **F1 → 小猫与互动** 也能进入。右键小猫的「小猫与互动」旁会显示当前品种。

| 默认的杏橘田园猫 | 换成银白布偶 |
| :---: | :---: |
| [![小猫与互动页选中田园猫和杏橘](kitten-default.png)](kitten-default.png) | [![同一页面选中布偶和银白](kitten-settings.png)](kitten-settings.png) |

### 看它从趴下到伸懒腰

[![四个品种的趴下、打盹、伸懒腰、摸摸头、喂小鱼干和追鱼骨动作对照](kitten-actions.png)](kitten-actions.png)

在换毛页可先点动作按钮试一遍。真正追逐时要收起面板，让两个桌面工具在同一屏幕展开。希望它待在原地，可以选「关闭」。[摸头、喂食和作息说明](../translation.md#kitten)　·　[查看右键菜单](#menus)

<a id="popup"></a>
## 同一段译文，换两种背景看看

在喵译面板按 **F1 → 翻译弹窗**。下图左右两边都是默认的「自适应 · 20%」。点预览右上角的按钮，页面背景和译文卡配色会一起改变。点击任意截图可查看原图。

<table>
  <tr>
    <td width="50%" align="center"><a href="popup-day.png"><img src="popup-day.png" width="348" alt="浅色示例背景上显示深色译文卡，背景磨砂与强化边框和阴影已开启"></a><br>浅色背景 · 深色卡片</td>
    <td width="50%" align="center"><a href="popup-night.png"><img src="popup-night.png" width="348" alt="深色示例背景上显示浅色译文卡，透明度仍是 20%"></a><br>深色背景 · 浅色卡片</td>
  </tr>
</table>

### 在译文上直接调

<table>
  <tr>
    <td width="50%" align="center"><a href="popup-dark-result.png"><img src="popup-dark-result.png" width="348" alt="深色截图翻译卡显示一个关于小猫的例句和译文"></a><br>框选整句，查看原文和译文</td>
    <td width="50%" align="center"><a href="popup-light-hover.png"><img src="popup-light-hover.png" width="348" alt="浅色悬停卡高亮 cat，译文是猫，上方可切换单词、短语、整句"></a><br>悬停在 cat 上，查看单词释义</td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><a href="popup-wheel.png"><img src="popup-wheel.png" width="348" alt="弹窗左上角临时显示透明度 25%"></a><br>按住 Ctrl 向上滚一格，从 20% 调到 25%</td>
    <td width="50%" align="center"><a href="popup-picker.png"><img src="popup-picker.png" width="348" alt="目标语言列表中显示搜索和按原文语种记忆选择的入口"></a><br>选择目标语言时，列表透明度最多为 20%</td>
  </tr>
</table>

**背景文字太抢眼时，按住 Ctrl 向下滚。** 弹窗可以调到完全不透明。点「恢复默认」会恢复自适应配色、20% 透明度、背景磨砂、强化边框和阴影。面板、小猫和鱼骨的外观保持原样。

[按场景选设置](../translation.md#popup)　·　[查看取色和配色流程](../architecture.md#popup)

<a id="quick"></a>
## 开启悬停，再框住两行文字

| ① 找到「快捷翻译」 | ② 打开悬停翻译 | ③ 确认悬停已开启 |
| :---: | :---: | :---: |
| [![设置首页中的快捷翻译](settings.png)](settings.png) | [![截图快捷键、直接框选、划词翻译和双按复制四个开关](quick-settings.png)](quick-settings.png) | [![悬停已开启，中间的按钮变为关闭悬停，回到鱼骨](quick-hover.png)](quick-hover.png) |
| 在主面板按 **F1** | 点「开启悬停翻译」 | 看见「关闭悬停，回到鱼骨」就可以去框选了 |

| 按住左键，沿对角线拖出矩形 | 松开鼠标，读译文 |
| :---: | :---: |
| [![浅绿色框内是 Please close the door. 和 Good morning!](quick-frame.png)](quick-frame.png) | [![截图翻译卡片显示请关闭门和早上好](quick-ocr.png)](quick-ocr.png) |
| 上下各留一点空白，把字框完整 | 点目标语言可以重译。点「放入面板」继续编辑 |

### 图片会跟着鼠标跑时

<table>
  <tr>
    <td width="43%" align="center"><a href="panel.png"><img src="panel.png" width="355" alt="主面板原文框下方有截图翻译按钮"></a></td>
    <td width="57%">
      <p>点主面板原文框下方的「截图翻译」，也可以按 <strong>Ctrl + Alt + S</strong>。这时可以在图片上画框。</p>
      <a href="quick-manual.png"><img src="quick-manual.png" width="450" alt="手动截图出现拖动框选文字提示，提示右侧带关闭按钮"></a>
      <p>拖出有效矩形后面板才暂时让开。按 <strong>Esc</strong>、点鼠标右键、点提示旁的 <strong>×</strong> 或再按一次截图快捷键都能取消。</p>
    </td>
  </tr>
</table>

### 一句话或一个词

| 横向划词 | 双按复制 |
| :---: | :---: |
| 开启悬停后选中「今天的天气很好。」，点 <img src="quick-button.png" width="70" alt="翻译"> | 选中 **cat**，保持在同一窗口，按住 **Ctrl** 连按两次 **C** |
| [![划词结果，今天的天气很好译为 The weather today is very nice.](quick-selection.png)](quick-selection.png) | [![剪贴板翻译结果，cat 译为猫](quick-copy.png)](quick-copy.png) |

划词按钮依赖应用提供的选区。看不到按钮时，可以用双按复制或手动截图。[跟着示例练习](../translation.md#quick)　·　[查看快捷翻译的实现](../architecture.md#quick)

<a id="settings"></a>
## 小猫与鱼骨，各调各的

在翻译面板按 **F1**，或点右上角的齿轮。先在「常用设置」调大小，再点 **贴边与透明度**。下面两张图用不同数值展示了每个控件的作用，点击图片可以放大。

| 第一步，分别调整大小 | 第二步，决定放在哪里、多久淡化 |
| :---: | :---: |
| [![小猫大小 50%，鱼骨大小 60%，面板背景透明度 80%](sizes.png)](sizes.png) | [![小猫只开启自动贴边，鱼骨只开启五秒后淡化，两个工具的透明度也不同](comfort.png)](comfort.png) |
| 用 **−** 或 **+** 调整 40%～100%。点「还原」只恢复当前一行 | 透明度越高，图案越淡。靠近时恢复清晰。面板背景另行调节 |

### 收起后，从边缘找回来

按住 **Ctrl** 把工具拖到屏幕边缘，移开指针，约一秒后就能看到下面的图标。靠近图标可展开，按住 **Ctrl** 拖回屏幕中间可让它留在原地。四条边都可以停放，下图以底边为例。

| <img src="edge-ears.png" width="107" alt="贴在底边的一对猫耳"> | <img src="edge-fish.png" width="68" alt="贴在底边的小鱼骨"> |
| :---: | :---: |
| 小猫的「自动贴边」打开时 | 鱼骨的「自动贴边」打开时 |

### 快捷键与全屏免打扰

| 快捷键 | 桌面交互 | 全屏与退出 |
| :---: | :---: | :---: |
| ![快捷键页列出唤醒、悬停、截图和剪贴板操作](shortcuts.png) | ![怎样切换模式、喂食和贴边](desktop-guide.png) | ![桌面交互页下半部分的全屏免打扰和退出说明](desktop-guide-end.png) |

[快捷键页下半部分](shortcuts-panel.png)列出复制所选、切换滑条、调节透明度和设置翻页等操作。

临时按住组合键查词，松开即恢复。连续阅读用 **Ctrl + Alt + H**，关闭后恢复鱼骨。实际按键以「快捷键」页为准。按 **Esc** 返回。全屏时如需继续取词，可在「贴边与透明度」关闭「全屏免打扰」。

[跟着示例试一次](../translation.md#comfort)　·　[查看贴边和全屏判断](../architecture.md#comfort)

<a id="menus"></a>
### 桌面菜单

| 右键小猫 | 右键鱼骨 |
| :---: | :---: |
| <img src="desktop-menu.png" width="254" alt="小猫菜单新增喂小鱼干、小猫与互动，并保留大小和贴边等选项"> | <img src="fish-menu.png" width="254" alt="鱼骨菜单含截图翻译、大小、自动贴边和透明度与淡化"> |
| 快速调整小猫，或让它打个盹 | 快速调整鱼骨，或打开翻译面板 |

「大小」和「自动贴边」只改变当前工具。点「透明度与淡化」进入设置页。两边都有「截图翻译」，还可以开关悬停和切换取词范围。

<a id="smart"></a>
## 从一个短语到选中两个字

在主面板右下角选 **智能**。用鱼骨或悬停指向 *The plane will **take off** at noon.* 中的 **take**，卡片把两个词一起高亮。点 **整句** 可以直接读完整译文。

<table>
  <tr>
    <td width="49%" rowspan="2" align="center">
      <img src="panel.png" width="376" alt="喵译主面板中选中了智能取词和鱼骨取词">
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

单击「桌面小猫」打开换毛页，拖动滑块到最左边可只显示小猫。单击「鱼骨取词」或「悬停翻译」直接切换。下方是早期版本的拖动示例。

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

<table>
  <tr>
    <td width="48%" align="center"><a href="settings-version.png"><img src="settings-version.png" width="328" alt="软件更新右侧显示 v4.3.8.0"></a></td>
    <td width="52%" align="center">
      <img src="update-menu.png" width="260" alt="软件更新菜单中，自动检查已开启，空闲时自动安装已关闭"><br>
      <strong>自动检查</strong>会提示新版本。<br>要让程序在空闲时安装，请另开最后一项。
    </td>
  </tr>
</table>

按 **F1 → 软件更新**，也可以右键系统托盘图标打开「软件更新」。左图的中英整句增强已单独安装，未安装增强包也可以正常升级。

- **4.3.4 至 4.3.7 和 4.3.8 体验版**　直接检查更新，或导入 [4.3.8 签名更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.8/MiaoTranslate-4.3.8-update.zip)。
- **4.0 至 4.3.3.2**　先安装 [4.3.4 过渡版](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.4/MiaoTranslate-4.3.4-update.zip)，重启后再检查更新或导入 4.3.8 的签名包。

本地安装请选择「从本地更新包安装」，直接选择 ZIP。完成后查看版本号 **v4.3.8.0**。

[查看版本兼容和升级说明](../../README.md#download)　·　[了解签名校验和失败恢复](../architecture.md#updates)
