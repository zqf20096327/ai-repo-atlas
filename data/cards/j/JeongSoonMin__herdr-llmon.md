# JeongSoonMin/herdr-llmon

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/JeongSoonMin/herdr-llmon) · 个人维护

**Herdr 侧边栏 mod：监控并卸载本地已加载 LLM 模型**

Herdr 应用的侧边栏 mod，读取本地 LLM 服务器（Ollama、LM Studio、llama.cpp、MLX/vLLM 及 OpenAI 兼容端点）的 API，显示当前已加载模型及显存/内存占用，提供一键或批量 API 卸载、经 PID 验证的本地进程停止、可用模型目录加载/切换，以及 macOS/Linux 上的服务器日志实时尾随。轮询支持自动降频与暂停，配置持久化于 herdr-app 配置目录。通过 Herdr Agent 安装或手动复制 mod 目录并编辑布局 JSON。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ollama、LM Studio、llama.cpp、MLX/vLLM/OpenAI 兼容服务器的模型检测与卸载
- 经进程名验证的本地服务器 SIGTERM/taskkill 停止（macOS/Linux/Windows）
- 可用模型目录：查看服务器全部模型并一键 Load/Switch
- 悬浮详情窗口含模型卡片、端点管理与日志尾随

## 适用场景

- 监控本地多个 LLM 服务器上已加载模型的显存占用
- 用完模型后一键卸载释放显存/内存
- 在 Herdr 侧边栏直接切换服务器上的已加载模型

## 场景标签

 · 领域:LLM 基础设施/本地推理监控

## 证据(README 行号)

> L3: Local LLM model monitor & unload sidebar mod for Herdr.
> L5: Displays currently loaded local LLM models (from **Ollama**, **LM Studio**, **LM Studio Bionic**, **llama.cpp**, **M
> L11: ## Supported Backends

## 星数曲线

```mermaid
xychart-beta
    title "JeongSoonMin/herdr-llmon 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0daebe7d1336` · [字段定义](../../DATASET.md)*
