![PaperKit · 从研究材料到论文初稿](banner.svg)

<p align="center"><strong><a href="https://github.com/WangJ226/PaperKit/releases/latest/download/PaperKit-Setup.exe">下载最新版 EXE</a></strong>　 <a href="GETTING_STARTED.md">使用说明</a>　 <a href="STAGES.md">阶段详解</a>　 <a href="FAQ.md">常见问题</a></p>

**试验做完了，结果部分第一段怎么写？**

PaperKit 是一款 Windows 论文工作台。它把科研写作经验、范文和你的研究材料放进同一套写作流程。你和自己的 AI 助手讨论每个关键判断，再把确认过的主线、图表和引用写进一份能继续修改的 Word 初稿。

<p align="center"><a href="https://github.com/WangJ226/PaperKit/releases/tag/v0.3.73">0.3.73 更新说明</a>　·　<a href="GETTING_STARTED.md#revision">手里已有精修稿？从这里接着改 →</a></p>

## 这张图，最值得写哪一句？

![合成数据。轴压比 0.2 时 A、B 峰值力为 90、100 kN，轴压比 0.4 时为 132、120 kN。](guide/comparison.svg)

如果只写“A 组峰值力随轴压比增大而提高”，就漏掉了一个更值得讨论的现象。**两个工况下，A、B 两组的相对高低发生了变化。**

> **结果段示例**　轴压比为 0.2 时，A 组峰值力为 90 kN，比 B 组低 10%。轴压比为 0.4 时，A 组峰值力达到 132 kN，反而比 B 组高 10%。

下一步，请 AI 帮你核对配筋、材料和加载条件。只有两个工况，还无法确定两组峰值力相等时的轴压比。这就是第一次试用建议做到 **Stage 03** 的原因。先用一页纸判断，什么值得写，证据够不够。

**读者看完这段，还记得哪一句？** 如果只记住“峰值力提高了”，却没注意到“两组的高低次序反转了”，可以把反转放在段首，再用两组读数说明。在本地附册里，先读正文，再展开同一版稿件的独立首读意见，对照你原本想讲的发现。

### 0.3.73 · 首圈低，第三圈高，论文里该写哪一个？

同一指标，换个加载方向或循环次数，结论就可能反过来。现在可以把**最接近的研究已说明什么、本文新发现什么、哪组数据支持它**放在一起看。写完后，沿着关键比较回到 Word 原句和图表第一次出现的位置，核对圈次、样本和分母。

