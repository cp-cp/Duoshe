# 夺舍.skill

**夺舍.skill** 是一个学术研究辅助 skill，帮助你快速完成文献整理、研究方向分析与想法扩展。

---

## 这个 skill 做什么

输入论文、作者主页、arXiv 链接或研究方向，自动生成结构化 Markdown 研究包：每篇论文摘要、总览 README、可落地的研究想法列表。

---

## 使用示例

直接描述你的需求，例如：

```
帮我分析某位学者的论文，整理主要研究方向并列出可扩展的研究想法。
```

```
分析这篇论文：https://arxiv.org/abs/2310.XXXXX
```

```
我在研究 continual learning，帮我梳理近年代表性工作并生成研究方向列表。
```

## 输出结构

Skill 会在当前目录下生成一个文件夹：

```
scholar_<author_or_topic>_papers/
├── README.md          # 总览：作者/主题概况、论文目录、整体判断
├── idea_list.md       # 研究想法清单（含动机、方法、实验设计、风险）
├── 01_paper_slug.md   # 逐篇分析
├── 02_paper_slug.md
└── ...
```

---

## 项目结构

```
Duoshe/
├── README.md
└── duoshe/
    ├── SKILL.md                    # Skill 定义与使用规范
    ├── agents/
    │   └── openai.yaml             # OpenAI agent 接口配置
    └── references/
        └── idea_patterns.md        # 研究想法生成模式参考库
```

---

## License

MIT
