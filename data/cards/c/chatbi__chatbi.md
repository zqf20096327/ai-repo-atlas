# chatbi/chatbi

⭐ 357 · Python · GPL-3.0 · 推送 2026-01-10 · [GitHub](https://github.com/chatbi/chatbi) · 组织维护 · 中文 README

**通过对话让 LLM 做数据分析与可视化的 BI 系统**

ChatBI 是一个以聊天交互方式执行 BI 分析的系统：用户通过对话界面发起数据分析请求，由接入的 LLM 生成分析结果，并借助 AVA 进行数据可视化呈现。服务端为 Python（要求 3.10+，使用 uv 管理依赖），前端聊天界面基于 Ant Design X 构建（要求 Node.js ≥18 与 pnpm），通过环境变量配置 LLM API 的 base URL 与 key，支持 OpenAI、通义、DeepSeek 等。提供 make 命令启动服务端与客户端，本地演示可用 docker 启动 MySQL。采用 GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式数据分析，配合 AVA 生成数据可视化
- 支持配置 OpenAI、通义（千问）、DeepSeek 等 LLM API
- 基于 Ant Design X 构建聊天界面
- 后端暴露 OpenAPI 规范，客户端接口由 openapi-typescript 自动生成

## 适用场景

- 通过自然语言对话分析业务数据
- 让 LLM 直接产出数据可视化图表
- 自托管一套基于 LLM 的 BI 分析环境

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: ChatBI 是一个通过跟 AI 聊天来进行 BI 分析的系统。
> L11: - 通过 AI 聊天分析数据：支持 OpenAI、通义（千问）、DeepSeek 等

## 星数曲线

```mermaid
xychart-beta
    title "chatbi/chatbi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 356 --> 358
    line [357, 357]
```

2027-01-01 357 → 2027-01-02 357（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `923f7dd6259c` · [字段定义](../../DATASET.md)*
