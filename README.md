# 项目管理论文控制能力包

这是一个用于中文项目管理论文写作的能力包。它帮助用户把项目背景整理成可写论文、可做论据卡、可沉淀案例库的结构化材料，适合用于项目管理论文、高项论文、十大知识领域、八大绩效域、过程题、图表题和案例素材整理。

## 能解决什么问题

- 把零散项目背景整理成稳定的项目事实表。
- 判断题目属于哪个知识领域或绩效域。
- 为主体段建立“项目矛盾 -> 管理动作 -> 结果”的因果链。
- 生成论据卡、案例卡和论文骨架。
- 检查跑题、串领域、空话、缺结果等常见问题。
- 帮助把项目管理理论落到具体项目场景中。

## 基本原则

1. 不内置固定项目。
2. 不编造客户、地点、预算、平台名、人员名。
3. 项目事实必须来自用户本轮输入或用户指定材料。
4. 理论只用于解释管理逻辑，不能替代项目事实。
5. 每个主体段都必须包含项目场景、管理动作和结果。
6. 对外输出应使用通用项目名称、角色名称和概括性规模表达。

## 目录结构

```text
project-management-essay-control/
├── SKILL.md
├── README.md
├── references/
│   ├── argument-topic-bank.md
│   ├── case-bank-rules.md
│   ├── causal-chain-engine.md
│   ├── chart-document-map.md
│   ├── essay-topic-library.md
│   ├── process-topic-map.md
│   ├── project-input-schema.md
│   ├── section-structure-rules.md
│   ├── theory-index-routing.md
│   ├── topic-causal-chains.md
│   └── writing-rules.md
└── templates/
    ├── argument-card.md
    ├── case-card.md
    └── essay-skeleton.md
```

## 文件说明

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 能力包入口，规定工作流程和不可违反的规则 |
| `references/project-input-schema.md` | 把用户项目背景整理成项目事实表 |
| `references/essay-topic-library.md` | 判断十大知识领域、八大绩效域和跨领域题型 |
| `references/argument-topic-bank.md` | 提供高频论点和落项目方向 |
| `references/process-topic-map.md` | 处理具体过程、文件、图表、矩阵类题目 |
| `references/chart-document-map.md` | 提供常用图表、登记册、报告、计划类文件写法 |
| `references/causal-chain-engine.md` | 建立通用因果链 |
| `references/topic-causal-chains.md` | 提供范围、沟通、干系人、整合、质量、团队等专题链 |
| `references/section-structure-rules.md` | 控制背景、过渡、主体、结尾的结构比例 |
| `references/writing-rules.md` | 检查空话、串领域、缺结果等写作问题 |
| `references/case-bank-rules.md` | 生成案例库和可复用案例素材 |
| `references/theory-index-routing.md` | 说明理论资料如何进入论文 |
| `templates/argument-card.md` | 论据卡模板 |
| `templates/case-card.md` | 案例卡模板 |
| `templates/essay-skeleton.md` | 论文骨架模板 |

## 推荐使用方式

先给出项目背景，再给出题目或写作目标。例如：

```text
请使用 project-management-essay-control，根据下面项目背景，写一篇范围管理论文。

项目背景：
……

题目要求：
……
```

如果项目背景不完整，能力包会优先补问关键事实；如果用户要求先写草稿，则会使用明确标注的占位表达。

## 典型工作流

1. 读取项目背景。
2. 生成项目事实表。
3. 判断题型。
4. 选择知识领域、绩效域或过程。
5. 建立因果链。
6. 生成论据卡。
7. 生成论文骨架或正文。
8. 按写作规则检查并修改。

## 写作输出要求

主体段建议遵循：

```text
题目关键词 -> 概念说明 -> 项目场景 -> 管理动作 -> 结果闭环
```

不要只写“加强管理”“高度重视”“组织会议”。每个动作最好能落到文件、基准、职责、阈值、流程、记录、验收或反馈。

## 隐私与安全边界

本能力包只包含通用项目管理写作方法。用户在使用时应避免输入不适合公开的客户、地点、人员、平台、预算、合同、联系方式等可识别内容。需要对外发布时，建议统一使用通用项目名称和角色名称。
