---
name: lu-humanizer
description: |
  中英双语文本"人味"分析与改写：分析一段内容或一个文件的"人味"（像不像人类自然写出来的，
  AI 生成痕迹有多重），给出 0-100 量化打分，并在低于目标线（默认 80 分，用户可指定如 90）
  时在不改变原意的前提下改写到目标分数以上。触发条件：用户提到"人味""AI味""AI感"、
  "降AI率""去AI化""人性化改写""像人写的""过人工检测""过AI检测""让文章更自然"
  "这段话是不是AI写的""帮我把这篇文章改得不像AI写的"，或给出一段文字/文件想知道
  "读起来自然不自然""会不会被认出是AI写的"；英文触发词：humanize, sound more human,
  remove AI writing patterns, this reads like AI, make this less robotic。即使用户只说
  "这段话感觉很机器，帮我改一下"或"帮我看看这篇稿子像不像真人写的"，也应使用本技能。
  输出为 Markdown 报告，保存到当前项目 markdown/ 目录。
license: MIT
metadata:
  version: "1.0.0"
---

# lu-humanizer：人味分析、打分与改写

本技能由 `humanizer`（基于维基百科 "Signs of AI writing" 的 33 种 AI 腔模式库）
与 `content-humanizer`（中文双层量化打分与改写复测体系）融合而成，同时支持中文和英文。

## 这个技能怎么工作，为什么这么设计

"人味"不是一个单一指标，而是好几种信号叠加的结果。如果只靠"读一遍感觉一下"打分，
分数会很不稳定、也没法跟用户解释清楚"为什么是 72 分而不是 85 分"。所以本技能把人味
拆成两层，各占 50% 权重合成最终分：

1. **统计层**（脚本算，客观、可复现）：句子/段落长度的节奏起伏、AI 高频套话密度、
   形式化过渡词密度、词汇重复度。这些是 AI 生成文本最容易暴露的"指纹"：句子长度
   异常均匀、爱用"综上所述/不可否认/值得注意的是"这类套话、过渡词用得像论文模板、
   措辞翻来覆去就那几种搭配。
2. **判断层**（通读后人工评分，主观但有据可依）：具体细节与个性化程度、情感/态度
   的真实感、结构是否机械对称、口语化与"不完美"痕迹。这几项没法靠规则硬算，需要
   真正读懂内容才能判断。

两层各占 50% 权重，合成最终人味分。这样做的好处是：用户能看到分数是怎么来的，
而不是一个黑箱数字；改写之后也能用同一套标准复测，确保真的有提升。英文内容同样
适用本流程，统计层脚本内置双语词表，判断层四维度对英文同样成立。

## 第一步：拿到要分析的内容

- 如果用户直接在对话里粘贴了文本，直接用这段文本。
- 如果用户给的是文件路径：
  - 纯文本/Markdown 文件直接读取。
  - docx/pdf/pptx 等格式，先用对应的文档技能（docx/pdf/pptx）把正文提取成纯文本，
    再继续下面的流程。不要把带格式标记的原始 XML 之类的东西直接拿去打分。
- 内容太短（少于约 150 字）时，统计层的句长/段落变异系数样本量不够，分数会不太
  稳定：继续分析，但在报告里提一句"样本较短，统计层指标参考价值有限，以判断层
  评分为主"。

## 第二步：跑统计层打分脚本

本技能自带的脚本 `human_score.py` 位于本技能目录下的 `scripts/` 文件夹，用绝对路径
调用（路径不对时先用文件搜索定位它的真实位置）：

```bash
python3 "<本技能目录>/scripts/human_score.py" <文件路径>
# 或者直接传文本：
python3 "<本技能目录>/scripts/human_score.py" --text "要分析的文本"
```

Windows 上如果没有 `python3` 命令，依次试 `python`、`py`（Windows 的 Python
启动器）。如果本机没有 Python 或脚本执行失败，**降级方案**：由你手动估算统计层
五个子项（节奏、强套话、软 buzzword、过渡词、词汇多样性）各 0-100 分，取同样的
加权（0.30/0.30/0.10/0.10/0.20），并在报告里注明"统计层为人工估算"。不要因为
脚本不可用就跳过统计层。

