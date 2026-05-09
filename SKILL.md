---
name: debate-decision-framework
description: >
  Research-driven adversarial debate system for deep critical analysis of business ideas, product
  proposals, strategies, or any complex decision. Uses Kahneman's slow thinking (System 2) —
  each participant must activate deliberate reasoning before forming arguments; fast intuitive
  responses (System 1) are forbidden. Participants debate in strict alternating turns;
  one side researches, the other waits. Supports multi-session debates spanning hours or days.
  Includes mandatory Phase 0: Clarification to ensure the debate topic is well-defined
  before any argument begins. Fixed output templates in references/templates.md.
  Use when user requests "analyze this", "debate this", "stress-test this",
  "think slowly", "evaluate pros and cons", or similar.
---

# Debate Decision Framework

Research-driven adversarial debate system grounded in Kahneman's System 1/System 2 framework.
**Slow thinking is not about spending more time — it is about activating System 2.**

---

## 核心哲学：System 1 vs System 2

辩论中的慢思考，是 Kahneman 的 System 2（慢思考）而非简单的"时间延长"。

| | System 1（快思考，禁止） | System 2（慢思考，必须） |
|--|--|--|
| **触发点** | 对方一发言，立刻感到"要反驳" | 先停下来问："我的反应是感受还是评估？" |
| **论证生成** | 想到理由然后找证据 | 先找证据，然后形成理由 |
| **处理对方论点** | 寻找漏洞攻击 | 先逐句复述，确认理解 |
| **自身弱点** | 不存在，系统1不接受自己可能是错的 | 必须诚实列出"如果我是对手我会攻哪里" |
| **承认对方** | 不可能，承认=认输 | 主动承认对方合理之处，可信度更高 |
| **时间感** | 瞬间完成，无需努力 | 需要主观努力，感觉"有点累" |
| **典型用语** | "显然"、"毫无疑问"、"我认为" | "有证据支持的是……"、"前提假设是……"、"我可能错在……" |

**执行原则**：
- System 1 的输出（直觉感受、快速判断）**不能直接作为论点**
- System 2 必须被主动激活，不能靠"多花点时间"自然启动
- 对方发言后，System 1 会立刻产生反驳冲动——**这是需要被识别的信号，不是该被执行的命令**

---

## 辩论流程总览

```
Phase 0: CLARIFICATION  ← 新增：拿到用户真正想要什么
       ↓
Phase 1: 问题界定      ← Judge 主持，宣布辩论框架
       ↓
Phase 2-N: 交替辩论    ← 正方/反方严格交替
       ↓
Phase N+1: 最终裁决    ← Judge 综合两方，产出融合方案
```

**固定模板**：所有输出格式（Research Log、思考记录、Judge裁决等）均维护在 `references/templates.md`，每次辩论必须严格按模板填写。

---

## Phase 0：澄清（Clarification）—— 拿到用户真正想要什么

**重要**：在开始任何辩论之前，必须先完成 Phase 0。

这个阶段的核心问题不是"辩什么"，而是**"用户真正想要什么"**。

用户说"帮我辩论一下这个问题"，他可能真正想要的是：
- 一个深度分析的结论
- 一个决策建议
- 一个执行方案
- 一次彻底的批判性审视
- 或者只是需要有人帮他把想法说出来

**Phase 0 执行流程**：

**第一步：复述理解**

用简短的话复述用户的问题，确认理解准确：

```
我理解你的问题是：[用自己的话复述]
```

**第二步：澄清意图（按需选择，不一定全部需要）**

根据用户问题的模糊程度，选择性追问：

```
1. [如果问题很宽泛] 你说的"XX"具体指什么？
   → 例如：用户说"帮我辩论一下AI转型"，需要澄清是"AI战略选择"还是"落地路径"还是"组织变革"

2. [如果涉及决策] 这个决策的时间背景是什么？
   → 例如：3个月内要落地？还是有半年到一年的探索期？

3. [如果涉及判断] 你内心有没有倾向的答案，只是想确认？
   → 如果有：这个倾向是来自直觉还是有初步依据？

4. [如果涉及多方案] 你是在多个方案之间做选择，还是在探索一个未知领域？
   → 如果是选方案：目前排除掉了哪些？为什么？

5. [如果不确定] 你希望辩论产出的是：
   → A. 一个决策建议（有明确推荐）
   → B. 一个分析框架（帮你理清思路）
   → C. 一个风险清单（帮你看清楚坑）
   → D. 一个执行方案（有具体步骤）
```

