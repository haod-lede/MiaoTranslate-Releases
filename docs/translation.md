[返回首页](../README.md)　·　[下载 4.3.1](https://github.com/haod-lede/MiaoTranslate-Releases/releases/tag/v4.3.1)　·　[查看推理流程](architecture.md#sentences)

# 喵译 4.3.1 中英翻译指南

写英文邮件时，把称呼、正文和落款一起粘到面板里，按 **Ctrl + Enter**。阅读网页时，选「单词」查词义，选「整句」看指针所在的句子。前后几句共同决定意思时，建议把这一段放进面板。屏幕取词只能看到指针附近的文字。

<a id="context"></a>
## 用两行文字试试跨行选义

在面板里将英语译为简体中文。先复制下面两行，一起按 **Ctrl + Enter** 翻译。再清空面板，换下面的第二组试一次。两次翻译只有第一行不同。以下结果来自 4.3.1 基础离线版，无需安装增强包。

**第一组 · 年报**

```text
The annual report is nearly complete.
Please do not send the draft until I confirm the figures.
```

第二行的译文为「在我确认数字之前，请不要发送**草稿**。」

**第二组 · 银行付款**

```text
The accountant is arranging a bank payment.
Please do not send the draft until I confirm the figures.
```

第二行的译文为「在我确认数字之前，请不要发送**汇票**。」

把第二行换成 *Please draft a proposal.*，这次 *draft* 是动词「起草」。程序会优先采用当前句的明确线索。前文仅在这一次翻译中使用，之前单独翻过的年报不会影响下一次查询。

### 哪些换行会影响译文

| 原文排版 | 喵译的处理 | 你可以怎么做 |
| --- | --- | --- |
| 一句话从中间折到下一行 | 尝试合成一句再翻译，按译文词界分行 | 从 PDF 复制时可以先保留原有换行 |
| 连续两行是两个完整句子 | 两句分别处理，有需要时参考前一句 | 像上面的例子一样，一次提交这两行 |
| 两段间有空行，或遇到列表、邮件落款等边界 | 清除可用的前文 | 不同主题之间留一个空行 |
| 多栏页面或只有半截句子 | 取词时只参考指针附近同栏的可见文字 | 识别不全时，把完整一段复制到面板 |

试试把 *Check the con-* 和 *tract.* 分成两行，程序会尝试还原 *contract*。如果原文是 *high-* 和 *quality*，会保留 *high-quality* 的连字符。译文会尽量保留行数，换行位置可能随语序变化。

### 周五当天还来得及吗

| 输入 | 基础离线版实际译文 |
| --- | --- |
| Please submit the application by Friday. | 请最迟于星期五提交申请。 |
| Please submit the application before Friday. | 请在星期五之前提交申请。 |

若同一句含有多个日期、具体钟点或时区，请以原文为准。屏幕上的日期缺了一部分时，优先复制整句到面板。

## 试试常用表达

下列结果均来自 4.3.1 随包提供的表达和术语规则，无需另装语言包。

| 输入 | 译文 | 适用场景 |
| --- | --- | --- |
| 辛苦了。 | Thank you for your hard work. | 对对方的付出表示感谢 |
| 期待您的回复。 | I look forward to hearing from you. | 邮件结尾 |
| Noted, thanks. | 收到，谢谢。 | 简短确认 |
| intellectual property | 知识产权 | 固定术语 |

试着把 *I will **book** a room and read a **book**.* 放在屏幕上，用「单词」模式依次指向两个 **book**。前面的意思是「预订」，后面是「书」。[了解上下文选义](architecture.md#book)

## 什么时候值得安装增强包

想改进中英邮件、请求语气或多句段落的译文时，可以选装。比如 *I would appreciate your feedback on the proposal.* 是在向对方征求意见，而 *I appreciate your feedback on the proposal.* 在感谢已经给出的意见。识别语气需要看整个句子。

| 对比 | 直接使用 | 安装中英整句增强后 |
| --- | --- | --- |
| 中英整句 | 标准离线翻译、跨行选义、常用表达和专业术语 | 可由独立本地模型结合前文和术语生成译文，并检查数字与否定关系 |
| 屏幕取词 | 单词和整句共用本机识别 | 沿用相同识别流程，中英整句可使用增强模型 |
| 其他语种 | 多语言模型和词典 | 保持原有流程 |
| 资源 | 完整离线版已含基础模型 | 另下载约 1.07 GB，建议额外预留 1.3 GB。CPU 加载和生成需要时间 |

增强范围为英语与简体中文、繁体中文之间的互译。语境只来自本次请求，无法引用上一次翻译。缩写、专业术语和金额仍可能译错，请对照原文复核。

<a id="setup"></a>
## 从设置安装

<table>
  <tr>
    <td align="center" width="50%"><img src="images/settings.png" width="374" alt="按 F1 后选择中英整句增强"><br>① 打开设置，选择「中英整句增强」</td>
    <td align="center" width="50%"><img src="images/sentence-pack.png" width="374" alt="增强包许可、安装和导入入口"><br>② 阅读许可，选择下载或本地导入</td>
  </tr>
</table>

1. 在 4.3.1 中，按 **F1** 或点右上角齿轮，选择 **中英整句增强**。
2. 查看[模型许可](https://huggingface.co/tencent/HY-MT1.5-1.8B-GGUF/blob/265b2e615a7dc9b06c435dc878829ad99a512ba2/License.txt)，本地副本位于 `src/hy_license.txt`。协议不适用于欧盟、英国和韩国。请自行确认符合使用条件，再勾选许可并点 **下载并安装**。
3. 安装器从 Hugging Face 和 GitHub 获取指定版本的文件。网络中断时可再次点击下载，尽量从断点继续。可返回主面板继续工作。
4. 文件校验和本机试译成功后，下次中英整句翻译就可调用增强包。已安装时可点 **校验并试译** 再次检查，无需联网。

喵译升级不会下载增强包。程序由 haod-lede 独立发布，腾讯未参与、赞助或背书。安装后请保留组件的许可与来源文件。

<a id="offline"></a>
## 无法直连下载站时，如何本地导入

在能访问原始下载站的设备上阅读许可并确认符合条件。自行获取下列两个文件，复制到目标电脑的同一文件夹。请保持 CPU 压缩包的文件名不变，**无需解压这个 ZIP**。

| 来源及文件名 | 字节数 |
| --- | ---: |
| [mradermacher · HY-MT1.5-1.8B.IQ4_XS.gguf](https://huggingface.co/mradermacher/HY-MT1.5-1.8B-GGUF/blob/5ac5963516752d22fd3955e19500cb9268be3f7f/HY-MT1.5-1.8B.IQ4_XS.gguf) | 1,041,724,160 |
| [llama.cpp · llama-b13683-bin-win-cpu-x64.zip](https://github.com/ggml-org/llama.cpp/releases/tag/b13683) | 27,768,909 |

在 **设置 → 中英整句增强** 确认许可，选择 **本地导入**，指定上表中的 `.gguf` 文件。安装器会查找旁边的 CPU 压缩包，校验文件并运行固定试译。该入口只识别指定版本，不能用软件的 `-update.zip` 或同名的其他模型替换。

<details>
<summary>核对两个文件的 SHA-256</summary>

在上述文件夹运行 PowerShell 命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\HY-MT1.5-1.8B.IQ4_XS.gguf', '.\llama-b13683-bin-win-cpu-x64.zip'
```

| 文件 | SHA-256 |
| --- | --- |
| GGUF | `cf2342087af172d64acb911b36aecf2d0c474154b363db8441001e99e9ef3cca` |
| CPU ZIP | `ccda6033fdd95d62093ff3239e4ffc5edaf4eb08691e7457c2bc840f85c8e545` |

</details>

## 常见问题

- **看不到增强入口**　先在「设置 → 软件更新」查看版本。若连接 GitHub 失败，可在另一台电脑下载[签名更新包](https://github.com/haod-lede/MiaoTranslate-Releases/releases/download/v4.3.1/MiaoTranslate-4.3.1-update.zip)，传回原电脑，在 4.0 及之后的旧版里选择「从本地更新包安装」。
- **下载或导入失败**　核对磁盘空间、文件版本和目录写入权限。校验未通过的语言包不会被启用，仍可使用标准离线翻译。
- **翻译时提示无法核对**　分句重试，保留与代词或术语有关的前一句。核对日期、金额、否定词与文件名。
- **需要完全离线**　使用完整离线版，关闭「软件更新」中的自动检查。可以跳过增强包，也可从本地导入。翻译和取词在本机完成。

[返回下载表](../README.md#download)　·　[更新与故障恢复](architecture.md#updates)
