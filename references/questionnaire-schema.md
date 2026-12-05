# 问卷数据与状态约定

这份文档给 ⟦assets/questionnaire-template.html⟧ 和自建实现共用。目标是：题目是数据，渲染是通用逻辑，结果是一个纯函数。

## 1. 顶层结构

~~~js
const SURVEY = {
  meta: {
    id: "yuwen-diagnosis",
    version: 1,
    title: "语文学习诊断",
    storageKey: "questionnaire:yuwen:v1",
    accent: "#C23B3B"
  },
  intro: {
    kicker: "语文提分 · 8 问诊断",
    title: "把语文的力气，用在会提分的地方。",
    subtitle: "8 个问题，生成你的 28 天语文提分侧重。",
    bullets: ["约 2 分钟", "答案只保存在本机", "没有标准答案"],
    note: "这不是考试，按最近一次考试的真实情况选就好。"
  },
  questions: [ /* 见下 */ ],
  result: function result(answers) { /* 返回结果对象 */ }
};
~~~

## 2. 题目对象

~~~js
{
  id: "modules",              // 稳定、唯一、英文
  section: "学情",            // 可选，分节时显示
  type: "multi",              // single | multi | scale | text | rank
  title: "最想先补的是哪一块？",
  help: "最多选 2 项。选你最想先看到变化的那块。",
  required: true,
  max: 2,
  options: [
    { value: "basic", label: "基础积累", desc: "字音字形、默写、病句" },
    { value: "reading", label: "现代文阅读" },
    { value: "writing", label: "作文" },
    { value: "unsure", label: "说不清，先诊断" }
  ],
  showIf: { id: "grade", equals: "j3" }
}
~~~

### 类型

| type | 答案形状 | 说明 |
| --- | --- | --- |
| ⟦single⟧ | string | 单选；选项互斥 |
| ⟦multi⟧ | string[] | 多选；必须设 ⟦max⟧ |
| ⟦scale⟧ | number | 量表；默认 1–5，可配 ⟦min⟧ / ⟦max⟧ / ⟦labels⟧ |
| ⟦text⟧ | string | 短文本/长文本；配 ⟦placeholder⟧ / ⟦maxlength⟧ |
| ⟦rank⟧ | string[] | 排序；最多 5 项；移动端用上下按钮而不是拖拽 |

### 显示条件

~~~js
showIf: { id: "modules", includes: "unsure" }
showIf: { id: "score", equals: "unknown" }
showIf: { id: "role", in: ["teacher", "parent"] }
~~~

只支持这三种；不要写任意 JS 表达式，避免恢复数据时执行不可信代码。

可见题计算：

~~~js
function visibleQuestions(questions, answers) {
  return questions.filter(q => {
    if (!q.showIf) return true;
    const value = answers[q.showIf.id];
    if (q.showIf.equals !== undefined) return value === q.showIf.equals;
    if (q.showIf.includes !== undefined) return Array.isArray(value) && value.includes(q.showIf.includes);
    if (q.showIf.in !== undefined) return q.showIf.in.includes(value);
    return true;
  });
}
~~~

注意：隐藏题仍可留在 ⟦answers⟧ 里，但结果函数取值前要先按可见题过滤，或显式忽略。不要用隐藏题的旧答案计分。

## 3. 校验

~~~js
function validate(question, value) {
  if (question.required) {
    const empty = value === undefined || value === null || value === "" ||
      (Array.isArray(value) && value.length === 0);
    if (empty) return "先选一项再继续";
  }
  if (question.type === "multi" && question.max && value.length > question.max) {
    return "最多选 " + question.max + " 项";
  }
  if (question.type === "text" && question.maxlength && value.length > question.maxlength) {
    return "最多 " + question.maxlength + " 个字";
  }
  return "";
}
~~~

错误提示要出现在题目下方，并用 ⟦aria-live="polite"⟧ 播报。

## 4. 状态与存储

~~~js
const state = {
  view: "intro",      // intro | question | result
  step: 0,            // 当前可见题索引
  answers: {},
  startedAt: null,
  finishedAt: null,
  checks: {},         // 结果页的待办勾选
  version: 1
};
~~~

存储：

~~~js
function save() {
  try {
    localStorage.setItem(SURVEY.meta.storageKey, JSON.stringify(state));
  } catch (error) {
    // 隐私模式/空间不足：静默降级，页面仍可继续
  }
}
~~~

恢复：

- 解析失败 → 清空，回到 intro。
- 版本不匹配 → 丢弃旧数据，避免结构错误。
- 答案不是对象/数组 → 丢弃该字段。
- 恢复后如果 ⟦view === "question"⟧ 但索引越界 → 回到最后一题或 intro。
- 不要把「已提交」当成「已上传」；本机保存只是本机。

## 5. 结果对象

结果函数只接收答案，返回可渲染的数据：

~~~js
{
  eyebrow: "你的语文提分处方",
  title: "未来 4 周，先抓基础 + 现代文。",
  summary: "你不需要一次补所有模块。先把每天 30 分钟花在最容易丢分的地方。",
  metrics: [
    { label: "每日投入", value: "30 分钟" },
    { label: "主攻模块", value: "2 个" },
    { label: "复盘频率", value: "每周 1 次" }
  ],
  focus: [
    {
      name: "基础积累",
      tag: "优先",
      why: "你在字音字形和默写上都选了失分，而且目前没有稳定回看错题的习惯。",
      actions: ["每天 10 分钟：5 个错字 + 1 句默写", "周日把本周错字重听一遍"]
    }
  ],
  timeline: [
    { week: "第 1 周", title: "补漏", detail: "..." }
  ],
  actions: [
    { text: "今晚整理最近一次考试的 5 个错字", minutes: 10 }
  ],
  note: "这是学习建议，不是分数承诺。"
}
~~~

渲染时所有字段都要 ⟦esc()⟧；结果函数不要返回 HTML 字符串。

## 6. 导出

纯问卷导出 JSON：

~~~js
{
  "survey": "yuwen-diagnosis",
  "version": 1,
  "startedAt": "2026-12-05T10:00:00.000Z",
  "finishedAt": "2026-12-05T10:03:00.000Z",
  "answers": { "grade": "j3", "modules": ["basic", "reading"] }
}
~~~

如果需要 CSV：一行一条答卷，列是题目 id；多选用 ⟦|⟧ 连接。CSV 要处理逗号、引号、换行和 UTF-8 BOM（Excel 中文）。

## 7. 版本迁移

- storage key 带版本号；结构改动就升版本。
- 不要在没有迁移函数时复用旧 key。
- 迁移失败时保留旧数据到 ⟦...:backup⟧，再开新结构；不要静默覆盖。
