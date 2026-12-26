<p align="center">
  <img src="docs/images/kitten.png" width="124" alt="喵译的小猫和“译好啦，喵！”气泡">
</p>

<h1 align="center">喵译 · MiaoTranslate</h1>

<p align="center">
  <strong>给 Windows 桌面养一只会翻译的小猫</strong><br>
  鼠标指向单词，喵译会结合上下文找出常见短语。读完一句，还能只复制你选中的几个字。<br>
  Windows 10 / 11 x64　·　离线翻译与屏幕识别　·　个人非商业试用
</p>

<p align="center">
  <a href="https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.3.1/MiaoTranslate-4.3.3.1-Win-x64-Offline.zip"><strong>下载 4.3.3.1 完整离线版</strong></a>　·　
  <a href="#download">下载与升级</a>　·　
  <a href="docs/translation.md#smart">取词与复制</a>　·　
  <a href="docs/architecture.md">技术架构</a>
</p>

## 4.3.3.1 里的 *take off* 有两种读法

在 **The plane will take off at noon.** 里，*take off* 是「起飞」。换成 **Please take off your coat.**，它就成了「脱下」。把鼠标停在 **take** 上，卡片会标出一起读的词，并显示帮助判断词义的线索。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/smart-flight.png" width="380" alt="卡片高亮 take off，显示语境 plane 和中文释义起飞"><br>
      <strong>查短语</strong>　看这两个词在句子里的意思
    </td>
    <td align="center" width="50%">
      <img src="docs/images/selected-card.png" width="380" alt="整句译文是飞机将在中午起飞，选中中午后按钮显示复制所选"><br>
      <strong>取两个字</strong>　选中「中午」，只复制这两个字
    </td>
  </tr>
</table>

1. **选「智能」**　打开主面板，在底部滑条右上方选择「智能」。首次安装默认选中「智能」，升级会沿用原来的范围。
2. **指向文字**　按 **Ctrl + Alt + H** 开启悬停，或拖动鱼骨到文字上，看到水波后松手。常用短语有明确线索时会优先显示，其他情况先查单词。
3. **切换和复制**　点卡片上的「整句」看完整译文。拖选原文或译文，也可以双击选词。点「复制所选」或按 **Ctrl + C**。没有选区时点「复制」可取走整段译文。

