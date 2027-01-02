# franzmoca/gemma4-gufo-extension

⭐ 14 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/franzmoca/gemma4-gufo-extension) · 个人维护

**为 Gufo 推理运行时提供 Gemma 4 模型支持的源码扩展**

面向 Gufo 本地推理运行时的源码扩展，为 Google Gemma 4 系列（31B、31B QAT、26B-A4B MoE）的 GGUF 权重提供加载与推理驱动，目标平台为 Linux x86-64 / Strix Halo gfx1151（ROCm）。支持 MTP 投机解码、prompt lookup、BF16 视觉旁路、批量会话、原生工具调用与共享服务缓存。构建需与 Gufo 主仓联合 cmake 编译或用 Nix flake 构建，README 还给出按 Gufo 版本的验证结果与已知失败项清单。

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

- 支持 Gemma 4 31B / 31B QAT / 26B-A4B 的 GGUF 权重加载
- MTP 投机解码（最多 15 tokens 草稿）与 prompt lookup
- BF16 视觉 sidecar、图像输入、原生工具调用与推理预算控制
- 提供 Nix flake 构建与版本化 release 流程

## 适用场景

- 在 Strix Halo (gfx1151) 上本地运行 Gemma 4 模型
- 为 Gufo 服务器启用 MTP 投机解码加速能力
- 在本地推理中启用 Gemma 4 的视觉输入与工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A Gufo source extension for Google's
> L10: with `gemma4-assistant` MTP drafting, prompt lookup, the BF16 vision sidecar,
> L103: The extension needs extension API 0.3.68 or later (Gufo v0.41.0 provides

## 星数曲线

```mermaid
xychart-beta
    title "franzmoca/gemma4-gufo-extension 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 13, 14, 14]
```

2026-12-03 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e35138eb19b1` · [字段定义](../../DATASET.md)*
