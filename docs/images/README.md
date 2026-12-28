[喵译首页](../../README.md)　·　[技术架构](../architecture.md)　·　[下载 4.3.4](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.4)

# 在桌面上用喵译

大小调节图来自 4.3.4 的设置窗口。短语和复制示例保留了 4.3.3.1 的实际控件，其他图片也保留了早期版本的语种切换、语言包页面和动画。部分旧图只有两档取词范围，当前版本增加了「智能」。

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

按 **Ctrl + Alt + H** 开启悬停。旧版截图只演示一次复制完整译文。4.3.3.1 还可在卡片内拖选原文或译文、双击选词。看到「复制所选」时复制选区，取消选择后再点「复制」即可复制整段译文。

| <img src="fish.png" width="78" alt="透明鱼骨悬浮球"> | <img src="finder.png" width="88" alt="拖动鱼骨，识别命中时出现水波"> | <img src="wave.png" width="88" alt="悬停识别水波"> |
| :---: | :---: | :---: |
| 单击鱼骨打开面板 | 看到水波后松手取词 | 悬停时出现水波，等待译文 |

鱼骨和悬停共用「单词 / 智能 / 整句」。在卡片内临时换范围，不会更改下一次取词的设置。拖到空白处松手可停放鱼骨。要把鱼骨放在文字上又不触发翻译，可以用右键或按住 Ctrl 拖动。

<a id="settings"></a>
## 从齿轮进入设置

按 **F1**，分别点「小猫大小」和「鱼骨大小」一行的 **−** 或 **+**。下图里，小猫保留 70%，鱼骨缩小到 50%。点击右侧的「还原」只会恢复同一行的大小。也可以右键小猫或鱼骨直接选比例。

<p align="center"><img src="sizes-4.3.4.png" width="450" alt="4.3.4 常用设置，小猫大小 70%，鱼骨大小 50%，每项各有减小、增大和还原按钮"></p>

用 **Ctrl + Alt + H** 关闭悬停翻译时，鱼骨会按上次保存的大小重新出现。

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

右键小猫或鱼骨也能切换悬停翻译和取词范围。新版在这个子菜单中增加了「智能」。收起主面板后，仍可用桌面工具。

## 小猫的日常

| 打盹 | 喂食 | 吃饱了 | 翻译完成 |
| :---: | :---: | :---: | :---: |
| <img src="nap.png" width="174" alt="小猫打盹"> | <img src="bite.png" width="174" alt="小猫吃鱼骨"> | <img src="fed.png" width="174" alt="小猫吃饱后的回应"> | <img src="kitten.png" width="174" alt="翻译完成后弹出对话气泡"> |
| 移回指针唤醒 | 拖到嘴边松手 | 鱼骨回到原位 | 点气泡复制面板译文 |

## 检查更新

<img align="right" src="update-menu.png" width="222" alt="软件更新菜单中的手动检查、本地安装及两个自动更新选项">

点「设置 → 软件更新」，也可以右键系统托盘图标打开「软件更新」。默认会检查新版本，安装前先询问。要手动导入 [4.3.4 签名更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.4/MiaoTranslate-4.3.4-update.zip)，请在 4.0 至 4.3.3.2 中选择「从本地更新包安装」，直接选 ZIP。

[查看版本兼容和升级说明](../../README.md#download)　·　[了解签名校验和失败恢复](../architecture.md#updates)