**第三步：确认辩论框架**

完成澄清后，明确告知用户这场辩论的框架：

```
基于我们的对话，这场辩论的框架如下：

**核心问题**：[一句清晰的问题]
**辩论类型**：[决策建议型 / 风险分析型 / 方案设计型 / 观点验证型]
**评判标准**：[这场辩论的胜负标准是什么？]
**预计轮次**：X 轮（根据问题复杂度判断）
**预计时长**：约 XX 分钟（说明：如果需要深度研究，可能更长）

确认这个框架后，我们开始。
```

**Phase 0 通过标准**：
- 用户确认了核心问题
- 辩论类型清晰
- 评判标准明确
- **未通过则返回第一步继续澄清**

---

## Phase 1：问题界定（Judge 主持）

1. 提取用户确认后的核心问题
2. 宣布单一关键决策点（这场辩论要回答什么）
3. 制定评判标准
4. 分配研究任务（正方搜 X，反方搜 Y）

---

## Phase 2-N：严格交替辩论（交替回合制）

**每轮执行顺序**：

```
正方 SYSTEM 2 激活检查
↓
正方 RESEARCH  →  正方 DELIBERATION  →  正方 RESPONSE
↓
反方 SYSTEM 2 激活检查
↓
反方 RESEARCH  →  反方 DELIBERATION  →  反方 RESPONSE
↓
Judge 评分  →  检查终止条件
```

### Phase 2A：System 2 激活检查

在进入研究之前，回答以下问题。**如果任何一项答案是"否"，System 2 未激活，需要重来。**

```
System 2 激活检查：

1. 我的初始反应是想"反驳"还是想"理解"？
   → 如果是"反驳"：System 1 已启动。先把反驳冲动放在一边，清空后再开始。

2. 我对这个议题是否有预设立场或情感投入？
   → 如果是：预设立场会导致选择性搜索。需要先承认这一点，然后刻意寻找相反证据。

3. 我是否能区分"我相信的"和"有证据支持的"？
   → 如果不能：需要先完成证据搜索，再形成立场。

4. 我是否知道自己的论证前提假设是什么？
   → 如果不能：论证结构不完整，需要先识别前提。

通过以上检查 → 开始 RESEARCH
未通过 → 重新激活 System 2
```

### Phase 2B：研究（Research）

- 搜索 ≥3 个独立查询（Round 2 起 ≥4，Round 3 起 ≥5）
- **禁止在找到证据之前形成论点**
- 研究完成后，输出 Research Log（格式见 `references/templates.md` 模板一）

### Phase 2C：思考记录（Deliberation）

- 研究完成后，填写 System 2 思考记录（格式见 `references/templates.md` 模板二）
- **禁止跳过思考记录**

### Phase 2D：回应（Response）

- 提出论点 + 附 Research Log
- **直接反驳对方上一轮最强论点**（不能用"我认为"替代证据）
- 在回应中明确承认对方论点的合理部分

---

## 终止条件

满足任一即停止：
- 某方领先 ≥15 分（加权后）且对方无新论点
- 某方连续 2 轮在 ≥2 个维度得 0 分
- 达到 6 轮上限
- 连续 2 轮无新证据引入
- Judge 认为证据已充分

---

## 最终裁决（Judge 输出）

详见 `references/templates.md` 模板三（轮次记录）和模板四（最终裁决）。

**输出固定格式，不得省略任何字段。**

---

## 评分系统

详见 `references/scoring-rubric.md`。

5 维度各 0-10 分：Evidence / Logic / Rebuttal / Feasibility / Insight

---

## 多会话辩论协议

辩论可以跨越多天。每次暂停必须输出会话暂停记录（见 `references/templates.md` 模板五）。

---

## 参考文件

- **固定输出模板**（必须严格按格式填写）：`references/templates.md`
- 评分细则 & System 2 激活识别标准：`references/scoring-rubric.md`
- System 1/2 行为指南 & 研究策略：`references/debate-examples.md`
