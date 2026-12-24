<p align="center">
  <img src="docs/images/kitten.png" width="126" alt="喵译的小猫和“译好啦，喵！”气泡">
</p>

<h1 align="center">喵译 · MiaoTranslate</h1>

<p align="center">
  <strong>Windows 桌面离线翻译工具</strong><br>
  鼠标停在单词上查意思，拖动鱼骨读一行，打开面板翻译整段。
</p>

<p align="center">
  <a href="https://github.com/haod-lede/MiaoTranslate-Releases/releases/latest"><strong>下载最新版</strong></a>　·　
  <a href="docs/images/README.md">交互图集</a>　·　
  <a href="docs/architecture.md">技术架构</a>　·　
  <a href="https://github.com/haod-lede/MiaoTranslate-Releases/releases">版本记录</a>
</p>

## 在原来的窗口里读外文

读网页、PDF 或图片里的文字时，按 <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> 开启悬停翻译。把鼠标停在 `The little cat is sitting by the window.` 的 `cat` 上，切换「单词」和「整句」，就能看到下面两种结果。面板里的草稿会保留。

<table>
  <tr>
    <td align="center" width="50%" rowspan="2">
      <img src="docs/images/panel.png" width="360" alt="喵译 4.0 主面板，英文例句译为小猫坐在窗边。">
    </td>
    <td align="center" width="50%">
      <strong>单词模式</strong><br>
      <img src="docs/images/word.png" width="330" alt="单词 cat 的释义为猫"><br>
      只看指针下的词
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>整句模式</strong><br>
      <img src="docs/images/sentence.png" width="330" alt="整句译文为小猫坐在窗边。"><br>
      按标点找到这个词所在的句子
    </td>
  </tr>
</table>

**同一个词，在一句话里也可能有两种意思。** 试着把鼠标依次停在下面两个粗体词上。

> I will **book** a room and read a **book**.

第一个 `book` 是「预订」，第二个是「书」。喵译会参考指针所在的分句选义。线索不足时，卡片可能列出多个候选。[查看这个例子在程序里怎样处理](docs/architecture.md#book)

## 下载与安装

适用于 **Windows 10 / 11 x64**。建议预留 3 GB 空间。首次使用推荐完整离线版，解压后无需单独安装 Python 或下载翻译模型。

| 你的情况 | 下载 4.0.0 | 操作 |
| --- | --- | --- |
| 第一次使用 | [完整离线版 · 953 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.0.0/MiaoTranslate-4.0-Win-x64-Offline.zip) | 全部解压到可写目录，双击 `MiaoTranslate.exe` |
| 已经装了 3.9 | [升级包 · 8.2 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.0.0/MiaoTranslate-4.0.0-update.zip) | 先从托盘退出并备份原目录，核对文件后解压到原程序所在目录，替换同名文件 |
| 想让电脑上的 AI 协助安装 | [AI 安装包 · 43.6 MB](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.0.0/MiaoTranslate-4.0-Win-x64-AI.zip) | 解压后让助手阅读 `START_HERE.md`。首次安装另需联网下载约 1.05 GB |

[下载 SHA-256 校验表](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.0.0/SHA256SUMS.txt)。请将程序和 `model`、`runtime`、`src` 三个文件夹放在一起。运行环境需要 .NET Framework 4.8 和 Visual C++ x64 运行库。

本仓库提供发行文件和技术文档。GitHub 的 **Code → Download ZIP** 只会下载本仓库里的文档和配图。安装程序请从上表或 [Releases](https://github.com/haod-lede/MiaoTranslate-Releases/releases/latest) 获取。

## 鱼骨、小猫和翻译面板

<img align="right" src="docs/images/fish.png" width="64" alt="绿色圆形鱼骨悬浮球">

- **鱼骨取词**　左键拖到文字上，看到水波后松手即可翻译这一行。拖到空白处松手就停在那里。要把鱼骨放在文字上又不触发翻译，用右键拖动或按住 <kbd>Ctrl</kbd> 拖动。
- **桌面小猫**　双击打开面板，指针移开时小猫会打盹。空闲时可以把鱼骨拖给小猫，或把小猫拖到鱼骨旁喂食。面板翻译完成后，点「译好啦，喵！」气泡可复制译文。
- **翻译面板**　输入或粘贴文字后按 <kbd>Ctrl</kbd> + <kbd>Enter</kbd>。默认「智能互译」把中文译为英语，其他语言译为简体中文。也可以自己指定目标语言。

| 默认快捷键 | 功能 |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>M</kbd> | 显示并唤醒小猫 |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> | 开关悬停翻译。开启时鱼骨暂时隐藏，关闭后恢复原来的显示设置 |
| <kbd>Esc</kbd> | 先收起语言列表，再收起面板。要完全退出，请右键系统托盘里的喵译图标 |

如果全局快捷键已被占用，以面板上显示的组合键为准。

## 离线使用与更新

翻译、查词和屏幕文字识别都在电脑上完成。取词时，程序只读取指针附近的一小块画面，不保存截图或翻译历史。**收起面板会保留当前文字**，需要清除时请点「清空」。

4.0 默认从 GitHub 检查新版本，安装前会询问。点面板顶部的版本号，或右键托盘图标选「软件更新」，可关闭自动检查、开启「空闲时自动安装」、手动检查，或直接导入签名更新 ZIP。**从 4.0 开始，在软件内导入更新包无需解压。** 更新会重启程序，请先复制需要保留的原文和译文。

## 语言范围与技术实现

面板提供 **202 个语言、方言及文字变体选项**。自动检测和屏幕识别覆盖其中一部分。遇到同形词、混排或小字号，请先指定原文语言，必要时把原文粘贴到面板。

[技术架构文档](docs/architecture.md) 介绍 C# / WPF 桌面端、两个 Python 工作进程、PaddleOCR、离线词典、翻译模型以及更新失败时的恢复流程。也可[单独打开架构图](docs/images/architecture.svg)。

本发行包供个人非商业试用。主模型为 [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M)，随包附有 CC BY-NC 4.0 许可。各模型、词典与运行库的来源和使用条件见安装目录中的 `README.md`、`model/SOURCES-*.md` 及各组件的许可文件。重要译文请人工复核。
