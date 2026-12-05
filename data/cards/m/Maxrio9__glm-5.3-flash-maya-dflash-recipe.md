# Maxrio9/glm-5.3-flash-maya-dflash-recipe

⭐ 6 · HTML · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Maxrio9/glm-5.3-flash-maya-dflash-recipe) · 个人维护

**面向本地部署者的 GLM-5.3-Flash 无损提速配方与基准记录**

针对 Project Maya 推理引擎的优化配方仓库：在 mw00/project-maya v1.1.86 基础上提供 39 个 bit-exact 提交（git format-patch 归档），配合 Anbeeld DFlash2 Q4_K_M 投机解码 drafter，运行 turboderp 的 GLM-5.3-Flash EXL3 4.05bpw 量化模型；给出单一工作站（RTX PRO 6000 Blackwell + Xeon AVX-512）上 code/edit/prose/structured 四类负载的逐级测速表与 256K 上下文验证。其中 5 个 PR 已合入上游 v1.1.88。配方明确声明仅在单一硬件配置上验证，其他硬件不保证可构建或达到相同加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 39 个优化提交以 git format-patch 归档，基于上游 v1.1.86
- 5 个 PR（#1402–#1426）已合入上游 Maya v1.1.88
- 四类负载测速表：code 130.51 tok/s（2.56×）、edit 112.71、prose 92.59、structured 48.63
- 256K 上下文验证：上下文扩 8× 时 KV 显存仅从 0.45 GB 增至 0.76 GB

## 适用场景

- 在 RTX PRO 6000 Blackwell 工作站上本地运行 GLM-5.3-Flash 并提速解码
- 为 Project Maya 贡献或复用已归档的优化补丁
- 评估 DFlash2 投机解码在不同负载下的加速表现
- 核对 256K 长上下文下的 KV 显存占用

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Run **GLM-5.3-Flash** (`turboderp/GLM-5.3-Flash-exl3` @ `4.05bpw`, ~152.6 GB experts) with **Anbeeld DFlash2 Q4_K_M*
> L47: > **Upstream PR Status (`mw00/project-maya`):** **5 of our initial 8 PRs** (`#1403`, `#1422`, `#1423`, `#1424`, `#1

## 星数曲线

```mermaid
xychart-beta
    title "Maxrio9/glm-5.3-flash-maya-dflash-recipe 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-02 4 → 2026-12-05 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7e4aeffcac4a` · [字段定义](../../DATASET.md)*
