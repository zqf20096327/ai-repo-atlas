# huggingface/swift-jinja

⭐ 140 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/huggingface/swift-jinja) · 组织维护

**Swift 版 Jinja 模板引擎库：渲染 ML 聊天模板**

由 Hugging Face 维护的 Swift 实现的 Jinja2 模板引擎子集，重点覆盖生成 LLM 聊天模板所需的功能：变量、条件、循环、宏、过滤器（约 50 个）、测试（is 运算符）、Hugging Face 的 {% generation %} 扩展等；不支持模板继承/包含/导入与自定义扩展。通过 Swift Package Manager 以库形式分发，tojson 过滤器与 Python json.dumps 及 transformers 的渲染输出保持一致，默认策略为 .transformers 预设。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Jinja2 功能子集，聚焦 LLM 聊天模板生成
- tojson 输出与 Python json.dumps/transformers 一致，默认 .transformers 预设
- 支持 Hugging Face 的 {% generation %} 标记扩展
- 支持约 50 个内置过滤器与宏、循环、条件等语法

## 适用场景

- 在 Swift/iOS/macOS 应用中格式化 LLM 聊天消息
- 从模板生成 HTML 与配置文件
- 保持与 transformers 相同的聊天模板渲染输出

## 场景标签

 · 领域:LLM 基础设施/模板引擎

## 证据(README 行号)

> L6: Jinja templates are widely used for generating HTML, configuration files, code generation, and text processing.
> L7: This implementation is focused primarily on the features needed to generate LLM chat templates.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/swift-jinja 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-28"]
    y-axis "stars" 137 --> 142
    line [138, 139, 140, 141, 140, 140]
```

2026-11-29 138 → 2026-12-28 140（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `71e3e0f8a381` · [字段定义](../../DATASET.md)*
