# eowl/copilot-adapter

⭐ 33 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/eowl/copilot-adapter) · [官网](https://marketplace.visualstudio.com/items?itemName=Eowl.copilot-adapter) · 个人维护 · 中文 README

**VS Code 扩展：让第三方模型接入原生 Copilot Chat**

以 VS Code 扩展形式扩展原生 Copilot Chat，内置 DeepSeek、MiniMax、Kimi、Qwen、智谱、小米 MIMO、字节（火山引擎/BytePlus）等提供方的端点与模型清单，用户填入自己的 API key 后在 Copilot 模型选择器中直接切换模型，无需 Copilot 订阅与本地代理。提供思考级别配置、视觉代理（为纯文本模型转述图片）、前缀缓存命中率日志、token 用量上报与动态比率校准、自定义模型（OpenAI 兼容端点）、余额与单价显示。API key 存于 VS Code Secret Storage，运行时零第三方依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 7 类提供方端点与模型清单，支持自定义 OpenAI 兼容模型
- 视觉代理：用视觉模型转述图片给纯文本模型
- 前缀缓存重排与缓存命中率日志（DeepSeek/Qwen/智谱）
- API key 仅存于 OS 凭据管理器，运行时零依赖

## 适用场景

- 没有 Copilot 订阅，用自有 API key 在 Copilot Chat 中使用第三方模型
- 在 DeepSeek/Qwen/智谱等多个提供方之间按任务切换模型
- 让纯文本模型也能处理带图片附件的对话

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Extend VS Code's native Copilot Chat with third-party AI models. Switch between supported models directly from the C
> L17: |Provider|Endpoints|Models|Remarks|

## 星数曲线

```mermaid
xychart-beta
    title "eowl/copilot-adapter 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-11 33 → 2026-12-10 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `40d822e32b74` · [字段定义](../../DATASET.md)*
