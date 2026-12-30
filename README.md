<p align="center">
  <img src="docs/images/kitten.png" width="124" alt="喵译的小猫和“译好啦，喵！”气泡">
</p>

<h1 align="center">喵译 · MiaoTranslate</h1>

<p align="center">
  <strong>给 Windows 桌面养一只会翻译的小猫</strong><br>
  悬停查词，框选读整段，双按复制看译文。屏幕识别和翻译都在本机完成。<br>
  Windows 10 / 11 x64　·　离线翻译与屏幕识别　·　个人非商业试用
</p>

<p align="center">
  <a href="https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.8/MiaoTranslate-4.3.8-Win-x64-Offline.zip"><strong>下载 4.3.8 完整离线版</strong></a>　·　
  <a href="#download">更新已有版本</a>　·　
  <a href="docs/translation.md">使用指南</a>　·　
  <a href="docs/images/README.md#kitten">界面图集</a>　·　
  <a href="docs/architecture.md">技术架构</a>
</p>

<a id="kitten"></a>
## 4.3.8　单击「桌面小猫」就能换毛

单击面板左下方的 **桌面小猫**，挑一只布偶，点「雾蓝」。按 **Esc** 回到刚才的翻译，原文、译文和取词模式都还在。

<table>
  <tr>
    <td width="50%" align="center"><a href="docs/images/wardrobe-entry.png"><img src="docs/images/wardrobe-entry.png" width="340" alt="翻译面板保留中英例句，左下角是桌面小猫入口"></a><br><strong>① 单击底栏的「桌面小猫」</strong></td>
    <td width="50%" align="center"><a href="docs/images/wardrobe-page.png"><img src="docs/images/wardrobe-page.png" width="340" alt="小猫换毛页，选中布偶和雾蓝，动作预览下方可调整作息和追逐频率"></a><br><strong>② 选择品种和毛色，即时预览</strong></td>
  </tr>
</table>

<p align="center">
  <a href="docs/images/kitten-coats.png"><img src="docs/images/kitten-coats.png" width="750" alt="田园猫、英短、布偶和暹罗分别搭配杏橘、雾蓝、可可、蜜金、银白和墨黑，共 24 种组合"></a>
</p>

- **打个招呼**　长按猫头，看到爱心后轻轻移动。右键选「喂小鱼干」，或者把鱼骨拖给它。
- **一起休息**　小猫闲下来会趴下、打盹，醒来伸个懒腰。把鼠标移近就能提前叫醒它。
- **偶尔追鱼骨**　收起面板，让小猫和鱼骨在同一屏幕上展开。小猫会跑过去伸爪，再回到原处。想安静一点，在换毛页把「追鱼骨频率」设为「关闭」。
- **只想留下小猫**　在换毛页点「只显示小猫」，也可以直接把底栏滑块拖到最左。需要查词时点「鱼骨取词」或「悬停翻译」。

