<p align="center">
  <img src="docs/images/kitten.png" width="124" alt="喵译的小猫和“译好啦，喵！”气泡">
</p>

<h1 align="center">喵译 · MiaoTranslate</h1>

<p align="center">
  <strong>给 Windows 桌面养一只会翻译的小猫</strong><br>
  指向一个词，查它在这句话里的意思。点一下译文卡片，换一种语言读。<br>
  Windows 10 / 11 x64　·　离线翻译与屏幕识别　·　个人非商业试用
</p>

<p align="center">
  <a href="https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.2/MiaoTranslate-4.3.2-Win-x64-Offline.zip"><strong>下载 4.3.2 完整离线版</strong></a>　·　
  <a href="#download">下载与升级</a>　·　
  <a href="docs/translation.md#direction">卡片换语言</a>　·　
  <a href="docs/architecture.md">技术架构</a>
</p>

## 4.3.2 在译文卡片上换语言

**中文默认译成英语，外语默认译成简体中文。** 读到「今天天气真好。」时，想看日语怎么说？点卡片上方的 **英语 ⌄**，选 **日语**。喵译用同一句原文重译，鼠标不用再移回去。

<table>
  <tr>
    <td width="50%" align="center" rowspan="2">
      <img src="docs/images/direction-choices.png" width="374" alt="简体中文的目标语言列表，可以搜索日语，也可以恢复默认英语"><br>
      点选语言，或输入 <code>ja</code> 后按 Enter
    </td>
    <td width="50%" align="center">
      <img src="docs/images/direction-fish.png" width="374" alt="鱼骨取词卡片。今天天气真好。译成 The weather is really nice today."><br>
      鱼骨取词 · 默认中译英
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/direction-japanese.png" width="374" alt="悬停卡片。切到日语后，同一句中文译成今日は天気が良い。"><br>
      悬停翻译 · 切到日语后可复制译文
    </td>
  </tr>
</table>

