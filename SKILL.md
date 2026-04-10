---
name: Markdown Report Skill
description: Use when the user asks for a Markdown report, analysis, summary, troubleshooting writeup, review, or any structured Markdown document that should follow a polished, professional reporting format.
version: 1.0.0
author: YongJie
license: MIT
tags:
  - report
  - markdown
  - flowchart
  - documentation
  - professional
---

# Markdown Report Skill

Generate professional, structured Markdown reports with consistent metadata, numbering, icons, tables, and Mermaid diagrams.

## When to Use

Use this skill when the user asks for:
- 报告、分析、总结、排查记录、复盘
- 技术方案评审、问题排查、项目汇报、调研输出
- 结构化 Markdown 文档

Do not use it for casual answers, short notes, or plain text that is not intended to be a report.

## Core Requirements

Every report must include:
1. Report header metadata
2. Executive summary
3. At least one Mermaid diagram
4. Classified body sections
5. Risks and suggestions when relevant
6. Clear conclusion
7. Appendix or references when relevant

Recommended order:
- Header
- Summary
- Mermaid diagram
- Main sections
- Tables if needed
- Risks and suggestions
- Conclusion
- Appendix

---

## Numbering Rules

Use strict hierarchical numbering:

| Level | Format | Example | Use |
|---|---|---|---|
| L1 | `1.` | `1. 环境检查` | Main section |
| L2 | `1.1` | `1.1 系统版本` | Subsection |
| L3 | `1.1.1` | `1.1.1 内核版本` | Detailed item |
| L4 | `a)` | `a) 检查端口` | Steps or enumerations |
| Unordered | `-` | `- 备注说明` | Notes |

Never:
- skip numbers
- duplicate numbers
- mix numbering styles at the same level
- use child numbers that do not match the parent prefix

Always:
- start from 1
- increment strictly
- keep child numbering attached to the parent
- self-check numbering before output

---

## Icon System

Use icons consistently in section headers.

| Icon | Meaning | Typical usage |
|---|---|---|
| 📋 | Report / overview | title, overview |
| 📊 | Data / summary | executive summary, stats |
| 🔄 | Process / flow | workflow section |
| 📂 | Classification | categorized sections |
| 🔍 | Analysis | troubleshooting, root cause |
| 🛠️ | Action / tooling | operations, tooling |
| ⚙️ | Configuration | settings |
| 🧪 | Testing / verification | tests, validation |
| ⚠️ | Risk / warning | risk section |
| ✅ | Conclusion / complete | conclusion |
| ❌ | Failure / exception | failures |
| 💡 | Suggestion | tips, improvements |
| 📎 | Appendix / references | appendix |
| 🔐 | Security | audits, permissions |
| 📈 | Trend / growth | trends |
| 📉 | Decline / alert | regressions |
| 🗂️ | Index / directory | index, structure |
| 🕐 | Time / timeline | time points |
| 👤 | Owner / contact | author, owner |
| 🏷️ | Tag / classification | labels |

Status markers:
- ✅ 已完成
- 🔄 进行中
- ⏳ 待处理
- ❌ 失败/阻塞
- 🟢 正常
- 🟡 警告
- 🔴 严重
- ⚪ 未检测

Priority markers:
- 🔴 P0 - 紧急
- 🟠 P1 - 高
- 🟡 P2 - 中
- 🟢 P3 - 低
- ⚪ P4 - 建议

---

## Mermaid Rules

Every report must contain at least one Mermaid diagram.

Pick diagram types by scenario:
- `flowchart TD` / `flowchart LR` for troubleshooting, decision paths, process flow
- `sequenceDiagram` for API or interaction flow
- `gantt` for schedules and timelines
- `stateDiagram-v2` for states and lifecycle
- `classDiagram` for architecture and models
- `pie` for proportion and distribution
- `mindmap` for decomposition and knowledge organization

Example flowchart:

```mermaid
flowchart TD
    A([🚀 开始]) --> B{🔍 条件判断}
    B -->|✅ 是| C[🛠️ 执行操作]
    B -->|❌ 否| D[⚠️ 异常处理]
    C --> E[🧪 验证结果]
    D --> E
    E --> F{📊 是否通过?}
    F -->|✅ 通过| G([✅ 完成])
    F -->|❌ 未通过| B
```

Node conventions:
- `([ ... ])` start/end
- `[ ... ]` action step
- `{ ... }` decision
- `[/ ... /]` input
- `[( ... )]` database
- `(( ... ))` connector

Optional styling example:

