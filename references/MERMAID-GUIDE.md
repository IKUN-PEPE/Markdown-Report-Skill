# 🔄 Mermaid 图表完整指南

> 本文档覆盖常用 Mermaid 图表类型，含语法、样式和最佳实践。

---

## 📌 1. 流程图 (Flowchart)

### 1.1 基础语法

```mermaid
flowchart TD
    A([🚀 开始]) --> B[步骤 1]
    B --> C{条件判断}
    C -->|是| D[步骤 2]
    C -->|否| E[步骤 3]
    D --> F([✅ 结束])
    E --> F
```

### 1.2 方向选项

| 声明 | 方向 | 适用场景 |
|---|---|---|
| `flowchart TD` | 从上到下 | 排查流程、操作步骤 |
| `flowchart LR` | 从左到右 | 架构图、数据流 |
| `flowchart BT` | 从下到上 | 层级展示 |
| `flowchart RL` | 从右到左 | 反向流程 |

### 1.3 节点形状

```text
A[矩形]           — 操作步骤
B(圆角矩形)       — 普通节点
C([胶囊形])       — 开始/结束
D{菱形}           — 条件判断
E{{六边形}}       — 准备/预处理
F[/平行四边形/]   — 输入
G[\平行四边形\]  — 输出
H[(圆柱形)]       — 数据库
I((圆形))         — 连接点
J>旗帜形]         — 事件/信号
```

### 1.4 连线样式

```text
A --> B        实线箭头
A --- B        实线无箭头
A -.-> B       虚线箭头
A -.- B        虚线无箭头
A ==> B        粗线箭头
A === B        粗线无箭头
A -->|文字| B  带文字连线
```

### 1.5 带颜色样式

```mermaid
flowchart TD
    A([开始]) --> B[正常步骤]
    B --> C{判断}
    C -->|成功| D[✅ 成功]
    C -->|失败| E[❌ 失败]

    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#1565c0
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#2e7d32
    style E fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#c62828
    style C fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#ef6c00
```

---

## 📌 2. 时序图 (Sequence Diagram)

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    participant D as 数据库

    C->>S: 发送请求
    S->>D: 查询数据
    D-->>S: 返回结果
    S-->>C: 响应结果
```

适用场景：API 调用、服务交互、认证流程、消息通信。

---

## 📌 3. 甘特图 (Gantt)

```mermaid
gantt
    title 项目计划
    dateFormat YYYY-MM-DD
    section 设计
    需求确认 :a1, 2026-04-15, 3d
    设计评审 :a2, after a1, 2d
    section 开发
    开发实现 :b1, after a2, 7d
    测试验证 :b2, after b1, 3d
```

适用场景：实施计划、里程碑、项目排期。

---

## 📌 4. 状态图 (State Diagram)

```mermaid
stateDiagram-v2
    [*] --> 待处理
    待处理 --> 进行中
    进行中 --> 已完成
    进行中 --> 失败
    失败 --> 待处理
    已完成 --> [*]
```

适用场景：任务状态、工单流转、生命周期。

---

## 📌 5. 类图 (Class Diagram)

```mermaid
classDiagram
    class Report {
        +String title
        +String type
        +render()
    }

    class Section {
        +String name
        +String content
    }

    Report --> Section
```

适用场景：架构设计、数据模型、对象关系。

---

## 📌 6. 饼图 (Pie)

```mermaid
pie title 流量来源分布
    "直接访问" : 35
    "搜索引擎" : 30
    "社交媒体" : 20
    "外部链接" : 15
```

适用场景：占比分析、结构分布、分类统计。

---

## 📌 7. 思维导图 (Mindmap)

```mermaid
mindmap
  root((问题拆解))
    现象
      报错信息
      触发条件
    原因
      配置
      网络
      权限
    处理
      临时修复
      长期优化
```

适用场景：知识梳理、问题分解、报告总览。

---

## 🎯 8. 图表选择建议

| 场景 | 推荐图表 |
|---|---|
| 问题排查 | `flowchart TD` |
| API / 接口交互 | `sequenceDiagram` |
| 项目计划 | `gantt` |
| 架构设计 | `classDiagram` / `flowchart LR` |
| 数据分布 | `pie` |
| 知识梳理 | `mindmap` |
| 生命周期 | `stateDiagram-v2` |

---

## ⚠️ 9. 最佳实践

1. 每份正式报告至少包含 1 个 Mermaid 图。
2. 图名和节点文案尽量简洁，避免大段文字塞进节点。
3. 决策流程优先使用 `flowchart TD`，阅读最稳定。
4. 图表只是辅助表达，正文仍要给出清晰结论。
5. 如果内容太复杂，拆成 2 张图，不要强行塞进 1 张。