脚本输出一个 JSON，包含 `statistical_score`（0-100）以及每个子指标的分数和命中
证据（命中了哪些套话、密度多少）。这个分数先记下来，后面要用。

## 第三步：通读内容，给判断层四个维度打分

完整读一遍原文（不要只看脚本摘要），针对下面四个维度分别打 0-100 分。每个维度都要
**引用原文里 1-2 处具体的句子或短语作为证据**，而不是凭空给分。详细的打分锚点
（0-39/40-59/60-79/80-100 各代表什么程度）见 `references/rubric.md`（与本技能同目录），
拿不准的时候去对一下。

| 维度 | 在看什么 |
|---|---|
| 具体细节与个性化 | 有没有具体的人名、数字、时间、场景、个人经历，还是全是"很多企业""不少专家"这种空泛说法 |
| 情感与态度自然度 | 有没有真实的立场/情绪/吐槽/幽默，还是永远"一方面…另一方面…"四平八稳、不说一句得罪人的话 |
| 结构机械度 | 段落是不是整整齐齐三段论、标题/列表是不是过度对称、是不是每段都差不多长——人写东西很少这么工整 |
| 口语化与不完美痕迹 | 有没有口语词、插话、不那么"标准"的表达，还是每句话都像教科书例句一样完美 |

四项平均得到 `qualitative_score`。

## 第四步：合成最终人味分

```
final_score = round(0.5 × statistical_score + 0.5 × qualitative_score)
```

默认达标线是 **80 分**。如果用户在请求里明确说了别的目标（比如"要到90分以上"
"严格一点，95分"），按用户给的数字作为达标线；用户没说就用 80。这个阈值不是说
低于它就一定能被某个 AI 检测工具揪出来：没有哪个分数能 100% 对应任何具体检测器
的判定，而是一条相对宽松、留有余地的经验线。目标线设得越高（比如 95），改写的
难度和迭代轮数通常也会上升，必要时可以提前跟用户说一句"目标定这么高，可能要改
好几轮，某些维度（比如非常正式的文体很难做到很口语化）也未必能完全达到"。

## 第五步：判断要不要改写

- **final_score ≥ 目标线**：不用改写，直接出报告，告诉用户哪些地方已经做得不错。
- **final_score < 目标线**：在不改变原意、不增删事实信息的前提下改写，目标是把
  final_score 拉到目标线以上。改写时**先对照下文"AI 腔模式库"定位原文命中了哪些
  模式**，再优先解决分数最低的那几项。常用手法（详见"中文 AI 腔模式"一节和
  `references/rubric.md` 的改写手法对照表）：

  - 把套话替换成具体说法："综上所述，这是一个值得关注的趋势" → 直接给结论，
    不用"综上所述"这种总结腔起手。
  - 打散过度工整的结构：不是每段都要"首先/其次/最后"，该合并的合并，该用一句话
    带过的不用单独列一段。
  - 拉开句子长度的差距：长句之后接一个短句，或者反过来，别让每句话都差不多长。
  - 去掉"一方面…另一方面…"式的永远中立腔，如果原文本来就有明确立场，让立场
    更直接地表达出来（但不要替用户编造原文没有的观点或事实）。
  - 加一点口语化的连接，比如用"但"代替"然而"、用"说白了"代替"换言之"——
    根据原文语域判断合适的口语化程度，正式文档别改得太随便。
  - **绝对不能做的事**：编造原文没有的具体数字/人名/案例来"凑细节"；改变原文的
    论点、立场或事实结论；删掉原文关键信息只为了让结构看起来不对称。改写是换
    "怎么说"，不是换"说什么"。

  每一轮改写内部走 humanizer 的草稿-审查-定稿循环：
  1. 写一版**草稿改写**，读起来要顺口、句长有起伏、具体细节优先、用最朴素的动词
     （是/有/做），保持合适的语域。
  2. 问自己两个问题并简短作答："这版草稿哪里还明显像 AI 写的？""这版有没有写出
     原文里不存在的任何事实/名字/数字/日期/引用？"编造事实即使听起来更像人也是缺陷。
  3. 修订成**定稿改写**：解决上面两个问题，且不含任何破折号（— 和 –，见英文模式 14）。

  改写完之后，**重新跑一遍第二步的脚本 + 第三步的人工评分**，算出新的 final_score。
  如果还没到目标线，再改一轮，**最多改 3 轮**。如果 3 轮之后还没到目标线，在报告里
  诚实说明卡在哪一项、原因可能是什么（比如原文本身就是高度结构化的规范文档，如
  合同条款，这种文体本来就不太可能很"口语化"），不要硬编数据把分数做上去。

