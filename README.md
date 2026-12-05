# 问卷 skill · Questionnaire Skill

> **主文件：[`SKILL.md`](SKILL.md)**。这是一个给 AI Agent 用的 questionnaire skill：把「问卷设计 → 单文件网页 → 评分 → 结果页」做成一条可复用的工作流。语文学习是仓库里的完整示例。

<p align="center">
  <a href="https://tommy639.github.io/questionnaire-skill/examples/yuwen-study/questionnaire.html"><b>▶ 在线填写语文诊断问卷</b></a>
  &nbsp;·&nbsp;
  <a href="https://tommy639.github.io/questionnaire-skill/examples/yuwen-study/plan.html">查看 28 天提分计划</a>
  &nbsp;·&nbsp;
  <a href="https://tommy639.github.io/questionnaire-skill/">打开 skill 首页</a>
</p>

<p align="center">
  <img src="docs/preview-questionnaire.png" width="44%" alt="语文学习诊断问卷">
  <img src="docs/preview-result.png" width="44%" alt="诊断结果页">
</p>

## 这个 skill 做什么

- **问卷设计**：6–12 题、单选/多选/量表/文本/排序、分支、校验、进度。
- **单文件实现**：内联 CSS/JS，无 CDN、无后端，双击 `file://` 能开，手机优先。
- **结果页**：维度评分、优先级、每日节奏、4 周安排、今晚就能做的 3 件事。
- **学习计划**：把问卷结果落成每日任务、错题回炉、复习日和完成条件。
- **隐私**：答案只写 localStorage；不请求服务器，不埋统计。

## 语文学习示例

`examples/yuwen-study/` 是一份完整的「诊断 → 计划」样例：

| 文件 | 内容 |
| --- | --- |
| [`questionnaire.html`](examples/yuwen-study/questionnaire.html) | 8 题语文学习诊断：年级、分数区间、目标、每日时间、薄弱模块、失分题型、习惯、节奏 |
| [`plan.html`](examples/yuwen-study/plan.html) | 28 天语文提分计划：每日任务、错题回炉、周测、进度 |
| [`README.md`](examples/yuwen-study/README.md) | 示例如何映射到 skill，换学科时改什么 |

示例的评估逻辑是**建议**，不是分数承诺；所有记录只保存在当前浏览器。

## 从模板开始

[`assets/questionnaire-template.html`](assets/questionnaire-template.html) 是一份可直接改的通用模板：5 个核心问题 + 1 个条件追问，含单选、多选上限、文本题、进度、校验、自动保存、结果页、打印和 JSON 导出。

它和语文示例共用同一套视觉语言，但题目、评分和结果文案都是中性的。复制后先改 `QUESTIONS`、`STYLE`、`BLOCK`，再改 `computeResult()` 里的时间线和动作。

## 安装

这个仓库的主文件是根目录的 `SKILL.md`。把 skill 文件放进你的 skills 目录即可：

~~~bash
git clone https://github.com/Tommy639/questionnaire-skill.git
mkdir -p ~/.dsh/skills/questionnaire-skill
cp questionnaire-skill/SKILL.md ~/.dsh/skills/questionnaire-skill/
cp -r questionnaire-skill/references questionnaire-skill/assets ~/.dsh/skills/questionnaire-skill/
~~~

如果你的 skills CLI 支持从仓库安装，也可以直接添加这个仓库；不支持时用上面的手动复制，效果一样。

## 仓库结构

~~~text
.
├── SKILL.md                     # 主文件：完整工作流与约束
├── README.md
├── index.html                   # skill 展示页（GitHub Pages 首页）
├── references/
│   ├── questionnaire-schema.md  # 题目/状态/结果/导出约定
│   ├── design-system.md         # token、组件、移动端、可访问性
│   ├── study-plan-recipe.md     # 从问卷到每日计划的算法
│   └── qa-checklist.md          # 交付前检查
├── assets/
│   └── questionnaire-template.html  # 通用单文件模板
├── examples/
│   └── yuwen-study/
│       ├── questionnaire.html
│       ├── plan.html
│       └── README.md
└── docs/                        # 预览图
~~~

## 改题改哪里

打开示例或模板，找：

- 示例：`QUESTIONS` / `MODULES` / `scoreAnswers()` / `buildResult()`。
- 模板：`QUESTIONS` / `STYLE` / `BLOCK` / `computeResult()`。
- CSS 顶部的 `:root`：主色、纸底、字体。
- `STORAGE_KEY`：换项目时一定要换，避免旧答案串进来。

## 设计原则

一份好问卷应该让填写者：愿意开始、知道还剩几题、填得下去、最后拿到有用的东西。少问一点，问准一点；结果要能解释，也要能行动。

## License

MIT
