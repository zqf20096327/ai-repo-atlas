# sc117-labs/plinth

⭐ 275 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sc117-labs/plinth) · [官网](https://plinth.sc117.org/) · 组织维护 · 中文 README

**给 Windows/Linux 用户在本机一键运行本地 LLM 的推理服务**

Plinth 是一个本地 LLM 运行应用：用户从 Hugging Face 选模型，应用读取 GGUF 等文件头部，与显存、内存和磁盘比对后判断能否运行并给出建议版本，随后下载、启动模型并以 OpenAI 与 Anthropic 兼容格式提供 API（默认端口 17870）。内置 llama.cpp、Strata、PolyStrata、Basalt 四种引擎，可按显卡建议并回滚。提供 GUI 聊天页、实时监控、基准测试、SHA-256 校验下载与 hf-mirror/ModelScope 镜像选项。数据留在本机，无账号与遥测。目前不含语音与图像生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取模型文件头部并与本机显存/内存比对，下载前判断可否运行
- 同时提供 OpenAI 与 Anthropic 兼容 API，应用接入后可自由换模型而地址不变
- 内置四种推理引擎并支持引擎更新回滚
- 提供 `plinth` 命令行（--json 输出）供 agent 与脚本使用

## 适用场景

- 在本机为自己的 Cherry Studio、Open WebUI、Cline 等应用接入本地模型
- 下载大模型前先确认显存是否够用
- 在同一地址下切换或并行运行多个模型

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Plinth runs large language models on your own PC, and keeps them steady.** Pick one and it tells you whether it wi
> L27: Your apps connect to plinth, not to a model. Load a different model and the address stays the same, so there is not
> L83: ## Four engines

## 星数曲线

```mermaid
xychart-beta
    title "sc117-labs/plinth 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 236 --> 278
    line [239, 242, 263, 271, 275]
```

2026-12-27 239 → 2027-01-01 275（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bdfb2602b8fa` · [字段定义](../../DATASET.md)*