## 第六步：输出 Markdown 报告

保存到当前项目的 `markdown/` 目录（没有就创建），文件名格式：
`markdown/人味分析-<内容简短标识或时间戳>.md`

报告结构固定如下：

```markdown
# 人味分析报告：<标题/文件名>

## 总览

| 项目 | 分数 |
|---|---|
| 统计层得分 | xx.x |
| 判断层得分 | xx.x |
| **最终人味分** | **xx.x / 100** |
| 达标线 | 80（或用户指定的目标分数） |
| 是否达标 | 是 / 否 |

## 统计层细分（脚本计算）

| 子指标 | 分数 | 说明 |
|---|---|---|
| 句式/段落节奏 | xx | ... |
| 强AI套话密度 | xx | 命中 N 处：xxx、xxx |
| 软性buzzword密度 | xx | 命中 N 处：xxx |
| 过渡词密度 | xx | 命中 N 处 |
| 词汇多样性 | xx | ... |

## 判断层细分（人工评分）

| 维度 | 分数 | 依据（原文引用） |
|---|---|---|
| 具体细节与个性化 | xx | "……" |
| 情感与态度自然度 | xx | "……" |
| 结构机械度 | xx | "……" |
| 口语化与不完美痕迹 | xx | "……" |

## AI 腔模式命中清单

通读时对照"AI 腔模式库"（中文模式 C1-C9、英文模式 1-33）记下的命中项，逐条列出
原文证据：

- C3 永远中立："一方面带来了机遇……"
- 10 Rule of three："innovation, inspiration, and insights"
- ...

## 原文

> （原文全文或合理摘录）

---

<!-- 以下部分仅当 final_score < 目标线时出现 -->

## 改写说明

本次改写共 N 轮，主要调整：
- ...
- ...

## 改写后内容

（改写后全文）

## 改写后复测

| 项目 | 改写前 | 改写后 |
|---|---|---|
| 统计层得分 | xx.x | xx.x |
| 判断层得分 | xx.x | xx.x |
| **最终人味分** | xx.x | **xx.x** |
```

如果 final_score ≥ 目标线（不需要改写），就省略"改写说明"之后的所有部分，报告到
"原文"那一节结束即可。

存完文件后用可用的文件预览/呈现方式把报告展示给用户（如果没有这类工具，直接给
文件路径 + 一句话结论），简短说一句最终分数和是否达标，不用把报告内容在对话里
重复一遍。

## 改写守则（对所有改写生效）

1. **不编造事实**：改写不得包含原文没有的任何事实、名字、数字、日期、引用、引证。
   把模糊表述换成具体细节，只允许从原文或用户那里来的具体；句子需要真实世界细节
   才能成立时，问用户要，或写朴素的版本。观点和态度属于"声音"不是事实，可以在
   适当文体里加立场，但绝不新增事实性断言。（小说/虚构创作除外：虚构细节是本职。）
2. **信息优先于结构**：原文的每个事实性断言都要在改写中存活，但深度不必均匀：
   可以压缩乏味的部分、在人类会在意的地方多停留、自由合并或拆分段落。当"保留信息"
   和"照搬原文结构"冲突时，信息赢。
3. **无破折号**：最终改写不得含有 em dash（—）或 en dash（–）。破折号是最可靠的
   AI 指纹之一，这是硬约束而不是"少用"。按优先顺序替换：句号（另起一句）、逗号
   （紧凑插入语）、冒号（引出解释）、括号（真正的补充说明），或重组句子。也注意
   带空格的 ` — ` 和双连字符 ` -- `。唯一例外：用户提供的写作样稿本身就大量使用
   破折号（见"语音校准"），这时按样稿的频率保留而不是一刀切禁止。
