# 📋Markdown Report Skill — 使用说明

> 专业、严谨、格式统一的 Markdown 报告生成技能。

---

## 🚀 快速上手

### 1. 安装

将 `skills/Markdown Report Skill/` 文件夹整体复制到 Claude 项目中即可使用。

### 2. 激活

当你的请求包含以下关键词时，这个技能适合被使用：

- 写个报告 / 出个分析 / 排查总结 / 技术方案
- 复盘 / 竞品分析 / 日报 / 周报
- 任何结构化 Markdown 报告输出

### 3. 示例对话

用户：帮我写一个 Redis 缓存穿透问题排查报告  
Claude：识别为 Type A，生成带流程图的完整排查报告。

用户：出一份微服务架构技术方案  
Claude：识别为 Type B，生成含架构图和甘特图的方案报告。

用户：写今天的工作日报  
Claude：识别为 Type D，生成日常汇报格式。

---

## 📦 目录结构

```text
skills/Markdown Report Skill/
├── SKILL.md
├── README.md
├── references/
│   ├── TEMPLATE.md
│   ├── ICON-CHEATSHEET.md
│   └── MERMAID-GUIDE.md
└── assets/
    └── example-report.md
```

---

## 📊 支持的报告类型

| 类型 | 代号 | 触发关键词 | 特色 |
|---|---|---|---|
| 问题排查报告 | Type A | 排查、故障、问题 | 排查流程图 + 根因分析 |
| 技术方案报告 | Type B | 方案、设计、架构 | 架构图 + 技术选型表 + 甘特图 |
| 数据分析报告 | Type C | 分析、数据、指标 | 饼图 + 趋势图 + 数据表 |
| 日常汇报 | Type D | 日报、周报、汇报 | 任务清单 + 状态标记 |
| 安全审计报告 | Type E | 审计、安全、漏洞 | 风险矩阵 + 优先级标记 |
| 项目复盘报告 | Type F | 复盘、回顾、总结 | 里程碑时间线 + 经验总结 |
| 竞品分析报告 | Type G | 竞品、对比、市场 | 功能矩阵 + SWOT 分析 |

---

## ⚙️ 自定义配置

### 修改默认作者

直接修改 `SKILL.md` 中报告头部模板里的作者字段。

### 添加新报告类型

在 `SKILL.md` 的报告类型章节中新增对应 Type 结构。

### 调整图标

参考 `references/ICON-CHEATSHEET.md` 调整或扩展图标体系。

---

## 📝 版本历史

| 版本 | 日期 | 更新内容 |
|---|---|---|
| v1.0 | 2026-04-11 | 初始版本：7 种报告类型、图标体系、Mermaid 规范 |

---

## 📄 许可证

MIT License — 自由使用、修改和分发。
