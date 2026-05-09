# Debate Decision Framework

> 基于 Kahneman 慢思考（System 2）的三角色辩论框架，用于深度分析商业想法、产品方案、战略决策等复杂问题。

[English](#english) | 中文

---

## 一句话说明

这个框架解决一个常见问题：**当你想深度分析一个商业决策时，AI 总是太快给答案，而且总是顺着你的意思说**。

它通过强制交替辩论 + 证据先于论点 + 固定输出格式，逼出真正经过检验的结论。

---

## 核心设计理念

### 为什么要辩论？

因为 AI 和人一样，在面对复杂问题时会产生**确认偏误**——找到支持自己已有观点的证据，自动忽略反对证据。辩论是对抗确认偏误最有效的方式之一。

### 为什么要慢思考？

Kahneman 在《思考，快与慢》中区分了两种思维系统：

| | System 1（快思考，禁止） | System 2（慢思考，必须） |
|--|--|--|
| 触发 | 对方一发言，立刻感到"要反驳" | 先停下来问："我的反应是感受还是评估？" |
| 论证生成 | 想到理由然后找证据 | 先找证据，然后形成理由 |
| 典型用语 | "显然"、"毫无疑问" | "有证据支持的是……"、"前提假设是……" |
| 时间感 | 瞬间完成，无需努力 | 需要主观努力，感觉"有点累" |

**慢思考不是花更多时间，是强制激活 System 2。**

### 三角色各司其职

```
正方 (Affirmative)    → 撑住初始立场，搜证据、建论证
反方 (Negative)       → 攻对方最强论点，逼出真实弱点
裁判 (Judge)          → 主持流程、评分、最终裁决
```

---

## 辩论流程

```
Phase 0: 澄清          → 拿到用户真正想要什么
       ↓
Phase 1: 问题界定      → 裁判宣布辩论框架
       ↓
Phase 2-N: 交替辩论    → 正方/反方严格交替，共3-6轮
       ↓
Phase N+1: 最终裁决    → 裁判产出融合方案
```

### Phase 0：澄清（必须先做）

在开始辩论前，先澄清用户的真实意图。用户说"帮我辩论这个问题"，实际想要的可能是：

- 一个深度分析的结论
- 一个决策建议
- 一个执行方案
- 一次彻底的批判性审视
- 或者只是需要有人帮他把想法说出来

澄清阶段的输出模板：

```
基于我们的对话，这场辩论的框架如下：

**核心问题**：[一句清晰的问题]
**辩论类型**：[决策建议型 / 风险分析型 / 方案设计型]
**评判标准**：[这场辩论的胜负标准是什么？]
**预计轮次**：X 轮
```

Phase 0 通过标准：用户确认了核心问题 + 辩论类型清晰 + 评判标准明确。未通过则继续澄清。

### Phase 2-N：交替辩论（核心）

每轮执行顺序固定：

```
正方 SYSTEM 2 激活检查
↓
正方 RESEARCH  →  正方 DELIBERATION  →  正方 RESPONSE
↓
反方 SYSTEM 2 激活检查
↓
反方 RESEARCH  →  反方 DELIBERATION  →  反方 RESPONSE
↓
裁判评分  →  检查终止条件
```

**System 2 激活检查**（每轮必做）：如果任何一项答案是"否"，System 2 未激活，需要重来。

```
1. 我的初始反应是想"反驳"还是想"理解"？
   → 如果是"反驳"：System 1 已启动。先把反驳冲动放在一边。
2. 我对这个议题是否有预设立场或情感投入？
   → 如果是：需要刻意寻找相反证据。
3. 我是否能区分"我相信的"和"有证据支持的"？
4. 我是否知道自己的论证前提假设是什么？
```

**研究规则**：
- 禁止在找到证据之前形成论点
- 搜索 ≥3 个独立查询（Round 2 起 ≥4，Round 3 起 ≥5）
- 必须输出 Research Log（模板见 `references/templates.md`）

**思考记录规则**：
- 禁止跳过
- 必须逐条列出对方最强论点
- 必须诚实回答"如果我是对手我会攻哪里"

### 终止条件

满足任一即停止：

- 某方领先 ≥15 分（加权后）且对方无新论点
- 某方连续 2 轮在 ≥2 个维度得 0 分
- 达到 6 轮上限
- 连续 2 轮无新证据引入
- 裁判认为证据已充分

### 最终裁决（Judge 输出）

不是"正方赢"或"反方赢"，而是**融合方案**：

- 保留清单：正方哪些论点经得起反驳，被采纳
- 硬约束清单：反方哪些批评改变了方案设计
- 融合设计：具体方案 + 分阶段执行路径 + Gate 门控
- 风险缓释：每个风险 + 措施 + 触发条件
- Go/No-Go 决策门：量化标准

---

## 评分系统

5 维度各 0-10 分：

| 维度 | 说明 |
|------|------|
| **Evidence** | 研究深度、来源质量、Research Log 完整性 |
| **Logic** | 因果链是否完整、是否有未说明的假设 |
| **Rebuttal** | 是否直接针对对方最强论点（不是容易攻击的版本） |
| **Feasibility** | 执行路径是否现实、是否有成本数据 |
| **Insight** | 有无非显而易见洞察 |

加权计算：后几轮权重更高，最终轮 ×2。

---

## 文件结构

```
debate-decision-framework/
├── SKILL.md                   ← 框架主文件（AI 使用）
├── README.md                  ← 你正在看的这个
└── references/
    ├── templates.md           ← 所有输出模板（必须严格按格式填写）
    ├── debate-examples.md     ← Phase 0 示例 + System 1/2 行为指南
    └── scoring-rubric.md      ← 评分细则 & 识别 System 1 伪装
```

---

## 使用方式

### 安装

将整个 `debate-decision-framework` 文件夹放入 AI 的 skill 目录：

```bash
# Cursor
cp -r debate-decision-framework ~/.cursor/skills/

# Claude Code
cp -r debate-decision-framework ~/.claude/skills/
```

### 触发

当用户提供需要深度分析的问题时自动触发。触发词包括：

- "分析这个"
- "辩论一下"
- "压力测试"
- "深度思考"
- "评估利弊"
- "帮我审一下这个方案"

### 示例对话

```
用户：帮我辩论一下AI转型应该自建还是买SaaS

AI（Phase 0 澄清）：
> 我理解你的问题是：企业AI转型，自建团队/平台 vs 采购SaaS方案，哪个更优？
> 
> 在开始辩论前，我需要澄清几个问题：
> 1. 你说的"自建"具体指什么？是指建立AI团队，还是建立AI平台？
> 2. 你们公司目前是在什么阶段？刚开始探索，还是已经有试点在跑了？
> 3. 你内心有没有倾向的答案？...
```

---

## 来源与致谢

本框架基于以下理论构建：

- **Kahneman, D.** (2011). *Thinking, Fast and Slow*. 慢思考/快思考二元系统
- **Toulmin, S.** (1958). *The Uses of Argument*. 论证结构分析
- **Münchhausen Trilemma** (哲学基础). 无限回归问题的解决方法
- **Elon Musk** 决策框架. 五步算法、第一性原理思维

---

## License

MIT License — 随意使用、修改、分发。

---

<a name="english"></a>

# Debate Decision Framework (English)

> A research-driven adversarial debate system for deep critical analysis of business ideas, product proposals, and strategic decisions.

## What This Is

A structured 3-role debate framework that forces genuine critical thinking through:

- **Phase 0 Clarification** before any argument begins
- **Strict alternating turns** between Affirmative and Negative
- **Kahneman System 2 activation** — no arguments before evidence
- **Fixed output templates** for accountability
- **Judge synthesis** that goes beyond "winner/loser"

## Quick Install

```bash
# Cursor
cp -r debate-decision-framework ~/.cursor/skills/

# Claude Code  
cp -r debate-decision-framework ~/.claude/skills/
```

## Key Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main framework file for AI agents |
| `references/templates.md` | All mandatory output templates |
| `references/scoring-rubric.md` | Scoring rules & System 1 detection |
| `references/debate-examples.md` | Phase 0 examples & System 1/2 guide |

## Credits

Built on Kahneman's System 1/System 2 theory, Toulmin argumentation, and adversarial critical thinking principles.
