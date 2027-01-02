# EnragedAntelope/EA_LMStudio

⭐ 29 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/EnragedAntelope/EA_LMStudio) · 个人维护

**ComfyUI 节点：经本地 LM Studio 调用 LLM/视觉模型**

面向 ComfyUI 工作流的 LM Studio 集成节点：启动时自动发现已加载模型，支持文本提示词增强、最多 4 张图片的视觉描述（可约束为 JSON Schema 输出）、思维链内容抽取、可取消的流式生成与采样参数控制；生成后自动卸载模型释放显存，并在 troubleshooting 输出中报告被服务端丢弃的参数与推理统计。依赖已启用本地服务器的 LM Studio（验证至 0.4.19）与 lmstudio Python 包，支持远程服务器与 API token 配置。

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

- 自动发现 LM Studio 模型并填充节点下拉列表
- JSON Schema 约束解码，下游节点可直接解析输出
- 使用 LM Studio 的 reasoning split 抽取 DeepSeek/Qwen/GLM 等模型的思考内容
- 生成后自动卸载模型（含 draft 模型）并向服务端确认显存释放

## 适用场景

- 在 ComfyUI 工作流中把简短想法增强为完整的文生图提示词
- 用本地视觉模型给图片生成符合 schema 的 JSON 描述供后续节点使用
- 需要管理本地显存、生成后自动卸载模型的ComfyUI用户

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The most fully-featured LM Studio integration for ComfyUI — auto model discovery, multi-image vision, reasoning ext
> L26: ## Installation
> L39: - **LM Studio** with the local server enabled. Validated against **LM Studio 0.4.19**.

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/EA_LMStudio 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-12-04 26 → 2027-01-02 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `183cc5e364b5` · [字段定义](../../DATASET.md)*
