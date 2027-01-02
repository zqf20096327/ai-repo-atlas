# hunmeng2012/Pojia-Ultimate

⭐ 18 · PowerShell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hunmeng2012/Pojia-Ultimate) · [官网](https://www.hunmeng.icu/) · 个人维护 · 中文 README

**面向需要无审查中文模型的用户的 OpenAI 兼容 API 中转站**

提供多款自称无内容审查层的中文大模型的 API 中转服务：统一走 OpenAI Chat Completions 协议，提供 pojia-pro/fast/coder/writer/re/vision 六个模型 ID，最高 256K 上下文，支持 SSE 流式、Function Calling、JSON Mode 与 embeddings 接口。用户注册后获取 API Key，将 OpenAI SDK 的 base_url 指向中转站即可使用；另提供常见图形客户端的接入配置说明。自部署需在群内获取权重与部署脚本指引。README 声明接口无使用场景限制，使用者需自行遵守法律法规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容协议，SDK 只改 base_url 即可接入
- 六个模型 ID 覆盖通用、代码、创作、逆向、多模态场景
- 支持 SSE 流式、Function Calling、JSON Mode、embeddings
- 兼容 Cherry Studio、Chatbox、SillyTavern 等图形客户端

## 适用场景

- 为现有 OpenAI SDK 应用更换模型后端
- 在图形客户端中配置自定义模型服务
- 长文本、代码生成与图像理解等推理任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **不做内容审查对齐 · OpenAI 兼容中转 · 开箱即用**
> L52: > 全部统一走 OpenAI Chat Completions 协议，`model` 字段换名即换模型。

## 星数曲线

```mermaid
xychart-beta
    title "hunmeng2012/Pojia-Ultimate 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 18
    line [5, 6, 8, 9, 10, 11, 13, 14, 15, 16, 17, 17]
```

2026-12-04 5 → 2027-01-02 17（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d537f087ffe4` · [字段定义](../../DATASET.md)*
