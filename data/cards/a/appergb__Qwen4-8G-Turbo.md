# appergb/Qwen4-8G-Turbo

⭐ 97 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/appergb/Qwen4-8G-Turbo) · [官网](https://drive.google.com/drive/folders/1bb7ycUwhioXovh3XWQbGbYdIGDiNJ3cL) · 个人维护 · 中文 README

**8GB 显存笔记本本地运行 Qwen 35B 模型的推理引擎与网关**

以源码优先方式交付的本地推理方案：包含基于 PolyStrata 上游提交与补丁构建的原生 CUDA 引擎（目标 SM89 架构）、Python 编写的 OpenAI 兼容参考网关（serve.py/local.py），以及权重下载与校验脚本。用户需自备权重或运行脚本从 Hugging Face/ModelScope 下载并做 SHA-256 校验，在 Linux/Windows 自行编译引擎后启动本地服务，默认监听 0.0.0.0:8051，前缀 /v1。仓库不再提供预编译二进制与内置权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关，同时支持 Anthropic Messages 与 Gemini 兼容端点
- 原生引擎以固定上游源码 + 补丁形式交付，可自行修改与二次分发
- Prefix cache 与 1M 上下文长度配置（config/context.txt）
- 社区构建清单机制，用户可提交自编译产物的校验信息

## 适用场景

- 在没有官方便携包的情况下从源码搭建本地 35B 模型服务
- 为本地模型接入 OpenAI/Anthropic 兼容的 API 客户端
- 修改引擎补丁或网关协议以嵌入自己的应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Qwen4-35B-A3B（Heretic-v3 / Q4_K_Pure）+ PolyStrata 补丁引擎 + 参考 OpenAI 兼容网关
> L29: |参考服务与网关|`serve.py`、`local.py`、`qwen_local/`、`config.md`、`config/context.txt`|安装 Python 依赖后可直接使用，也可自行修改协议、界面或调度逻辑|
> L152: 支持 OpenAI Responses、Chat Completions、Completions、Anthropic Messages 与 Gemini 兼容端点，完整协议、鉴权、流式错误处理和反向代理示例见 DEPLOYMEN

## 星数曲线

```mermaid
xychart-beta
    title "appergb/Qwen4-8G-Turbo 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1 --> 105
    line [9, 19, 20, 32, 89, 97, 97]
```

2026-12-18 9 → 2026-12-24 97（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10988af6f606` · [字段定义](../../DATASET.md)*
