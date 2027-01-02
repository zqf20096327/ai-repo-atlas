# abn/opencode-lemonade

⭐ 14 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/abn/opencode-lemonade) · [官网](https://abn.is/void/lemonade-models-in-opencode/) · 个人维护

**OpenCode 插件：自动发现 Lemonade 本地模型并注册 provider**

一个 v2 OpenCode 插件，连接 OpenCode 与 Lemonade 服务器：启动时查询 /v1/models 发现全部已下载模型，通过 provider transform 自动注册，免去在 opencode.json 中手动枚举模型、上下文长度、输出 token 上限与视觉模态。读取 ctx_size、tool-calling/reasoning 标签做能力映射，支持 glob/正则过滤，默认只暴露已就绪的本地权重模型。需 OpenCode 2.x，v1 需固定 0.3.0 旧版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置自动注册 lemonade provider（openai-compatible）
- 启动时动态发现模型，读取 ctx_size 与输出 token 限制
- 视觉模型检测与 tool-calling/reasoning 标签能力映射
- 已下载过滤与 glob/正则/标签模式过滤

## 适用场景

- 在 OpenCode 里使用 Lemonade 本地模型而不用手写模型清单
- 新下载的本地模型自动出现在模型选择器中
- 按标签或通配符过滤可用的本地模型

## 场景标签

 · 领域:LLM 基础设施/插件

## 证据(README 行号)

> L22: This plugin connects OpenCode to a Lemonade server, discovering all available or downloaded models at startup and r
> L28: - **Zero-config auto-registration**: automatically configures the `lemonade` provider with `@opencode/ai/providers/

## 星数曲线

```mermaid
xychart-beta
    title "abn/opencode-lemonade 星数(近 8 点)"
    x-axis ["2026-10-23", "2026-10-29", "2026-11-06", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 4, 3, 10, 11, 12, 13, 13]
```

2026-10-23 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a5342ec662d7` · [字段定义](../../DATASET.md)*