[复制一段检查提示词，试试自己的结果段 →](GETTING_STARTED.md#comparison-review)

[查看算例原表 →](GETTING_STARTED.md#example)　·　[写前看范文 →](GETTING_STARTED.md#passage)　·　[写后看读者记住了什么 →](GETTING_STARTED.md#readback)

## 用 Codex 写稿，PaperKit 多做了什么？

一条提示词能说明这次想改什么，一个 Skill 可以教 AI 怎样完成专项任务。PaperKit 还把**前面做过的决定**带到后面的写作和审阅中。

| 写作时的难题 | PaperKit 怎样帮你 |
| --- | --- |
| 结果段写成了一串数字 | **经验库**提示先讲清差异，再选决定性的比较，交代基准、条件和证据能支持的解释。 |
| 喜欢一篇范文，却不知道怎么借鉴 | **范文精读**标出原页摘录中改变判断的那句话。对照句首、读数和转折，再按自己的证据决定哪一句先写、哪些数字留在图表里。 |
| 改了几轮，担心前面的决定又被改掉 | **修订对照**帮助检查受保护的原文和对象，保留待你判断的意见。重新打开项目可以接着上次的阶段继续。 |

<a id="13个阶段如何推进一篇论文"></a>

## 哪些地方最值得你花时间？

![三次重点审阅，Stage 03 主线、07 图表、08 整稿](guide/review-map.svg)

- **03 · 主线**　请 AI 拿出一页主线，指出最关键的发现和对应证据。方向有偏差，先在这里改。
- **07 · 图表**　让 AI 每次展示一张实际图。看清坐标、单位和组间差异，满意后再看下一张。
- **08 · 整稿**　打开整份中文 Word，让获准的独立读者先说说读到了什么，再和你原本想表达的发现对照。

每个阶段都先看成果。要改就留在原 AI 会话里讨论，满意后请 AI 送审，再回工作台点 **批准本阶段**。研究判断、引文核对和最终定稿由你负责。

[从项目启动到返修，逐阶段查看成果与审阅要点 →](STAGES.md)

## 第一次打开，跟着这三步走

1. **安装和激活。** 下载 [PaperKit-Setup.exe](https://github.com/WangJ226/PaperKit/releases/latest/download/PaperKit-Setup.exe)，[核对 SHA-256](https://github.com/WangJ226/PaperKit/releases/latest/download/PaperKit-Setup.exe.sha256.txt) 后安装。可先点“查看示例成果”，看看合成示例 Word。
2. **打开项目副本。** 选好初稿语言，点击“开始本阶段”或“继续 AI 写作”，选择 WorkBuddy、Codex 或 Claude Desktop。首次配置后重启对应的 AI 客户端。
3. **把提示词发到项目会话。** 点“只复制提示词”，粘贴并发送。请 AI 调用 `project_status`，核对项目和阶段，再告诉你它准备先看什么。

![PaperKit 0.3.68 工作台，合成项目的语言选择和 AI 助手入口](guide/project.png)

**第一次体验**可反复使用 Stage 00–03，一台设备一个项目，每个项目最多 5 篇核心文献。建议选一份你熟悉的研究材料，先看主线能否讲清你的发现。

[查看激活、连接与批准截图 →](GETTING_STARTED.md)　·　[连接遇到问题 →](FAQ.md)

## 图号对了，Word 里贴的也是这张图吗？

**图 1 和图 2 都是滞回曲线，换稿时最容易贴错。** 在图表阶段保留可编辑的 PPT、Python 绘图脚本或可追溯的原件。交付时，把 Word 里的图号、图题和实际嵌图与确认过的导出图逐一核对。图片经过裁切或压缩时，再打开校样检查坐标和图例。

[图源怎么准备？外置图库怎么用？ →](GETTING_STARTED.md#figures)

## 改到第三稿，第一稿纠正的问题又回来了？

![三版核对示例。底稿说墙肢剪力增大，上一版改成剪力占比提高，本版又写回剪力增大。](guide/revision.svg)

假设总剪力从 100 kN 降到 80 kN，墙肢承担的剪力从 40 kN 降到 36 kN。**墙肢剪力下降了，占比却从 40% 升到 45%。** 一句看似顺畅的改写，可能把结论写反。

在 PaperKit 中，你可以交给 AI 三份 Word 和上次的纠错记录。用 PaperKit 定位改回旧说法的段落，再对照原表决定保留哪一句。[复制一段接续提示词 →](GETTING_STARTED.md#revision)

**学位论文分了好几章？** 可以逐章查看改句标色副本，再核对已有合稿。比如第四章换了图，先看合稿里对应的图片是否也更新了。[复制多章核对任务 →](GETTING_STARTED.md#chapters)

## 已有英文稿，可以直接精修吗？

可以。使用完整权益，在英文 DOCX 副本上单独精修。原稿带有红字时，先看 **仅本轮标红**，用修订稿核对删减。Word 另存、重开和校样检查帮助发现交付问题。

![合成英文示例。改写删去空泛引导语，保留轴压比 0.4 和 10% 的组间差异。](guide/polish.svg)

*合成算例的精修示意。删去引导语，把 10% 放到比较词前，保留工况和比较对象。*

[复制英文精修任务 →](GETTING_STARTED.md#english-polish)

## 安装前了解这几件事

- **系统**　Windows 10 / 11 x64，运行环境随包提供。原生 Word 验收需要兼容的 Microsoft Word。当前安装包未做 Authenticode 签名，请核对来源与同版校验值。
- **材料**　项目和阶段成果保存在本机。授权服务处理账号和设备权益。交给 AI 的内容按所选平台的数据政策处理，请先确认可分享范围。
- **版本**　0.3.73 内置候选版 Kit 0.43.0-rc.7 和八套 1.9.0-rc.7 技能资源。对话与模型由自己的 AI 账户提供。此仓库提供公开说明与安装包，应用源码由开发者私有维护。

[版本记录](CHANGELOG.md)　·　[下载与校验](https://github.com/WangJ226/PaperKit/releases/latest)　·　[提交脱敏反馈](https://github.com/WangJ226/PaperKit/issues)

---

**PaperKit** is a Windows workbench for drafting and revising research papers with your own AI assistant. Review the storyline, figures and manuscript before approving each stage. [Download for Windows](https://github.com/WangJ226/PaperKit/releases/latest).
