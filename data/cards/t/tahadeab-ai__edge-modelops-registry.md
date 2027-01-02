# tahadeab-ai/edge-modelops-registry

⭐ 3 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/tahadeab-ai/edge-modelops-registry) · [官网](https://huggingface.co/tahadhiab) · 个人维护

**面向边缘/端侧 AI 应用的模型注册与 OTA 分发仓库**

集中式 ModelOps 与 OTA 模型注册仓库，为作者的多个边缘 AI 应用（silent-exec、aravision-ai、shelf-pulse-ai 等）提供模型目录与分发：从 Hugging Face Hub 同步元数据，经 GitHub Actions 生成经 schema 校验的 manifest.json 与按应用划分的 JSON feed，客户端通过 Raw HTTPS 拉取并以 SHA-256 校验完整性；发布流程可选 Ed25519 对 manifest 签名，提供 fail-closed 的签名校验脚本。收录 GGUF、NCNN 格式模型条目，模型新增通过编辑 sources.yaml 并运行同步/校验脚本完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按应用拆分的 JSON OTA feed 与版本锁定 Release 资产
- SHA-256 链接校验与 Ed25519 manifest 签名（--require-signature 下缺失即失败）
- Hugging Face Hub → GitHub Actions → registry 的自动同步流程
- 收录 GGUF（含 mmproj/lora）与 NCNN 格式模型目录

## 适用场景

- 为 Android 端侧 AI 应用提供模型 OTA 更新源
- 集中管理多个项目引用的模型版本与格式工件
- 需要可验证完整性的模型分发流程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: Centralized, multi-project ModelOps & OTA Model Delivery Registry serving Taha's edge and on-device AI applications 
> L13:     HF["Hugging Face Hub<br/>(LFS SHA-256 & Sizes)"] -->|"sync_manifest.py<br/>verify_links.py"| GHA["GitHub Action
> L14:     GHA -->|"Schema-validated"| REG["registry/manifest.json<br/>& registry/feeds/*.json"]

## 星数曲线

```mermaid
xychart-beta
    title "tahadeab-ai/edge-modelops-registry 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5df14d2a62a4` · [字段定义](../../DATASET.md)*