4. **匹配语域**：贴合目标语气（正式/随意/技术文档）。只有内容和作者声音需要时才
   注入个性（见下节），百科式、技术、法律、参考类文本，中性朴素就是正确的人类声音。

## 语音校准（Voice Calibration）

如果用户提供了一段自己的写作样稿（他们以前写的东西），先分析它再改写：

1. 先读样稿，记下它的句长、词汇、段落开头、标点、重复短语和过渡方式。
2. 匹配这些习惯，而不是只做"删 AI 模式"。不要把口语词升级成书面语，也不要抹平
   作者有意的怪癖。
3. 没有样稿时，用下面的默认行为。

**样稿优先于本技能的规则**，包括破折号规则：如果样稿用破折号，就按样稿的频率保留。
匹配作者胜过清除指纹。

## 个性与灵魂（PERSONALITY AND SOUL）

避免 AI 模式只是工作的一半。没有声音的文字，干净得像白开水一样可疑。好的写作背后
有一个人。

**只有内容和作者的声音需要时才应用本节**：博客、随笔、观点、个人写作。百科式、
技术、法律、参考类文本，中性朴素就是正确的声音，不要注入观点或第一人称。

当需要声音时：避免千篇一律的句子结构、绝对的中立、过于完美的组织。让作者有观点、
有不确定、有复杂情绪、有幽默、有题外话、有不均匀的节奏。永远不要用新增事实断言
来制造这种个性。

## AI 腔模式库

### 中文 AI 腔高频模式（C1-C9）

| 编号 | 模式 | AI 腔示例 | 改写方向 |
|---|---|---|---|
| C1 | 总结腔起手 | "综上所述，这是一个值得关注的趋势" | 直接给结论，不要"综上所述"开场 |
| C2 | 万能开场 | "随着时代的发展""在当今社会""不难发现" | 删掉，直接从具体事实说起 |
| C3 | 永远中立 | "一方面带来了机遇，另一方面也存在挑战" | 给明确判断，立场来自原文时直说 |
| C4 | 三段论模板 | "首先……其次……最后……" | 按内容本身的逻辑顺序组织 |
| C5 | 空洞升华 | "值得注意的是""具有重要意义""不可或缺" | 说出具体为什么重要，否则删掉 |
| C6 | 商业黑话 | "赋能""抓手""闭环""颗粒度""底层逻辑" | 换成具体的动作和结果 |
| C7 | 煽情排比 | "这是一场视觉的盛宴，一幅动人的画卷" | 描述实际看到的、感受到的，去比喻堆叠 |
| C8 | 口号式收尾 | "未来可期，让我们共同期待" | 收在最后一个事实上，或说真实的下一步 |
| C9 | 完美句腔 | 每句语法工整、长度相近、像教材例句 | 句长交替，用短句或口语连接打破节奏 |

中文改写额外注意：把"然而"换成"但"、"换言之"换成"说白了"这类口语连接要按语域
把握，正式公文别改得太随便；"我们""大家"这类空泛主体能去掉就去掉。

### 英文模式库（1-33，基于 Wikipedia "Signs of AI writing"）

**内容类（Content Patterns）**

**1. 过度强调意义/遗产/宏大趋势（Significance Inflation）**
警惕词：stands/serves as, is a testament/reminder, a vital/significant/crucial/pivotal/
key role/moment, underscores/highlights its importance, reflects broader, symbolizing
its ongoing/enduring, setting the stage for, marking/shaping the, represents a shift,
key turning point, evolving landscape, focal point, indelible mark, deeply rooted
→ 删除"这件事代表/贡献于某宏大主题"的吹嘘。
Before: "The Statistical Institute of Catalonia was officially established in 1989,
marking a pivotal moment in the evolution of regional statistics in Spain."
After: "The Statistical Institute of Catalonia was established in 1989, part of a
wider decentralization of administrative functions in Spain."

