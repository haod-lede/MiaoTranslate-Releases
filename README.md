<p align="center">
  <img src="docs/images/kitten.png" width="124" alt="喵译的小猫和“译好啦，喵！”气泡">
</p>

<h1 align="center">喵译 · MiaoTranslate</h1>

<p align="center">
  <strong>给 Windows 桌面养一只会翻译的小猫</strong><br>
  鼠标停在文字上查词，按 <kbd>Ctrl</kbd> + <kbd>C</kbd> 带走译文。翻译和屏幕识别都在本机完成。
</p>

<p align="center">
  <a href="https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.2.0/MiaoTranslate-4.2-Win-x64-Offline.zip"><strong>下载 4.2.0 完整离线版</strong></a>　·　
  <a href="#download">升级与 AI 安装</a>　·　
  <a href="docs/images/README.md">交互图集</a>　·　
  <a href="docs/architecture.md">技术架构</a>
</p>

## 读到哪个词，就翻译哪个词

按 <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> 开启悬停翻译。比如读到 *The little cat is sitting by the window.*，把鼠标放在 **cat** 上，在底部滑条上方切换「单词」和「整句」，就能看到两种结果。原来的草稿会留在翻译面板里。

<table>
  <tr>
    <td align="center" width="50%" rowspan="2">
      <img src="docs/images/panel.png" width="410" alt="喵译 4.2.0 透明面板，英文例句译为小猫坐在窗边。">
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

**卡片上出现 Ctrl + C 时，按一下就能复制译文。** 鼠标移开、关闭卡片或切换取词范围后，喵译会释放这个快捷键。也可以点卡片上的「复制」。希望其他应用一直使用自己的复制快捷键，可以在齿轮设置里关闭「悬停复制」。

同一个词在一句话里也可能有两种意思。试着依次指向 I will **book** a room and read a **book**. 中的两个 **book**。第一个是「预订」，第二个是「书」。[看看喵译怎样借助上下文选义](docs/architecture.md#book)。

<a id="download"></a>
## 下载与升级

**Windows 10 / 11 x64** · 建议预留 3 GB · 个人非商业试用

| 你的情况 | 选择文件 | 下一步 |
| --- | --- | --- |
| 第一次使用 | [完整离线版 · 约 953 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.2.0/MiaoTranslate-4.2-Win-x64-Offline.zip) | 全部解压到可写文件夹，双击 `MiaoTranslate.exe`。已包含运行环境、模型和词典 |
| 已安装 4.0 或更新版本 | [签名更新包 · 约 8.2 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.2.0/MiaoTranslate-4.2.0-update.zip) | 右键系统托盘中的喵译，选择「软件更新 → 检查更新」。也可点「从本地更新包安装」直接选 ZIP，无需解压 |
| 仍在用 3.9 | [同一个更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.2.0/MiaoTranslate-4.2.0-update.zip) | 从托盘退出并备份原目录，核对 SHA-256 后把更新包内容解压到原程序所在目录，替换同名文件 |
| 想让电脑上的 AI 协助安装 | [AI 安装包 · 约 43.6 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.2.0/MiaoTranslate-4.2-Win-x64-AI.zip) | 解压后让助手阅读 `START_HERE.md`。首次安装还要从 Hugging Face 和 PyPI 下载约 1.05 GB |

[核对 SHA-256](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.2.0/SHA256SUMS.txt)　·　[4.2.0 更新说明](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.2.0)　·　[所有版本](https://github.com/haod-lede/MiaoTranslate-Releases/releases)

请保持 `model`、`runtime`、`src` 和主程序在同一目录。系统需要 .NET Framework 4.8 与 Visual C++ x64 运行库。界面优先使用本机的阿里巴巴普惠体 2.0，缺少时使用备用字体。GitHub 的 **Code → Download ZIP** 和 **Source code** 仅含本仓库的文档与配图。

## 桌面上的三种用法

<p align="center">
  <img src="docs/images/motion.gif" width="790" alt="点击透明滑条切换桌面模式，鱼骨游到文字上后展开水波">
</p>

- **桌面小猫**　单击互动，双击打开面板。鼠标移开会打盹。翻译完成后点小猫的气泡，可复制面板译文。
- **鱼骨取词**　把鱼骨拖到文字上，看到水波再松手。拖到空白处能停放，用右键或按住 Ctrl 拖动可只换位置。也可以把鱼骨喂给小猫。
- **悬停翻译**　停在文字上就能看译文。开启后鱼骨暂时隐藏，关闭后恢复之前的显示设置。鱼骨和悬停共用「单词 / 整句」范围。

按 **F1** 或点右上角齿轮打开设置。这里可以调背景透明度、开关悬停复制和管理软件更新。「快捷键」与「桌面交互」可上下滚动，按 Esc 逐级返回。[查看设置和桌面菜单](docs/images/README.md#settings)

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

- **本地处理**　取词时只读取指针附近的小块画面，不保存截图或翻译历史。收起面板仍保留当前文字，点垃圾桶图标可清空。
- **更新可选**　默认会从 GitHub 检查版本，安装前先询问。「空闲时自动安装」可单独开启。需完全离线时，在「软件更新」关闭自动检查。更新会重启程序，请先保存当前文字。
- **语言覆盖**　面板提供 202 个语言、方言和文字变体选项。自动检测和屏幕识别覆盖其中一部分。遇到混排、同形词或小字号，可指定源语言或改用面板输入。重要译文请人工复核。

[技术架构](docs/architecture.md) 介绍 C# / WPF 界面、两个 Python 工作进程、PaddleOCR、本地词典、翻译模型和更新恢复流程。也可单独[查看架构图](docs/images/architecture.svg)。

主模型为 [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M)，发行包附有 CC BY-NC 4.0 许可。模型、词典与运行库的来源及使用条件见安装目录中的 `README.md`、`model/SOURCES-*.md` 及组件许可文件。
