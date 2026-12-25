# kayas881/WanGP-Kaggle

⭐ 22 · Jupyter Notebook · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kayas881/WanGP-Kaggle) · 个人维护

**在 Kaggle 免费 T4 上运行 WanGP 视频生成模型的 notebook**

面向希望在 Kaggle 免费 T4 GPU 上运行 WanGP 的用户的原始 notebook：上传后启用 T4 x2 与 Internet，依次运行安装单元并重启内核，最后启动 WanGP 并通过 Gradio URL 访问界面。包含依赖安装、symlink 到 /kaggle/tmp 的约 73GB 存储方案、mmgp 内存管理配置（--profile 4）、SageAttention 与 4-step Lightning LoRAs 预配置。作者注明这是原始版本，更简短的设置在 Wangp-new-kaggle；当前上游兼容性需重新检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 Kaggle T4 x2 配置的完整 notebook（依赖安装、内核重启、启动流程）
- ckpts 目录 symlink 到 /kaggle/tmp，利用约 73GB 临时存储
- 预配置 mmgp（--profile 4）、SageAttention 与 4-step Lightning LoRAs
- 支持 Text2Video / Image2Video 等多种任务类型与模型切换

## 适用场景

- 在 Kaggle 免费 GPU 上生成文生视频/图生视频
- 无需本地 GPU 试用 WanGP 的多种视频模型
- 参考 T4 上的存储与显存优化配置

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # WanGP on Kaggle — original notebook
> L3: This is my first notebook for running upstream WanGP on a Kaggle T4. It keeps the earlier package and symlink troubl
> L24: 2. Enable GPU: **Settings → Accelerator → GPU T4 x2**

## 星数曲线

```mermaid
xychart-beta
    title "kayas881/WanGP-Kaggle 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-12", "2026-12-25"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-26 20 → 2026-12-25 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f64402839f67` · [字段定义](../../DATASET.md)*