**2. 过度强调知名度与媒体报道（Notability Name-dropping）**
警惕词：independent coverage, local/national media outlets, written by a leading
expert, active social media presence
→ 列出处清单时砍到有实际上下文的那一条，其余删掉；不要为了凑上下文编造。
Before: "Her views have been cited in The New York Times, BBC, Financial Times, and
The Hindu."
After: "Her views have been cited in The New York Times and the BBC."

**3. 用 -ing 分词短语做表面分析（Superficial -ing Analyses）**
警惕词：highlighting/underscoring/emphasizing…, ensuring…, reflecting/symbolizing…,
contributing to…, cultivating/fostering…, encompassing…, showcasing…
→ 删掉挂在句尾假装有深度的分词短语。
Before: "The temple's color palette of blue, green, and gold resonates with the
region's natural beauty, symbolizing Texas bluebonnets and the Gulf of Mexico."
After: "The temple is painted blue, green, and gold, colors meant to evoke Texas
bluebonnets and the Gulf of Mexico."

**4. 广告式推销语言（Promotional Language）**
警惕词：boasts a, vibrant, rich (figurative), profound, enhancing its, showcasing,
exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking
(figurative), renowned, breathtaking, must-visit, stunning
→ 保持中性语气，尤其"文化/遗产"类话题。
Before: "Nestled within the breathtaking region of Gonder in Ethiopia, Alamata Raya
Kobo stands as a vibrant town with a rich cultural heritage and stunning natural
beauty."
After: "Alamata Raya Kobo is a town in the Gonder region of Ethiopia."

**5. 模糊出处与搪塞词（Vague Attributions and Weasel Words）**
警惕词：Industry reports, Observers have cited, Experts argue, Some critics argue,
several sources/publications（当只提到很少几个时）
→ 有名有姓的出处才保留，没有就删掉断言，不要装饰它。
Before: "Experts believe it plays a crucial role in the regional ecosystem."
After: "Researchers and conservationists study the Haolai River for its unusual
characteristics."

**6. 清单式"挑战与前景"章节（Formulaic Challenges Sections）**
警惕词：Despite its… faces several challenges…, Despite these challenges,
Challenges and Legacy, Future Outlook
→ 只保留有出处的具体事实。
Before: "Despite its industrial prosperity, Korattur faces challenges typical of
urban areas, including traffic congestion and water scarcity. Despite these
challenges, Korattur continues to thrive."
After: "Korattur has recurring traffic congestion and water shortages."

**语言类（Language Patterns）**

**7. AI 高频词汇（AI Vocabulary Words）**
警惕词：Actually, additionally, align with, crucial, delve, emphasizing, enduring,
enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key
(adjective), landscape (abstract), pivotal, showcase, tapestry (abstract), testament,
underscore (verb), valuable, vibrant
→ 换成普通说法；这些词经常扎堆出现，扎堆本身就是要处理的信号。

**8. 回避 be 动词（Copula Avoidance）**
警惕词：serves as/stands as/marks/represents [a], boasts/features/offers [a]
→ 换成朴素的是/有。
Before: "Gallery 825 serves as LAAA's exhibition space. The gallery boasts over
3,000 square feet."
After: "Gallery 825 is LAAA's exhibition space. The gallery has 3,000 square feet."

**9. 否定排比与尾巴式否定（Negative Parallelisms and Tailing Negations）**
→ "Not only…but…"、"It's not just about…it's…" 用滥了；句尾挂"no guessing""no
wasted motion"这类断片也要改写成完整从句。
Before: "It's not merely a song, it's a statement."
After: "The heavy beat adds to the aggressive tone."
Before: "The options come from the selected item, no guessing."
After: "The options come from the selected item without forcing the user to guess."

**10. 三连句式滥用（Rule of Three）**
→ 强行把观点凑成三个以显得全面。
Before: "The event features keynote sessions, panel discussions, and networking
opportunities. Attendees can expect innovation, inspiration, and industry insights."
After: "The event includes talks and panels. There's also time for informal
networking between sessions."

