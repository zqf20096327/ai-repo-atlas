# dromeraarenas/iamule

⭐ 15 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/dromeraarenas/iamule) · 个人维护

**P2P 分片协同运行超大规模开源 LLM 的桌面节点应用**

用户电脑加入一个分布式推理网络：模型的层与专家被拆分到多台机器，各节点只持有自己的分片，从而运行单机装不下的开源模型；节点共同协商网络当前可运行的模型（Qwen3 系列阶梯），并随节点加入向上切换。通过投机解码与延迟感知链路适配互联网延迟。提供桌面应用与 CLI，暴露 OpenAI 兼容 API（默认端口 4665/4667），支持 CUDA/Vulkan/CPU 自动选择。聊天留在本机，模型下载需确认，可选网页搜索仅发送查询。当前处于早期阶段，公共网络节点较少。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 模型分片跨节点分布，单机可参与运行超大模型
- OpenAI 兼容 API，可接入 OpenCode、VS Code/Continue、Open WebUI 等客户端
- CUDA/Vulkan/CPU 后端自动选择
- 应用内创建带独立密钥的 agent 配置并可撤销访问

## 适用场景

- 用多台各自的电脑协同跑单机装不下的大模型
- 把本地网络作为编辑器/编码 agent 的 OpenAI 兼容后端
- 局域网内与同伴节点共享 GPU 与内存服务模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run large open-weight LLMs together, peer to peer, over the internet.
> L29: - 🔌 **OpenAI-compatible API.** Plug in OpenCode, VS Code/Continue, Open WebUI or your own agents.
> L74: IAMule speaks the OpenAI API. In the app, open *Inicio → + Agente* to get a ready configuration (with its own key) 

## 星数曲线

```mermaid
xychart-beta
    title "dromeraarenas/iamule 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-31 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `77a1046f19fe` · [字段定义](../../DATASET.md)*