按 **Ctrl + Alt + H** 开启悬停，或收起面板后把鱼骨拖到文字上。两种方式共用语言偏好。把中文改译日语后，下次读到中文仍会译成日语，读到英语仍默认译成简体中文。点列表底部的 **恢复默认** 可以取消当前原文语种的选择。[查看切换和重置方法](docs/translation.md#direction)

<a id="download"></a>
## 下载与升级

| 使用场景 | 下载 | 操作 |
| --- | --- | --- |
| 第一次使用 | [完整离线版 · 约 953 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.2/MiaoTranslate-4.3.2-Win-x64-Offline.zip) | 全部解压到可写目录，双击 `MiaoTranslate.exe`。包含基础模型、运行环境、OCR 和词典 |
| 正在用 4.0 至 4.3.1 | [签名更新包 · 约 8.3 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.2/MiaoTranslate-4.3.2-update.zip) | 先保存面板文字，在「设置 → 软件更新」检查更新。若无法连接 GitHub，用「从本地更新包安装」直接选 ZIP，无需解压 |
| 仍在用 3.9 | [同一个更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.2/MiaoTranslate-4.3.2-update.zip) | 先从托盘退出并备份原目录，核对 SHA-256 后把更新包解压到原程序目录，替换同名文件 |
| 希望电脑上的 AI 协助安装 | [AI 安装包 · 约 43.7 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.2/MiaoTranslate-4.3.2-Win-x64-AI.zip) | 全部解压后让助手阅读 `START_HERE.md`。首次安装还需从 Hugging Face 和 PyPI 下载约 1.05 GB |

更新会保留个人设置和已安装的中英整句增强包。基础翻译无需联网，软件检查更新时会访问 GitHub。

[核对 SHA-256](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.2/SHA256SUMS.txt)　·　[4.3.2 更新说明](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.2)　·　[历史版本](https://github.com/haod-lede/MiaoTranslate-Releases/releases)

- **运行环境**　Windows 10 / 11 x64、.NET Framework 4.8、[Visual C++ x64 运行库](https://aka.ms/vc14/vc_redist.x64.exe)。建议预留 3 GB，保留 `model`、`runtime`、`src` 和主程序的相对位置。
- **可选语言包**　中英整句增强需另下载约 1.07 GB，建议额外预留 1.3 GB。仅在用户确认后安装，支持暂停续传和本地导入。[模型许可](https://huggingface.co/tencent/HY-MT1.5-1.8B-GGUF/blob/265b2e615a7dc9b06c435dc878829ad99a512ba2/License.txt)有适用地区限制，请先阅读。
- **仓库内容**　这里提供发行版、说明和配图。GitHub 的 **Code → Download ZIP** 和 **Source code** 只含仓库文件。运行程序请从上方选择安装包。

## 读到哪个词，就翻译哪个词

按 <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> 开启悬停翻译。比如读到 *The little cat is sitting by the window.*，把鼠标放在 **cat** 上，在底部滑条上方切换「单词」和「整句」，就能看到两种结果。原来的草稿会留在翻译面板里。

<table>
  <tr>
    <td align="center" width="50%" rowspan="2">
      <img src="docs/images/panel.png" width="410" alt="喵译透明面板，英文例句译为小猫坐在窗边。">
    </td>
    <td align="center" width="50%">
      <strong>单词</strong><br>
      <img src="docs/images/word.png" width="355" alt="cat 的译文是猫，卡片显示 Ctrl + C"><br>
      看指针下这个词的意思
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>整句</strong><br>
      <img src="docs/images/sentence.png" width="355" alt="整句译文为小猫坐在窗边。"><br>
      看这个词所在的句子
    </td>
  </tr>
</table>

**卡片上出现 Ctrl + C 时，按一下就能复制译文。** 搜索语言、等待新译文、离开卡片与取词位置或关闭卡片时，喵译会释放这个快捷键。也可以点卡片上的「复制」。希望其他应用一直使用自己的复制快捷键，可以在齿轮设置里关闭「悬停复制」。

同一个词在一句话里也可能有两种意思。试着依次指向 I will **book** a room and read a **book**. 中的两个 **book**。第一个是「预订」，第二个是「书」。[看看喵译怎样借助上下文选义](docs/architecture.md#book)。

## 让上文帮你选对词义

**Please do not send the draft until I confirm the figures.** 这句话里的 *draft* 是什么？把它放在第二行，只改第一行，喵译会给出不同的答案。

| 第一行写什么 | 基础离线版对第二行的实际译文 |
| --- | --- |
| The annual report is nearly complete. | 在我确认数字之前，请不要发送**草稿**。 |
| The accountant is arranging a bank payment. | 在我确认数字之前，请不要发送**汇票**。 |

- **从 PDF 或邮件粘贴**　喵译会尝试把断在两行的句子拼起来翻译，再按译文分行。两个话题之间留一个空行，前一段的语境就不会带到下一段。
- **在屏幕上取词**　悬停和鱼骨会优先看当前句，必要时参考同一栏可见的前一句。复制的仍是你选中的词或句子的译文。
- **读英文截止日期**　*by Friday* 可以包含周五，*before Friday* 要在周五之前。时间、金额和合同条款请对照原文核实。

[复制两组例句亲自试试](docs/translation.md#context)　·　[查看中英整句增强的安装方式](docs/translation.md#setup)

## 桌面上的三种用法

<p align="center">
  <img src="docs/images/motion.gif" width="790" alt="点击透明滑条切换桌面模式，鱼骨游到文字上后展开水波">
</p>

- **桌面小猫**　单击互动，双击打开面板。鼠标移开会打盹。翻译完成后点小猫的气泡，可复制面板译文。
- **鱼骨取词**　把鱼骨拖到文字上，看到水波再松手。拖到空白处能停放，用右键或按住 Ctrl 拖动可只换位置。也可以把鱼骨喂给小猫。
- **悬停翻译**　停在文字上就能看译文。开启后鱼骨暂时隐藏，关闭后恢复之前的显示设置。鱼骨和悬停共用「单词 / 整句」范围。

按 **F1** 或点右上角齿轮打开设置。这里可以调背景透明度、开关悬停复制和管理软件更新。「中英整句增强」「快捷键」和「桌面交互」都可上下滚动，按 Esc 逐级返回。[查看设置和桌面菜单](docs/images/README.md#settings)

| 默认按键 | 功能 |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>M</kbd> | 显示并唤醒小猫 |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> | 开关悬停翻译 |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> | 在显示该提示的悬停卡片上复制译文 |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | 翻译面板里的文字 |
| <kbd>Ctrl</kbd> + 滚轮 | 在面板内调整背景透明度 |
| <kbd>Esc</kbd> | 返回上一级，或收起主面板。完全退出请用托盘菜单 |

全局快捷键被其他程序占用时，请到「设置 → 快捷键」查看实际组合。

## 离线、更新与使用范围

- **本地处理**　取词时只读取指针附近的小块画面，不保存截图或翻译历史。收起面板仍保留当前文字，点垃圾桶图标可清空。卡片记住的语言偏好只含语言代码。
- **更新可选**　默认会从 GitHub 检查版本，安装前先询问。「空闲时自动安装」可单独开启。需完全离线时，在「软件更新」关闭自动检查并跳过在线下载。更新会重启程序，请先保存当前文字。
- **语言覆盖**　面板提供 202 个语言、方言和文字变体选项。自动检测和屏幕识别覆盖其中一部分。遇到混排、同形词或小字号，可指定源语言或改用面板输入。重要译文请人工复核。

## 技术与资源

[技术架构](docs/architecture.md) 介绍屏幕取词如何判断翻译方向、切换目标语言，以及 WPF 桌面端如何协调本地进程，以及如何校验和恢复更新。[查看架构图](docs/images/architecture.svg)　·　[交互图集](docs/images/README.md)　·　[发行版验证](docs/architecture.md#verify)

主模型为 [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M)，随包附 CC BY-NC 4.0 许可。可选增强使用 [HY-MT1.5-1.8B 的第三方量化版](https://huggingface.co/mradermacher/HY-MT1.5-1.8B-GGUF/blob/5ac5963516752d22fd3955e19500cb9268be3f7f/HY-MT1.5-1.8B.IQ4_XS.gguf) 和 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/b13683)。两者独立下载，原文和屏幕图像不随下载发送。组件许可和来源见程序目录内的 `README.md`、`model/SOURCES-*.md` 及 `src/hy_sources.txt`。喵译由 haod-lede 独立发布，腾讯未参与、赞助或背书。