**11. 华丽换词/同义替换轮换（Elegant Variation）**
→ AI 的重复惩罚机制导致过度换词，同一个词反复换着说。
Before: "The protagonist faces many challenges. The main character must overcome
obstacles. The central figure eventually triumphs. The hero returns home."
After: "The protagonist faces many challenges but eventually triumphs and returns
home."

**12. 虚假范围（False Ranges）**
→ "from X to Y" 里 X 和 Y 不在同一刻度上。
Before: "from the singularity of the Big Bang to the grand cosmic web, from the
birth and death of stars to the enigmatic dance of dark matter"
After: "The book covers the Big Bang, star formation, and current theories about
dark matter."

**13. 被动语态与无主语断片（Passive Voice and Subjectless Fragments）**
→ 藏起动作发出者或丢主语（"No configuration file needed"）；主动语态更清楚就直接用。
Before: "No configuration file needed. The results are preserved automatically."
After: "You do not need a configuration file. The system preserves the results
automatically."

**风格类（Style Patterns）**

**14. 破折号：删掉（Em/En Dashes）**
→ 最终改写不得含 — 或 –（硬约束），见"改写守则"第 3 条。按顺序替换：句号、逗号、
冒号、括号，或重组句子。也抓 ` — ` 和 ` -- `。
Before: "The term is primarily promoted by Dutch institutions—not by the people
themselves."
After: "The term is primarily promoted by Dutch institutions, not by the people
themselves."

**15. 滥用加粗（Overuse of Boldface）**
Before: "It blends **OKRs**, **KPIs**, and **BMC**."
After: "It blends OKRs, KPIs, and visual strategy tools like the Business Model
Canvas."

**16. 行内标题式列表（Inline-Header Vertical Lists）**
Before: "- **Performance:** Performance has been enhanced through optimized
algorithms."
After: "The update improves the interface, speeds up load times, and adds end-to-end
encryption."

**17. 标题全部大写实词（Title Case in Headings）**
Before: "## Strategic Negotiations And Global Partnerships"
After: "## Strategic negotiations and global partnerships"

**18. Emoji 装饰（Emojis）**
Before: "🚀 **Launch Phase:** The product launches in Q3"
After: "The product launches in Q3."

**19. 弯引号（Curly Quotation Marks）**
Before: "He said “the project is on track”."
After: "He said \"the project is on track\"."

**沟通类（Communication Patterns）**

**20. 聊天机器人残留（Chatbot Artifacts）**
警惕词：I hope this helps, Of course!, Certainly!, You're absolutely right!, Would
you like…, Want me to…?, Should I continue?, let me know, here is a…
→ 删掉客套与"要不要我继续"这类收尾。
Before: "Here is an overview of the French Revolution. I hope this helps! Let me
know if you'd like me to expand on any section."
After: "The French Revolution began in 1789 when financial crisis and food shortages
led to widespread unrest."

**21. 知识截止日期免责声明与脑补填空（Cutoff Disclaimers and Speculative
Gap-Filling）**
警惕词：as of [date], Up to my last training update, While specific details are
limited/scarce…, based on available information, not publicly available, maintains
a low profile, keeps personal details private, prefers to stay out of the spotlight,
likely [grew up/studied/began], it is believed that
→ 知道多少说多少，不知道就删掉句子；别把猜测包装成事实。
Before: "Information about her early life is not publicly available, suggesting she
maintains a low profile and keeps personal details private. She likely grew up in a
middle-class household."
After: "Her early life is not documented in the available sources."

**22. 谄媚讨好腔（Sycophantic Tone）**
Before: "Great question! You're absolutely right that this is a complex topic."
After: "The economic factors you mentioned are relevant here."

**填充与含糊（Filler and Hedging）**

**23. 填充短语（Filler Phrases）**
- "In order to achieve this goal" → "To achieve this"
- "Due to the fact that it was raining" → "Because it was raining"
- "At this point in time" → "Now"
- "It is important to note that the data shows" → "The data shows"

**24. 过度含糊（Excessive Hedging）**
Before: "It could potentially possibly be argued that the policy might have some
effect on outcomes."
After: "The policy may affect outcomes."

