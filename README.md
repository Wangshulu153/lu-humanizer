# lu-humanizer

中英双语文本"人味"分析、打分与改写技能。由两个现有技能融合而成：

- **humanizer**（基于维基百科 "Signs of AI writing"，33 种 AI 腔模式库 + 改写守则）
- **content-humanizer**（中文双层量化打分：统计层脚本 + 判断层人工评分，改写复测循环）

## 融合后的能力（取长补短）

| 能力 | 来源 |
|---|---|
| 33 种英文 AI 腔模式库（含 before/after 例句） | humanizer |
| 9 种中文 AI 腔高频模式（总结腔、万能开场、永远中立、商业黑话等） | 融合新增，基于 content-humanizer 词表 |
| 误伤防护（哪些信号不该扣分）+ 人类写作特征清单 | humanizer |
| 不编造事实、无破折号、语音校准等改写守则 | humanizer |
| 0-100 双层打分（统计层 50% + 判断层 50%） | content-humanizer |
| 达标线（默认 80）+ 改写后复测循环（最多 3 轮） | content-humanizer |
| 结构化 Markdown 报告输出 | content-humanizer |
| 中英文触发词（"人味""AI味" / humanize, less robotic） | 融合 |

## 目录结构

```
lu-humanizer/
├── SKILL.md              # 主技能文件（流程 + 双语模式库 + 改写守则）
├── scripts/
│   └── human_score.py    # 统计层打分脚本（中英双语词表，纯 Python 标准库）
├── references/
│   └── rubric.md         # 判断层评分锚点 + 改写手法对照表
├── README.md
└── LICENSE               # MIT
```

## 用法

直接说"帮我看看这段话像不像 AI 写的"、"这段太机器了，改一下"、"humanize this"，
或者给文件路径。完整流程见 SKILL.md。评分脚本可单独使用：

```bash
python3 scripts/human_score.py --text "要分析的文本"
python3 scripts/human_score.py 文件路径.md
```

## 与原来两个技能的关系

`lu-humanizer` 功能覆盖 `humanizer` 和 `content-humanizer` 两者。建议在确认本技能
工作正常后，删除或禁用原来的两个技能，避免同一请求同时触发三个技能造成混乱。
