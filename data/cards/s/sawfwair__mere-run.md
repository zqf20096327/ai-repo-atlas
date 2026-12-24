# sawfwair/mere-run

⭐ 102 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sawfwair/mere-run) · [官网](https://mere.run) · 组织维护

**在 Mac 本地运行文本/图像/语音/视频/音乐 AI 模型的 CLI 与 Studio**

mere.run 提供 CLI 与 Studio 两个入口，在 Apple Silicon Mac 上本地运行聊天、图像生成与编辑、语音合成与转录、视频与音乐生成、视觉检测与 3D 重建、地理空间推理等任务工作流，并通过 `model pull` 拉取权重、`api serve` 提供回环地址上的 OpenAI 兼容 API。要求 macOS 15 及以上的 Apple Silicon Mac，部分模型有统一内存下限；多数示例模型需在下载前接受许可条款，README 声明运行时支持不等于检查点的使用授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容回环 API 服务（/v1/chat/completions、/v1/models、Messages API）
- 任务表覆盖聊天、检索嵌入、图像、视频、音乐、语音、视觉、3D、地理空间等约 20 类工作流
- 支持 LoRA 适配器训练与评测包运行、基准测试与提升检查
- 支持图工作流的本地/远程执行、插件发现与模型驻留管理

## 适用场景

- 在 Mac 上本地跑模型做聊天、图像和视频生成
- 本地起 OpenAI 兼容 API 接入客户端或编码 agent
- 本地语音转录、说话人分离与音频增强/分轨
- 训练小体积 LoRA 适配器并复用于兼容检查点

## 场景标签

`模型评测` `图像生成` `语音合成` `视频生成` · 领域:评测与运维

## 证据(README 行号)

> L12: Run AI models on your Mac with the `mere.run` command-line interface (CLI)
> L121: |API serving|`api serve`, `open-webui quickstart`, `model runtime`, `status`|Serve local models, connect clients, 
> L284:    curl http://127.0.0.1:8080/v1/chat/completions \

## 星数曲线

```mermaid
xychart-beta
    title "sawfwair/mere-run 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-24"]
    y-axis "stars" 96 --> 103
    line [97, 98, 99, 100, 101, 102, 102]
```

2026-11-25 97 → 2026-12-24 102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `703dc6822395` · [字段定义](../../DATASET.md)*
