# healthlabstech/opencell

⭐ 8 · JavaScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/healthlabstech/opencell) · [官网](https://opencell.healthlabs.tech) · 组织维护

**CellGemma 细胞模型的 3D 可视化界面：展示基因扰动预测结果**

为 Google DeepMind 的 CellGemma（基于 Gemma 的细胞扰动预测模型）提供浏览器端 3D 可视化界面：运行药物或基因敲低预测后，在可旋转的 3D 细胞上标示基因上调（红）与下调（青），附通俗解读与 NCBI 基因卡片，结果可导出 CSV/JSON。提供托管站点（Google 登录、5 次免费运行）、自建 CellGemma 服务器与完全自托管三种方式；自托管需约 24GB 显存的 NVIDIA GPU。声明仅供研究使用，非 Google 官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测结果映射到可交互 3D 细胞，基因按位置标注上下调
- 三种运行方式：托管站点、自带服务器、完全自托管（约 24GB NVIDIA GPU）
- server/ 提供 FastAPI 的 CellGemma HTTP API（密钥、限流、队列）
- 内置两个已发表实验验证案例与 Google 报告的基准

## 适用场景

- 在浏览器中快速试用 CellGemma 做扰动预测
- 在自己的 GPU 上自托管运行，数据不出本地
- 以 3D 可视化和 CSV/JSON 导出分享预测结果
- 查看内置基准与已发表案例学习扰动预测概念

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: CellGemma (`google/cellgemma-e4b`) is a Gemma-based model that predicts how a cell's genes respond to a drug or a g
> L31: |**Self host everything**|An NVIDIA GPU with about 24 GB of memory.|Full control. Nothing leaves your machine.|

## 星数曲线

```mermaid
xychart-beta
    title "healthlabstech/opencell 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-10 7 → 2026-12-17 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `1c605a25067c` · [字段定义](../../DATASET.md)*
