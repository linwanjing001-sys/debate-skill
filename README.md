# Debate Decision Framework

基于 Kahneman 快思考/慢思考理论的三角色辩论框架。用于深度分析商业想法、产品方案、战略决策等复杂问题。

## 核心功能

- **Phase 0 澄清阶段**：确保拿到用户真正想要什么，而非直接开辩
- **三角色辩论**：正方（撑立场）+ 反方（挖墙脚）+ 裁判（综合裁决）
- **Kahneman System 2 激活**：强制研究 → 思考 → 回应，禁止快思考直接输出论点
- **固定模板输出**：Research Log、思考记录、最终裁决全部格式固化
- **多会话支持**：辩论可跨越数天，未完成时保存状态

## 辩论流程

```
Phase 0: 澄清       → 拿到用户真正想要什么
Phase 1: 问题界定   → Judge 宣布框架
Phase 2-N: 交替辩论 → 正方/反方严格交替
Phase N+1: 最终裁决 → Judge 按模板输出融合方案
```

## 文件结构

```
debate-decision-framework/
├── SKILL.md               ← Skill 主文件
└── references/
    ├── templates.md        ← 所有输出模板（固化格式）
    ├── debate-examples.md ← Phase 0 示例 + System 1/2 行为指南
    └── scoring-rubric.md ← 评分细则
```

## 使用方式

在 Cursor 中加载此 skill，当用户提出需要深度分析的问题时触发。

触发词："分析这个"、"辩论一下"、"压力测试"、"深度思考"、"评估利弊"等。

## 来源

林万劲 @林万劲的AI思考