[查看新版界面](docs/images/README.md#smart)　·　[试试中间隔着几个词的短语](docs/translation.md#smart)　·　[了解如何选义](docs/architecture.md#smart)

<a id="download"></a>
## 下载与升级

### 4.3.3.2 预览版 · 单独调整鱼骨和小猫

打开翻译面板，按 **F1**，在「鱼骨大小」和「小猫大小」旁分别点 **−** 或 **+**。也可以右键悬浮球或小猫，直接选 **40%～100%**。两项大小分别保存，点「还原」只恢复这一项。

按 **Ctrl + Alt + H** 关闭悬停翻译时，鱼骨会立即出现，继续使用你选的大小。拖动取词时，准星和识别范围保持原样。快捷键以设置页显示为准。

[下载 Windows x64 预览更新包（约 8.2 MB）](https://github.com/haod-lede/MiaoTranslate-Releases/raw/main/preview/4.3.3.2/MiaoTranslate-4.3.3.2-Win-x64-preview.zip) · 适用于下方的 **4.3.3.1 完整离线版**。

1. 保存面板文字，从托盘退出喵译。复制一份 4.3.3.1 的完整程序目录，保留原目录以便回退。
2. 核对压缩包的 SHA-256，解压到副本中，替换 `MiaoTranslate.exe`、`README.md` 和 `checksums.json`。
3. 双击副本里的 `MiaoTranslate.exe`，在设置里确认显示 **v4.3.3.2**。若要回退，退出预览版后运行原目录的喵译。

这是手动安装的预览包，未使用正式更新签名，无法在「软件更新」中导入。正式版和自动更新通道保持不变。

SHA-256 为 `b9b2b47bd37bb2aba88b89e6b4d2bd5ebb8b2f1b154ca22c6598c3eb1be80f2a`。

### 4.3.3.1 正式版

| 使用场景 | 下载 | 操作 |
| --- | --- | --- |
| 第一次使用 | [完整离线版 · 约 953 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.3.1/MiaoTranslate-4.3.3.1-Win-x64-Offline.zip) | 全部解压到可写目录，双击 `MiaoTranslate.exe`。包含基础模型、运行环境、OCR 和词典 |
| 正在用 4.0 至 4.3.2 | [签名更新包 · 约 8.3 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.3.1/MiaoTranslate-4.3.3.1-update.zip) | 先保存面板文字，在「设置 → 软件更新」检查更新。若无法连接 GitHub，用「从本地更新包安装」直接选 ZIP，无需解压 |
| 仍在用 3.9 | [同一个更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.3.1/MiaoTranslate-4.3.3.1-update.zip) | 先从托盘退出并备份原目录，核对 SHA-256 后把更新包解压到原程序目录，替换同名文件 |
| 希望电脑上的 AI 协助安装 | [AI 安装包 · 约 43.7 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.3.1/MiaoTranslate-4.3.3.1-Win-x64-AI.zip) | 全部解压后让助手阅读 `START_HERE.md`。首次安装还需从 Hugging Face 和 PyPI 下载约 1.05 GB |

**升级时看到 4.3.3？** 旧版更新器只认三段版本号。它拿到的是同一份签名更新包，安装后在「设置 → 软件更新」核对 **4.3.3.1**。用过本地预览版 4.3.3.0 的用户请把完整离线版解压到新目录运行。已经显示 4.3.3.1 的用户无需重装。

更新会保留原目录中的个人设置和已安装的中英整句增强包。基础翻译和屏幕取词在本机完成，软件检查更新时会访问 GitHub。

[核对 SHA-256](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.3.1/SHA256SUMS.txt)　·　[4.3.3.1 更新说明](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.3.1)　·　[历史版本](https://github.com/haod-lede/MiaoTranslate-Releases/releases)

- **运行环境**　Windows 10 / 11 x64、.NET Framework 4.8、[Visual C++ x64 运行库](https://aka.ms/vc14/vc_redist.x64.exe)。建议预留 3 GB，保留 `model`、`runtime`、`src` 和主程序的相对位置。
- **可选语言包**　中英整句增强需另下载约 1.07 GB，建议额外预留 1.3 GB。仅在用户确认后安装，支持暂停续传和本地导入。[模型许可](https://huggingface.co/tencent/HY-MT1.5-1.8B-GGUF/blob/265b2e615a7dc9b06c435dc878829ad99a512ba2/License.txt)有适用地区限制，请先阅读。
- **仓库内容**　这里提供发行版、说明和配图。GitHub 的 **Code → Download ZIP** 和 **Source code** 只含仓库文件。运行程序请从上方选择安装包。

## 指向哪里，就读哪里

| 你想做什么 | 怎么操作 |
| --- | --- |
| 只查一个词 | 主面板选「单词」。指向 *Please turn the volume down.* 里的 **volume**，查到「音量」 |
| 查分开的搭配 | 选「智能」，指向 **turn** 或 **down**。卡片分别标出两个词，结合 **volume** 显示「调低」 |
| 看完整句子 | 在卡片上点「整句」。卡片只显示当前可用的范围，切换一次不会改变下次取词的设置 |
| 让中文译成日语 | 点卡片顶端的目标语言，搜索 `ja`，选「日语」。下次读中文仍译成日语，英语的方向不受影响 |
| 回到默认方向 | 点目标语言列表底部的「恢复默认」。面板在自动检测、智能互译时，中文默认译成英语，外语默认译成简体中文 |

<p align="center">
  <img src="docs/images/smart-split.png" width="376" alt="turn 和 down 分开高亮，语境为 volume，译为调低">
  <img src="docs/images/direction-japanese.png" width="376" alt="从英语切换到日语的卡片示例，今天天气真好译为今日は天気が良い。">
</p>

**复制快捷键**　卡片显示 **Ctrl + C** 提示时，鼠标停在取词点就可以复制译文。进入卡片选中文字后优先复制所选。在齿轮设置里关闭「悬停复制」，仍可点按钮复制。搜索语言或等待重译时会暂停悬停快捷键。[查看卡片换语言和复制说明](docs/translation.md#direction)

同一个词在一句话里也可能有两种意思。试着依次指向 I will **book** a room and read a **book**. 中的两个 **book**。第一个是「预订」，第二个是「书」。[看看喵译怎样借助上下文选义](docs/architecture.md#book)。

## 让上文帮你选对词义

**Please do not send the draft until I confirm the figures.** 这句话里的 *draft* 是什么？把它放在第二行，只改第一行，喵译会给出不同的答案。

| 第一行写什么 | 基础离线版对第二行的实际译文 |
| --- | --- |
| The annual report is nearly complete. | 在我确认数字之前，请不要发送**草稿**。 |
| The accountant is arranging a bank payment. | 在我确认数字之前，请不要发送**汇票**。 |

- **从 PDF 或邮件粘贴**　喵译会尝试把断在两行的句子拼起来翻译，再按译文分行。两个话题之间留一个空行，前一段的语境就不会带到下一段。
- **在屏幕上取词**　悬停和鱼骨优先看当前句，必要时参考同一栏可见的前一句。参考用的前文不会附在译文里。
- **读英文截止日期**　*by Friday* 可以包含周五，*before Friday* 要在周五之前。时间、金额和合同条款请对照原文核实。

[复制两组例句亲自试试](docs/translation.md#context)　·　[查看中英整句增强的安装方式](docs/translation.md#setup)

## 桌面上的三种用法

<p align="center">
  <img src="docs/images/motion.gif" width="790" alt="点击透明滑条切换桌面模式，鱼骨游到文字上后展开水波">
</p>

- **桌面小猫**　单击互动，双击打开面板。鼠标移开会打盹。翻译完成后点小猫的气泡，可复制面板译文。
- **鱼骨取词**　把鱼骨拖到文字上，看到水波再松手。拖到空白处能停放，用右键或按住 Ctrl 拖动可只换位置。也可以把鱼骨喂给小猫。
- **悬停翻译**　停在文字上就能看译文。开启后鱼骨暂时隐藏，关闭后恢复之前的显示设置。鱼骨和悬停共用「单词 / 智能 / 整句」设置。悬停翻译保留面板草稿。

按 **F1** 或点右上角齿轮打开设置。这里可以调背景透明度、开关悬停复制和管理软件更新。「中英整句增强」「快捷键」和「桌面交互」都可上下滚动，按 Esc 逐级返回。[查看设置和桌面菜单](docs/images/README.md#settings)

| 默认按键 | 功能 |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>M</kbd> | 显示并唤醒小猫 |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> | 开关悬停翻译 |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> | 有选区时复制所选。在显示快捷键的悬停卡片上，无选区时复制整段译文 |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | 翻译面板里的文字 |
| <kbd>Ctrl</kbd> + 滚轮 | 在面板内调整背景透明度 |
| <kbd>Esc</kbd> | 返回上一级，或收起主面板。完全退出请用托盘菜单 |

全局快捷键被其他程序占用时，请到「设置 → 快捷键」查看实际组合。

## 离线、更新与使用范围

- **本地处理**　取词时只读取指针附近的小块画面，不保存截图或翻译历史。收起面板仍保留当前文字，点垃圾桶图标可清空。卡片记住的语言偏好只含语言代码。
- **更新可选**　默认会从 GitHub 检查版本，安装前先询问。「空闲时自动安装」可单独开启。需完全离线时，在「软件更新」关闭自动检查并跳过在线下载。更新会重启程序，请先保存当前文字。
- **语言覆盖**　面板提供 202 个语言、方言和文字变体选项。自动检测和屏幕识别覆盖其中一部分。遇到混排、同形词或小字号，可指定源语言或改用面板输入。重要译文请人工复核。

## 技术与资源

[技术架构](docs/architecture.md) 从一次取词讲起，说明如何定位字符、判断短语、缓存同一张卡片的译文，以及如何校验和恢复更新。[查看架构图](docs/images/architecture.svg)　·　[交互图集](docs/images/README.md)　·　[发行版验证和已知限制](docs/architecture.md#verify)

主模型为 [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M)，随包附 CC BY-NC 4.0 许可。可选增强使用 [HY-MT1.5-1.8B 的第三方量化版](https://huggingface.co/mradermacher/HY-MT1.5-1.8B-GGUF/blob/5ac5963516752d22fd3955e19500cb9268be3f7f/HY-MT1.5-1.8B.IQ4_XS.gguf) 和 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/b13683)。两者独立下载，原文和屏幕图像不随下载发送。组件许可和来源见程序目录内的 `README.md`、`model/SOURCES-*.md` 及 `src/hy_sources.txt`。喵译由 haod-lede 独立发布，腾讯未参与、赞助或背书。
