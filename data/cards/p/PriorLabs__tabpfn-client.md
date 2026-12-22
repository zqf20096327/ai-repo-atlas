# PriorLabs/tabpfn-client

⭐ 263 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PriorLabs/tabpfn-client) · [官网](https://www.priorlabs.ai) · 组织维护

**表格基础模型 TabPFN 的云端 API 客户端库**

TabPFN 是面向表格数据的预训练基础模型，本仓库是其云端 API 的 Python 客户端：以 scikit-learn 风格的 TabPFNClassifier/TabPFNRegressor 提供分类与回归预测，数据上传至 PriorLabs 服务器处理。支持版本固定、thinking mode（多档算力换预测质量）、fit 缓存、拟合模型跨进程保存/加载、异步提交 fit/predict 与耗时统计；需先在平台生成 API token，每日用量与 thinking 配额受账号限制。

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

- scikit-learn 风格接口调用云端 TabPFN 做表格分类/回归
- thinking mode 提供从 micro 到 max 的多档 effort 与超时/指标配置
- fit_with_cache 与 save_model/load_model 支持拟合结果跨机器复用
- submit_fit/wait_for_fit 等异步提交与轮询机制

## 适用场景

- 在表格数据上快速训练分类或回归模型
- 在 Colab 笔记本中跟随教程体验 TabPFN
- 拟合耗时长时异步提交并跨进程复用拟合结果

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L12: TabPFN is a foundation model for tabular data that outperforms traditional methods while being dramatically faster.
> L33: - **TabPFN Client (this repo)**: Easy-to-use API client for cloud-based inference
> L25: This is a cloud-based service: your data will be sent to our servers for processing.

## 星数曲线

```mermaid
xychart-beta
    title "PriorLabs/tabpfn-client 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 255 --> 264
    line [256, 257, 258, 259, 260, 261, 262, 263, 263]
```

2026-11-23 256 → 2026-12-22 263（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6d7394be70c5` · [字段定义](../../DATASET.md)*