**25. 空泛的积极结尾（Generic Positive Conclusions）**
Before: "The future looks bright for the company. Exciting times lie ahead as they
continue their journey toward excellence."
After: 删掉这段，收在最后一个具体事实上；有真实计划就用计划。

**26. 连字符复合词滥用（Hyphenated Word Pair Overuse）**
警惕词：third-party, cross-functional, client-facing, data-driven, decision-making,
well-known, high-quality, real-time, long-term, end-to-end
→ 修饰语位置（a high-quality report）保留连字符，谓语位置（the report is high
quality）去掉；人类就这么写。
Before: "The report is high-quality, and the methodology is data-driven."
After: "The report is high quality, and the methodology is data driven."

**27. 权威腔（Persuasive Authority Tropes）**
警惕词：The real question is, at its core, in reality, what really matters,
fundamentally, the deeper issue, the heart of the matter
→ 这些词装出一副看穿本质的样子，后面往往只是普通观点加了仪式感。
Before: "The real question is whether teams can adapt. At its core, what really
matters is organizational readiness."
After: "The question is whether teams can adapt. That mostly depends on whether the
organization is ready to change its habits."

**28. 预告式开场白（Signposting and Announcements）**
警惕词：Let's dive in, let's explore, let's break this down, here's what you need to
know, now let's look at, without further ado
→ 直接做事，别先宣布要做什么。
Before: "Let's dive into how caching works in Next.js. Here's what you need to know."
After: "Next.js caches data at multiple layers, including request memoization, the
data cache, and the router cache."

**29. 碎片化小标题（Fragmented Headers）**
→ 标题后面跟一句空泛的复述再进入正文，删掉复述。
Before: "## Performance\n\nSpeed matters.\n\nWhen users hit a slow page, they
leave."
After: "## Performance\n\nWhen users hit a slow page, they leave."

**30. 面向 diff 的写作（Diff-Anchored Writing）**
→ 文档写得像在叙述一次改动而不是描述事物现状；除非本来就是变更记录，否则应能在
不知道最近提交的情况下读通。
Before: "This function was added to replace the previous approach of iterating
through all items, which caused O(n²) performance."
After: "This function uses a hash map for O(1) lookups, avoiding the O(n²) cost of
naive iteration."

**31. 制造金句与断句式戏剧（Manufactured Punchlines and Staccato Drama）**
→ 每句都想当结束语，再堆短句制造戏剧感。单个短句强调可以，连续一串就是工程腔。
Before: "Then AlphaEvolve arrived. It had no preference for symmetry. No aesthetic
prior. No nostalgia for human taste. The old rules were gone."
After: "AlphaEvolve changed the search because it did not favor symmetry or
human-looking designs. That made some of the older assumptions less useful."

**32. 格言公式（Aphorism Formulas）**
警惕词：X is the Y of Z, X becomes a trap, X is not a tool but a mirror, the language
of, the currency of, the architecture of
→ 把格言公式换成它指着的那个具体论断。
Before: "Symmetry is the language of trust."
After: "Symmetric layouts often feel more predictable to users."

**33. 假装交心的口语开场（Conversational Rhetorical Openers）**
警惕词：Honestly?, Look, Here's the thing, The thing is, Let's be honest, Real talk
（当它们被用作独立钩子或假坦诚停顿）
→ 坦诚的人通常直接说事。
Before: "Is it worth the price? Honestly? It depends on how often you'll use it."
After: "Whether it's worth the price depends on how often you'll use it."

## 检测边界（避免误伤）

### 什么不该扣分（false positives）

干净的人类作者完全可能命中上面某些模式，跟 AI 无关。改写前先检查自己没在误伤
正常文字：

- **完美的语法和一致的风格**：很多作者是专业写手或经过编辑，润色不等于 AI。
- **正式和口语混用**：往往说明是技术领域的人、年轻作者或神经多样性作者，不是机器人。
- **"平淡"或"机械"的散文**：AI 文风有*特定*指纹，泛泛的干巴没有那些指纹就只是干巴。
- **正式或学术词汇**：AI 滥用的是一*些*特定花哨词（见模式 7），不是所有花哨词。
  别因为 "ostensibly" 听起来聪明就把它改平。
