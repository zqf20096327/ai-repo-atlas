# racstan/opencode-freellmapi

⭐ 10 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/racstan/opencode-freellmapi) · [官网](https://www.npmjs.com/package/opencode-freellmapi) · 个人维护

**OpenCode 插件：启动时自动同步 FreeLLMApi 模型目录**

面向 opencode 用户的插件，在每次启动时调用 FreeLLMApi 的 /models 接口，将标记为 available 的条目写入 opencode 的 freellmapi provider 配置，包含各模型的上下文窗口与工具调用支持信息。兼容 opencode v1 与 v2 两代配置格式，URL 与 API key 可从 provider 配置、插件选项、环境变量或凭据存储中按优先级读取；FreeLLMApi 不可达或无可用模型时不改动现有配置。通过 npm 安装，支持固定版本或直接跟踪 GitHub 源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动时自动拉取并同步 FreeLLMApi 模型目录到 opencode
- 兼容 opencode v1（opencode-ai）与 v2（@opencode/cli）配置格式
- 按优先级从配置文件、插件选项、环境变量、凭据存储读取 URL 与 key
- 同步失败时保持既有模型配置不变

## 适用场景

- 在 opencode 中使用 FreeLLMApi 提供的可用模型列表
- 避免手动维护 opencode 配置中的模型条目
- 固定或跟踪插件版本进行安装

## 场景标签

 · 领域:LLM 基础设施/开发工具插件

## 证据(README 行号)

> L7: OpenCode plugin that automatically syncs the FreeLLMApi model catalog into opencode's model picker at every startup.
> L9: Works with both opencode lines:

## 星数曲线

```mermaid
xychart-beta
    title "racstan/opencode-freellmapi 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5525f8e25321` · [字段定义](../../DATASET.md)*
