# GISWLH/CAS-Canglong

⭐ 13 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/GISWLH/CAS-Canglong) · [官网](https://huggingface.co/spaces/LonghaoWang/CAS-Canglong) · 个人维护 · 中文 README

**面向气候科研者的 SST/ENSO AI 预报模型，1–16 个月预报**

基于 ERA5 训练的三维 Earth-specific transformer，逐月预测全球海表温度（SST）与 ENSO，预报时效 1–16 个月。仓库提供 PyTorch 实现、单文件 273 MB checkpoint、CLI 推理脚本、分组 SHAP 与模块敏感性可解释性工具（canglong-explain），以及 Gradio 版 Hugging Face Space。预报结果经 TCC/RMSE 等指标与 CMA、ECMWF、NMME、IRI plumes 等业务模式做样本外对比验证。可解释性工具声明可接受任意网格化 PyTorch 模型，但文中注明其运行结果与论文图 3a/4a 百分比不完全一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0.25° 全球 SST 与 32 成员集合 ENSO 预报，时效 1–16 个月
- 分组精确 SHAP（256 组合）与模块敏感性可解释性工具
- 单文件 .tar.gz checkpoint（约 273 MB）本地推理，示例路径无需 GPU
- 提供 Hugging Face Space 在线交互地图与 NetCDF/CSV 下载

## 适用场景

- 生成未来 1–16 个月全球 SST 与 ENSO 概率预报
- 对 SST 预报做 SHAP 归因与模块敏感性分析
- 下载月度 SST 距平地图与 Niño 3.4 指数数据做后续分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: CAS-Canglong is a 3-D Earth-specific transformer that learns the coupled ocean–atmosphere system from ERA5 and pred
> L19: monthly global sea-surface temperature (SST) and ENSO. In our *Advanced Science* paper, CAS-Canglong improves 1–3-m
> L88: pip install "canglong[paper,plot] @ git+https://github.com/GISWLH/CAS-Canglong.git"

## 星数曲线

```mermaid
xychart-beta
    title "GISWLH/CAS-Canglong 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-20", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dafa01d1c52b` · [字段定义](../../DATASET.md)*
