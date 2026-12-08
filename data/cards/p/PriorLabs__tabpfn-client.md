# PriorLabs/tabpfn-client

⭐ 259 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/PriorLabs/tabpfn-client) · [官网](https://www.priorlabs.ai) · 组织维护

**为数据科学工作者提供表格基础模型 TabPFN 的 API 客户端**

该仓库是 TabPFN（表格数据基础模型）的 Python 客户端库，通过云端 API 调用服务端完成分类与回归推理，数据会上传至官方服务器处理。提供模型版本固定、thinking mode（以更多 fit 计算换取预测质量）、fit 缓存、已拟合模型的保存/跨机器加载、异步提交 fit/predict、耗时统计与回归分布绘图等功能。使用前需在 platform.priorlabs.ai 生成 token 进行认证，每日用量有限额。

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

- sklearn 风格接口：TabPFNClassifier / TabPFNRegressor 的 fit/predict
- thinking mode 多档 effort 与分组/时间列支持
- fit_with_cache 与已拟合模型的保存、加载、跨进程复用
- submit_fit/submit_predict 异步提交与 wait 轮询机制

## 适用场景

- 几行代码完成表格数据的分类与回归预测
- 在小数据集上以 API 方式使用表格基础模型
- 拟合开销大的任务中断后恢复并等待同一 fit

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: TabPFN is a foundation model for tabular data that outperforms traditional methods while being dramatically faster.
> L25: This is a cloud-based service: your data will be sent to our servers for processing.
> L33: - **TabPFN Client (this repo)**: Easy-to-use API client for cloud-based inference

## 星数曲线

```mermaid
xychart-beta
    title "PriorLabs/tabpfn-client 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-25", "2026-11-29", "2026-12-07", "2026-12-08"]
    y-axis "stars" 251 --> 260
    line [252, 253, 255, 256, 257, 258, 259, 259]
```

2026-11-08 252 → 2026-12-08 259（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5a1e5ad39856` · [字段定义](../../DATASET.md)*
