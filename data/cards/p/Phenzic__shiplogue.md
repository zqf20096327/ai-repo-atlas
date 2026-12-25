# Phenzic/shiplogue

⭐ 13 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Phenzic/shiplogue) · [官网](https://shiplogue.dev/) · 个人维护

**为开发者从 IDE/Git/GitHub/AI 会话活动自动起草每日站会更新**

以 VS Code 兼容编辑器扩展形式运行的本地优先工具：追踪文件保存、Git 提交、GitHub PR/issue 与 Cursor AI 提示等一日活动，汇总后交由用户配置的模型后端生成 Done/Next/Blockers 格式的站会草稿，用户审阅编辑后自行复制，默认不自动发布。支持 Ollama 本地推理或自带 API key（Anthropic/OpenAI/Gemini/OpenAI 兼容端点），包含 grounding 校验、提示注入清洗、14 天本地日志保留等机制。Pro 托管服务与付费层目前仅为计划，尚不存在。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 IDE 保存事件、Git 提交、GitHub PR/issue、Cursor 提示等多源采集活动
- 支持 Ollama 本地后端与 BYOK（Anthropic/OpenAI/Gemini/OpenAI 兼容端点）双路径
- grounding 校验移除活动中不存在的文件路径与 issue/PR 引用
- 提示注入清洗与思维型模型输出预算重试机制

## 适用场景

- 每天写站会更新的开发者想从已有工作记录自动起草
- 注重隐私的团队希望站会草稿在本地推理生成
- 使用 Cursor/VS Code 的个人开发者让草稿反映真实 IDE 活动

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: asks a model to write the first draft of your stand-up. Review it, copy it, or
> L57: prompts you gave your AI assistant. Shiplogue reads that evidence, groups it into
> L110: - Runs against **Ollama (default `llama3.2`) or a bring-your-own-key provider**

## 星数曲线

```mermaid
xychart-beta
    title "Phenzic/shiplogue 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-17", "2026-12-25"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-04 10 → 2026-12-25 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `96a3c94c597e` · [字段定义](../../DATASET.md)*