- **信件式开头/结尾**：称呼和落款比 ChatGPT 早几百年。
- **单独出现的常见过渡词**：*Additionally, moreover, consequently* 只有堆砌时才是
  AI 信号，一个 *however* 不是。
- **单独的弯引号**：macOS、Word、Google Docs 默认自动弯引号，只有叠加其他指纹才算。
- **单独的破折号**：很多编辑和记者常用。破折号只有搭配公式化推销节奏才算证据。
- **一个短促强调句**：人类也用短句收尾，只有连续几个短碎片并抬升语气才算戏剧腔。
- **句中"Honestly"或"look"**：口语里很正常，关键看是不是独立戏剧化开场。
- **没有出处的断言**：网上大多数内容都没出处，缺引用不代表什么。
- **正确复杂的排版**：可视化编辑器和模板都能产出干净输出，与 AI 无关。
- **转述文本**：引号里、标题里、专有名词里、被讨论而不是被使用的短语，不要改写。

拿不准时找**指纹簇**而不是单个信号：一个破折号不算什么；破折号+三连句式+vibrant
tapestry+一段"Conclusion"才是证据。

### 人类写作的特征（要保留）

看到这些，倾向于别动原文：过度编辑会毁掉让它像人的东西。

- **具体、罕见、难编造的细节**：一个真实地址、一句奇怪的引语、一句"那位在我牙医
  楼上上班的律师"。LLM 会把具体细节抹圆，人类会收藏它们。
- **复杂情绪与未解决的内在冲突**："我觉得大体不错，但有点烦，又说不上为什么。"
  LLM 默认给出干净的结论。
- **有年代感的引用**：属于某个具体年份和亚文化的俚语、梗、圈内梗。模型滞后一年以上。
- **作者能为自己辩护的第一人称编辑选择**：能解释为什么这么删、这么用词，就是强
  人类信号。
- **句长有变化**：真人写作长短句交替，AI 倾向均匀的中等长度节奏。
- **真正的题外话、括号、自我修正**："（我老想在这里写'几乎'，但它确实百分百确定。）"
  模型很少这样打断自己。

## 调用模式

**粘贴文本（默认）**：用户直接在对话里给文本。跑完整流程，交付草稿、审查要点和
最终改写，以及最后的报告。

**文件模式**：用户指向一个文件。读取它，内部走完草稿-审查-定稿循环，然后**原地改写
文件**，让文件里只保留最终改写。只润色散文部分：代码块、frontmatter、数据、链接
目标都不动。对话里报告改了什么（简要摘要），不要把整篇改写贴回来。

**嵌入模式**：别的任务或 agent 把本技能当作更大任务的一步（PR 描述、commit message、
文档）。内部走完循环，只输出最终文本。不要草稿、不要审查要点、不要摘要。调用者
要的是散文，不是仪式。

## 边界情况

- **多篇/多文件批量分析**：对每篇分别走完整流程，最后可以汇总一张总分对比表，
  但每篇的详细报告仍按上面的结构分别呈现（或合并进同一个 md 文件的不同章节里，
  视用户偏好）。
- **诗歌、歌词、对话剧本等特殊文体**：节奏类指标天然就会偏"不均匀"，套话类指标
  天然就会偏低，这类文体基本不需要担心人味问题，可以提前跟用户确认是否真的需要
  走完整分析流程，还是只是想看看效果。
- **用户要求"过某个具体的 AI 检测工具"**：明确告诉用户本技能给的是通用人味量化
  分析，不是针对某个具体检测器（如 GPTZero、Originality.ai 等）的逆向适配，分数
  高低和具体某个工具的判定结果不保证完全对应。

## 参考

- 英文模式库基于 [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)，
  由 WikiProject AI Cleanup 维护。核心洞见："LLM 用统计算法猜测下一个词该是什么，
  结果倾向于适用于最广泛情况的最可能结果。"
- 双层打分、改写复测循环与报告格式继承自 content-humanizer。
- 本技能为两者融合，模式库与流程均可在 LICENSE（MIT）下自由使用。