[摸头和喂食怎么操作](docs/translation.md#kitten)　·　[动作与设置图集](docs/images/README.md#kitten)　·　[4.3.8 更新说明](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.8)

<a id="popup"></a>
## 让译文从网页里浮出来

**底下的字透出来，看不清译文？** 把鼠标移到翻译弹窗上，按住 **Ctrl 向下滚动**。调到 **0%** 就能完全遮住背景。想多看一点原来的页面，按住 **Ctrl 向上滚动**。

<table>
  <tr>
    <td width="50%" align="center"><a href="docs/images/popup-day.png"><img src="docs/images/popup-day.png" width="348" alt="在浅色页面预览深色译文卡，弹窗透明度为 20%"></a><br>浅色页面上，深色卡片衬出白字</td>
    <td width="50%" align="center"><a href="docs/images/popup-night.png"><img src="docs/images/popup-night.png" width="348" alt="在深色页面预览浅色译文卡，弹窗透明度为 20%"></a><br>深色页面上，浅色卡片衬出深色文字</td>
  </tr>
</table>

在面板按 **F1 → 翻译弹窗**。点预览区右上角切换背景，试试自适应、浅色或深色。默认透明度 **20%**，可在 **0% 到 80%** 之间调整。开启「背景磨砂」可以柔化底下的图案，「强化边框和阴影」让卡片边缘更清楚。

悬停、鱼骨、截图、划词和双按复制共用这套弹窗外观。**面板、小猫、鱼骨各自的透明度保持不变。**

[怎么调最清楚](docs/translation.md#popup)　·　[查看设置与译文实图](docs/images/README.md#popup)

<a id="quick"></a>
## 框住文字，松开即译

按 **Ctrl + Alt + H** 开启悬停翻译。在网页或文档里，按住鼠标左键从文字左上角拖到右下角，松开就能看到译文。反向拖动也可以。下图是同一段英文框选前后的效果。

<table>
  <tr>
    <td width="50%" align="center"><a href="docs/images/quick-frame.png"><img src="docs/images/quick-frame.png" width="420" alt="用浅绿色矩形框住 Please close the door. 和 Good morning! 两行英文"></a></td>
    <td width="50%" align="center"><a href="docs/images/quick-ocr.png"><img src="docs/images/quick-ocr.png" width="420" alt="松开鼠标后显示两行译文，请关闭门。早上好！"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>斜向拖动</strong>　框住两行完整的文字</td>
    <td align="center"><strong>松开左键</strong>　看译文、换语言或放入面板</td>
  </tr>
</table>

| 你正在看什么 | 操作 |
| --- | --- |
| 图片、视频字幕、扫描件 | 点面板的 **截图翻译**，或按 **Ctrl + Alt + S**。框选后松开，按 **Esc** 或右键取消 |
| 网页里的一句话 | 悬停开启时沿一行选字，或双击选词，点旁边的 <img src="docs/images/quick-button.png" width="70" alt="翻译按钮">。应用需要支持读取选区 |
| 可以复制的一段话 | 在同一窗口按住 **Ctrl**，快速按两次 **C**。普通复制一次不会触发翻译 |

**想正常拖动文件或图片？** 按住 **Shift** 再拖动，可以临时跳过直接框选。常用绘图软件时，可以在 **F1 → 快捷翻译** 关闭「直接框选翻译」，保留悬停查词和手动截图。截图快捷键、划词和双按复制也能分别开关。

[跟着例句试一次](docs/translation.md#quick)　·　[查看四个开关](docs/images/README.md#quick)

<a id="download"></a>
## 下载与升级

**已经安装喵译？** 先保存面板里的文字，按 **F1 → 软件更新 → 检查更新**。更新会重启程序，保留设置、词典、模型和已安装的中英整句增强包。升级成功后，软件更新处显示 **v4.3.8.0**。

| 当前情况 | 选择文件 | 操作 |
| --- | --- | --- |
| 第一次安装 | [4.3.8 完整离线版 · 约 958 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.8/MiaoTranslate-4.3.8-Win-x64-Offline.zip) | 全部解压到新的可写目录，双击 `MiaoTranslate.exe`。包含基础模型、运行环境、OCR 和词典 |
| 已用 4.3.4 至 4.3.7 或 4.3.8 体验版 | [4.3.8 签名更新包 · 13.94 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.8/MiaoTranslate-4.3.8-update.zip) | 可直接升级。手动安装时，在「从本地更新包安装」中选中原 ZIP，无需解压 |
| 已用 4.0 至 4.3.3.2，含预览版 | [第一步，4.3.4 过渡包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.4/MiaoTranslate-4.3.4-update.zip) → [第二步，4.3.8 更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.8/MiaoTranslate-4.3.8-update.zip) | 先装 4.3.4，重启后再检查一次。离线时依次导入这两个 ZIP |
| 希望由 AI 助手协助安装 | [4.3.8 AI 安装包 · 49.35 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.8/MiaoTranslate-4.3.8-Win-x64-AI.zip) | 解压后让助手阅读 `START_HERE.md`。首次安装还需从 Hugging Face 和 PyPI 下载约 1.05 GB 依赖 |

**自动更新怎么开？** 「软件更新」中的「自动检查更新」默认开启。需要无人操作时安装，请另外打开「空闲时自动安装」。程序会在满足空闲条件时重启。[核对版本和两个开关](docs/images/README.md#updates)

**为什么会先看到 4.3.4？** 这个版本完成更新签名密钥的交接，旧客户端需要它才能验证后续更新。两份 JSON 清单由客户端自动读取，无需手动下载。[查看两条更新路径](docs/architecture.md#updates)

**3.9 及更早版本**　请从托盘退出并备份原目录，推荐在新目录解压完整离线版。3.9 如需沿用原目录，请先用 [4.3.4 校验表](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.4/SHA256SUMS.txt) 核对过渡包，再将过渡包解压到备份好的原程序目录并替换同名文件。启动 4.3.4 后，通过「软件更新」安装 4.3.8。

[4.3.8 文件校验表](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.8/SHA256SUMS.txt)　·　[如何核对文件](docs/architecture.md#verify)　·　[所有版本](https://github.com/haod-lede/MiaoTranslate-Releases/releases)

- **运行环境**　Windows 10 / 11 x64、.NET Framework 4.8、[Visual C++ x64 运行库](https://aka.ms/vc14/vc_redist.x64.exe)。建议预留 3 GB，保留 `model`、`runtime`、`src` 和主程序的相对位置。
- **可选语言包**　中英整句增强需另下载约 1.07 GB，建议额外预留 1.3 GB。仅在用户确认后安装，支持暂停续传和本地导入。[模型许可](https://huggingface.co/tencent/HY-MT1.5-1.8B-GGUF/blob/265b2e615a7dc9b06c435dc878829ad99a512ba2/License.txt)有适用地区限制，请先阅读。
- **仓库内容**　这里提供发行版、说明和配图。GitHub 的 **Code → Download ZIP** 和 **Source code** 只含仓库文件。运行程序请从上方选择安装包。

## *take off* 有两种读法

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

## 让小猫贴边，鱼骨留在手边

想偶尔查个词，按住 **Ctrl + Alt + 空格**，把鼠标停在文字上。看完松手，就回到原来的模式。想连续阅读，用 **Ctrl + Alt + H** 开启悬停，再按一次回到鱼骨取词。

<table>
  <tr>
    <td width="48%" align="center">
      <a href="docs/images/comfort.png"><img src="docs/images/comfort.png" width="420" alt="贴边与透明度。小猫透明度 30%，开启贴边。鱼骨透明度 55%，开启五秒后淡化"></a>
    </td>
    <td width="52%">
      <p><strong>在面板按 F1 → 贴边与透明度</strong></p>
      <p>想让小猫只露出耳朵？打开小猫的「自动贴边」，按住 Ctrl 拖到屏幕边缘，松手后移开鼠标。靠近猫耳就能展开。</p>
      <p>鱼骨可以关掉贴边，留在你习惯的位置。把它的透明度调到 55%，打开「5 秒后淡化」，靠近时就会重新变清晰。</p>
      <p><img src="docs/images/edge-ears.png" width="76" alt="收在屏幕底边的猫耳">　<img src="docs/images/edge-fish.png" width="48" alt="收在屏幕底边的鱼骨"></p>
      <p><strong>全屏免打扰</strong>　全屏播放时，桌面工具和置顶面板暂时隐藏，取词暂停。退出全屏后，原来的工具和面板草稿还在。</p>
    </td>
  </tr>
</table>

[跟着示例分别设置小猫和鱼骨](docs/translation.md#comfort)　·　[查看右键菜单与快捷键](docs/images/README.md#settings)

## 小猫、鱼骨与悬停

<p align="center">
  <img src="docs/images/motion.gif" width="790" alt="拖动透明滑条切换桌面模式，鱼骨游到文字上后展开水波">
</p>

- **桌面小猫**　单击互动，长按猫头抚摸，双击打开面板。翻译完成后点小猫的气泡，可复制面板译文。
- **鱼骨取词**　把鱼骨拖到文字上，看到水波再松手。拖到空白处能停放，用右键或按住 Ctrl 拖动可只换位置。也可以把鱼骨喂给小猫。
- **悬停翻译**　停在文字上就能看译文。开启后鱼骨暂时隐藏，用快捷键关闭悬停后，鱼骨立即出现。鱼骨和悬停共用「单词 / 智能 / 整句」设置。悬停翻译保留面板草稿。

在面板按 **F1** 或点齿轮，分别调整「小猫大小」和「鱼骨大小」，范围都是 **40%～100%**。点「还原」只恢复当前一项。「面板背景透明度」只调面板，小猫和鱼骨的透明度在「贴边与透明度」里单独调整。设置页可滚动，按 **Esc** 逐级返回。[查看设置和桌面菜单](docs/images/README.md#settings)

| 默认按键 | 功能 |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>M</kbd> | 显示并唤醒小猫 |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>空格</kbd> | 按住临时悬停翻译，松开回到原模式 |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> | 切换常驻悬停和鱼骨取词 |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | 开始截图翻译。再按一次可以退出框选 |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> 连按两次 | 翻译同一窗口复制的文本 |
| <kbd>Shift</kbd> + 拖动 | 本次跳过悬停直接框选 |
| <kbd>Ctrl</kbd> + 拖动 | 只移动小猫或鱼骨，拖到屏幕边缘可贴边 |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> | 有选区时复制所选。在显示快捷键的悬停卡片上，无选区时复制整段译文 |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | 翻译面板里的文字 |
| <kbd>Ctrl</kbd> + 滚轮 | 在面板上调面板背景，在译文卡上单独调弹窗透明度 |
| <kbd>Esc</kbd> | 返回上一级，或收起主面板。完全退出请用托盘菜单 |

全局快捷键被其他程序占用时，请到「设置 → 快捷键」查看实际组合。

## 离线、更新与使用范围

- **本地处理**　悬停查词读取指针附近的画面，框选读取选框内的图像。划词通过应用提供的选区取字，双按复制读取最后一次复制的文本。喵译不保存截图或翻译历史。收起面板仍保留当前文字，点垃圾桶图标可清空。卡片记住的语言偏好只含语言代码。
- **弹窗取色**　为了选色和磨砂，弹窗显示前会从下方区域读取少量色块，仅在本机内存中处理。想关闭外观取色，可固定为浅色或深色，并关闭磨砂。[了解取色范围](docs/architecture.md#popup)
- **更新可选**　默认会从 GitHub 检查版本，安装前先询问。「空闲时自动安装」可单独开启。需完全离线时，在「软件更新」关闭自动检查并跳过在线下载。更新会重启程序，请先保存当前文字。
- **语言覆盖**　面板提供 202 个语言、方言和文字变体选项。自动检测和屏幕识别覆盖其中一部分。遇到混排、同形词或小字号，可指定源语言或改用面板输入。重要译文请人工复核。

## 技术与资源

[技术架构](docs/architecture.md) 介绍[换毛与追鱼骨](docs/architecture.md#kitten)、[翻译弹窗的配色与磨砂](docs/architecture.md#popup)、[截图、划词与剪贴板的处理流程](docs/architecture.md#quick)、取词与翻译进程、卡片缓存、[贴边与全屏判断](docs/architecture.md#comfort)，以及[如何校验更新和恢复文件](docs/architecture.md#updates)。[查看架构图](docs/images/architecture.svg)　·　[交互图集](docs/images/README.md)　·　[发行版验证和已知限制](docs/architecture.md#verify)

主模型为 [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M)，随包附 CC BY-NC 4.0 许可。可选增强使用 [HY-MT1.5-1.8B 的第三方量化版](https://huggingface.co/mradermacher/HY-MT1.5-1.8B-GGUF/blob/5ac5963516752d22fd3955e19500cb9268be3f7f/HY-MT1.5-1.8B.IQ4_XS.gguf) 和 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/b13683)。两者独立下载，原文和屏幕图像不随下载发送。组件许可和来源见程序目录内的 `README.md`、`model/SOURCES-*.md` 及 `src/hy_sources.txt`。喵译由 haod-lede 独立发布，腾讯未参与、赞助或背书。
