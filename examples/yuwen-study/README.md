# 语文学习诊断 × 28 天计划

这是「问卷 skill」的完整示例：一份 8 问诊断问卷，填完生成语文提分报告，再接到 28 天计划页。

<p align="center">
  <a href="questionnaire.html"><b>▶ 填写诊断问卷</b></a>
  &nbsp;·&nbsp;
  <a href="plan.html">打开 28 天计划</a>
</p>

<p align="center">
  <img src="../../docs/preview-questionnaire.png" width="42%" alt="诊断问卷首屏">
  <img src="../../docs/preview-result.png" width="42%" alt="诊断报告">
</p>

## 这个示例演示什么

- **一屏一题**：8 个核心问题，移动端优先。
- **条件分支**：第 5 题选「说不清」时，多追问 1 题；题号和进度按可见题数重新计算。
- **多选上限**：薄弱模块最多 2 项，失分题型和习惯最多 3 项。
- **本地保存**：每次选择后写入 localStorage，刷新、退出后能继续。
- **结果页**：2 个优先模块、每日投入、4 周安排、3 个今晚就能做的动作。
- **打印 / PDF**：结果页可直接调用浏览器打印。
- **二次确认**：重新开始会清空答案，先弹自定义确认层。

## 文件

| 文件 | 作用 |
| --- | --- |
| <code>questionnaire.html</code> | 问卷 + 评分 + 报告，单文件、离线可用 |
| <code>plan.html</code> | 原来的 28 天语文计划，作为「结果之后去哪」的落点 |
| <code>../../SKILL.md</code> | 生成这类页面的工作流与约束 |

## 怎么跑

直接双击 <code>questionnaire.html</code>，或在仓库根目录起一个静态服务：

~~~bash
python3 -m http.server 8000
# http://localhost:8000/examples/yuwen-study/questionnaire.html
~~~

没有构建步骤，没有 CDN，没有网络请求。所有答案只写入当前浏览器的 localStorage。

## 题目结构

| 题号 | id | 类型 | 问什么 |
| --- | --- | --- | --- |
| Q1 | grade | 单选 | 年级 |
| Q2 | score | 单选 | 最近一次分数区间 |
| Q3 | goal | 单选 | 这次最想达到的目标 |
| Q4 | time | 单选 | 每天能留给语文的时间 |
| Q5 | modules | 多选（最多 2） | 最想先补的模块 |
| Q5b | focusGuess | 单选，条件显示 | 选「说不清」时追问直觉 |
| Q6 | loss | 多选（最多 3） | 最近一次考试的失分题型 |
| Q7 | habits | 多选（最多 3） | 目前真实在做的习惯 |
| Q8 | rhythm | 单选 | 能坚持的节奏 |

## 结果怎么来

分数不是「语文水平分」，只是**优先级的排序依据**：

1. 每个模块有基础分。
2. 用户选中的模块、目标、分数段、失分题型、习惯缺失分别加权。
3. 按分数取前 2 个模块，同分按固定顺序打破平局。
4. 用这 2 个模块生成：结论、每日节奏、4 周时间线、3 个动作。
5. 同样答案永远得到同样结果；没有随机数。

结果页写的是「建议」，不是分数承诺；也不替代老师诊断。

## 换成别的学科，改哪里

在 <code>questionnaire.html</code> 里搜索：

- <code>var QUESTIONS = [...]</code>：换题、选项、<code>showIf</code>、<code>max</code>。
- <code>var MODULES = {...}</code>：换模块名、解释、动作。
- <code>function scoreAnswers()</code>：换权重。
- <code>function buildTimeline()</code> / <code>buildActions()</code>：换计划节奏。
- <code>var STORAGE_KEY = 'yuwen-diagnosis:v1'</code>：换项目时一定要换 key。
- 结果页里的 <code>plan.html</code>：换成你自己的计划页。

如果换成数学、英语或技能学习，建议保留「2 个优先模块 + 4 周 + 3 个动作」的结构，只换内容和权重。

## 已知边界

- 这是前端演示，不收集数据到服务器，也不支持多人汇总。
- <code>plan.html</code> 是通用计划页，不会自动读取问卷结果；真实项目可以把结果写进 localStorage，或在链接上带参数，再做一次同步。
- 分数区间按 120 分制设计；150 分制用户需要选最接近的相对区间。
- 所有诊断基于自述，不是标准化测验。

## License

MIT