```mermaid
flowchart TD
    A([开始]) --> B[操作步骤]
    B --> C{判断}
    C -->|成功| D[✅ 完成]
    C -->|失败| E[❌ 错误处理]

    style A fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style E fill:#ffebee,stroke:#c62828,stroke-width:2px
    style C fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

Selection guide:
- 问题排查报告 → flowchart TD
- API/接口类报告 → sequenceDiagram
- 项目进度报告 → gantt
- 架构设计报告 → classDiagram or flowchart LR
- 数据分析报告 → pie + tables
- 知识总结报告 → mindmap
- 状态管理报告 → stateDiagram-v2

---

## Report Types

Identify the report type and apply the matching structure.

### Type A — 问题排查报告
1. 🔍 问题描述
2. 🔄 排查流程（含流程图）
3. 🛠️ 根因分析
4. ✅ 解决方案
5. 🧪 验证结果
6. ⚠️ 后续风险与预防
7. 📎 附录

### Type B — 技术方案报告
1. 📊 方案摘要
2. 🔍 需求分析
3. 🏗️ 方案设计
4. ⚙️ 技术选型对比
5. 🧪 测试与验证策略
6. ⚠️ 风险评估
7. 📈 实施计划
8. ✅ 结论与建议

### Type C — 数据分析报告
1. 📊 分析摘要
2. 📂 数据源说明
3. 📈 核心指标分析
4. 🔍 深度分析
5. 💡 洞察与建议
6. ✅ 结论
7. 📎 数据附录

### Type D — 日常/周期汇报
1. 📊 汇报摘要
2. ✅ 已完成事项
3. 🔄 进行中事项
4. ⏳ 待办事项
5. ⚠️ 风险与阻塞
6. 💡 下阶段计划

### Type E — 安全审计报告
1. 📊 审计概览
2. 🔐 审计范围与方法
3. 🔍 发现问题清单
4. ⚠️ 风险矩阵
5. 🛠️ 修复建议
6. 🧪 验证与复测
7. ✅ 审计结论

### Type F — 项目复盘报告
1. 📊 复盘概览
2. ✅ 目标达成分析
3. 🔍 过程回顾
4. 💡 经验总结
5. ⚠️ 风险与教训
6. 📈 改进行动计划
7. ✅ 结论

### Type G — 竞品分析报告
1. 📊 分析摘要
2. 🔍 竞品概览
3. ⚙️ 功能对比
4. 📈 数据指标对比
5. 💡 SWOT 分析
6. 🛠️ 策略建议
7. ✅ 结论

---

## Header Template

Every report should start with:

```markdown
# 📋 [报告标题]

- 📊 报告类型：[问题排查 / 技术方案 / 数据分析 / 日常汇报 / 安全审计 / 项目复盘 / 竞品分析 / 自定义]
- 🏷️ 分类标签：标签1 标签2 标签3
- 🔴 优先级：[P0-P4]
- 👤 作者：[姓名]
- 🕐 日期：[YYYY-MM-DD]
- 📌 状态：[✅ 已完成 / 🔄 进行中 / ⏳ 待审阅]
- 📝 版本：v1.0

## 📊 摘要

[用 2-4 句话概括报告核心内容、关键发现和主要结论]
```

---

## Formatting Rules

Always:
- keep heading levels strict: `#` → `##` → `###` → `####`
- separate major sections with `---`
- annotate code blocks with language
- use proper table headers
- keep paragraphs short
- bold key terms on first mention
- keep spaces between Chinese and English
- avoid bare URLs

Never:
- use more than 2 consecutive blank lines
- use untyped code blocks
- overload one line with too many icons

### Quote prefixes
- `> 💡 提示：`
- `> ⚠️ 注意：`
- `> ❌ 警告：`
- `> 📌 重要：`

### Useful extras

Fold long sections:

```markdown
<details>
<summary>📂 点击展开详细日志</summary>
[长内容区域]
</details>
```

Footnotes:

```markdown
这是一个关键概念[^1]。
[^1]: 脚注说明文字
```

Task list:

```markdown
- [x] ✅ 已完成任务
- [ ] ⏳ 待完成任务
- [ ] 🔄 进行中任务
```

---

## Output Checklist

Before outputting a report, verify:
- header metadata is complete
- summary is 2-4 sentences
- at least 1 Mermaid chart exists
- numbering is strict and consistent
- each main section has an icon
- code fences have languages
- tables have headers
- Chinese and English spacing is correct
- conclusion is explicit and actionable
- no bare URLs exist
- icon usage is consistent
- major sections are separated cleanly

If any of these fail, fix the report before returning it.

---

## Example Trigger Mapping

If the user says:
- “帮我写一个 Nginx 502 问题排查报告” → Type A
- “出一份微服务架构技术方案” → Type B
- “写今天的工作日报” → Type D

---

## Failure Conditions

A report is not acceptable if it is missing any of:
- Mermaid diagram
- consistent numbering
- header metadata
- summary
- consistent icon usage
- conclusion
- language-tagged code blocks
- proper table headers

Fix automatically before returning the report.
