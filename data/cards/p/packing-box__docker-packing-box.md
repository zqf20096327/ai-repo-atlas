# packing-box/docker-packing-box

⭐ 70 · YARA · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/packing-box/docker-packing-box) · 个人维护

**面向安全研究者的加壳检测数据集生成与模型训练 Docker 工具箱**

Docker 容器形式的 CLI 环境，集成可执行文件分析器、加壳检测器、加壳/脱壳器，支持 PE、ELF、Mach-O 格式。通过 YAML 配置文件（analyzers/detectors/packers/algorithms/features.yml）管理工具条目与机器学习流水线，提供 dataset 工具生成/合并/筛选数据集、model 工具执行训练/测试/比较，并支持 LLM 分类（algorithms.yml 的 LLM 段，需挂载缓存卷持久化提示与模型下载）。面向研究者评估静态检测技术、自动化训练流水线。仅提供 docker build/run 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dataset 工具支持生成/合并/筛选/更新加壳样本数据集（make/merge/select/update）
- model 工具覆盖训练/测试/比较三阶段机器学习流水线
- YAML 配置文件定义工具条目、特征与训练算法
- 支持 LLM 分类方式，提示文件可编辑

## 适用场景

- 批量加壳可执行文件并构建训练数据集
- 训练和比较多种算法的加壳检测模型
- 评估多种检测工具对加壳样本的判定
- 可视化加壳与未加壳样本的布局差异

## 场景标签

`模型训练` `网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: This Docker container is a CLI environment featuring a toolkit that gathers executable analyzers, packing detectors
> L94: Machine Learning models are fine-tuned through the YAML configuration files. They consist in:
> L152: LLM classification can be defined in the `LLM` section of the `algorithms.yml`. To persist prompt tuning and model

## 星数曲线

```mermaid
xychart-beta
    title "packing-box/docker-packing-box 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-13", "2026-12-06"]
    y-axis "stars" 67 --> 71
    line [68, 69, 70, 70]
```

2026-11-06 68 → 2026-12-06 70（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cb564719d60d` · [字段定义](../../DATASET.md)*
