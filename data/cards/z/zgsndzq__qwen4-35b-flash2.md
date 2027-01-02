# zgsndzq/qwen4-35b-flash2

⭐ 19 · C++ · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/zgsndzq/qwen4-35b-flash2) · 个人维护 · 中文 README

**在 8 GB 笔记本 GPU 上本地运行 35B MoE 模型的推理引擎整合包**

基于上游 Strata v0.2.44 引擎的调优整合发行，面向 Qwen4-35B-A3B（GGUF 量化）在单张 8 GB 笔记本 GPU 上的本地推理：内置专家缓存、DFlash2/MTP 投机解码、300K 上下文与专家 miss 剪枝等调优配置，提供 OpenAI 兼容 API 服务与并行入口（单进程 3 并发）。Windows Releases 提供 zip 包，内含编译好的引擎、CUDA 运行时 DLL、服务器与终端聊天客户端，无需构建工具链；模型权重需另行从 Hugging Face 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务，监听 http://127.0.0.1:18080/v1
- DFlash2 与 MTP 两种 drafter 配置，另提供 Swift 与 abliterated 权重启动器
- 并行入口单进程支持 3 并发请求共享同一引擎与显存
- 附带基线对照配置（base/normal）与 512K 上下文诊断配置

## 适用场景

- 在 8 GB 显存笔记本上本地运行 35B MoE 模型
- 为本地多个 agent/IDE 客户端提供共享的 OpenAI 兼容 API
- 通过诊断配置对比调优与基线的推理吞吐差异

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: 3. **Double-click `runtime\llmserver.bat`** — OpenAI-compatible API at `http://127.0.0.1:18080/v1` (works with Open
> L54: DFlash2 + wide lookup chain, `k8v4` KV and 131072 context. Point three agents,
> L92: integration is model-agnostic**, the same pipeline carries Qwen4, Swift and an

## 星数曲线

```mermaid
xychart-beta
    title "zgsndzq/qwen4-35b-flash2 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 20
    line [13, 16, 17, 18, 19, 19]
```

2026-12-27 13 → 2027-01-02 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `3f08aedaf9f6` · [字段定义](../../DATASET.md)*
