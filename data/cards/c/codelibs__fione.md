# codelibs/fione

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/codelibs/fione) · [官网](https://fione.codelibs.org/) · 组织维护

**自托管 AutoML 服务器：从表格/文档/图像训练模型供 AI 工具预测**

开源 AutoML 服务器，接受 CSV、Excel、Parquet 或文档/图像 ZIP 上传，自动完成特征工程、多引擎（LightGBM/XGBoost/CatBoost、随机森林、线性模型、神经网络）训练与集成，输出排行榜、模型解释与预测。无需机器学习专业知识，提供 EasyML 向导与专家视图。模型预测可通过 MCP 供 Claude Code/Codex 等 AI 工具调用，也可经 REST API、Fione Serving 或浏览器使用。自带用户/角色/项目共享与 S3 兼容存储，一条 docker compose 命令部署，镜像仅 amd64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 接口供 Claude Code/Claude Desktop/Codex 完成建项目、上传、训练、预测全流程（自带语言模型，Fione 本身不含 LLM）
- AutoML 引擎：Optuna 调参、多模型集成、自动特征工程与泄漏检测
- 模型解释：混淆矩阵、ROC/PR 曲线、部分依赖图与单条预测贡献
- Fione Serving 预测 API 与 fione-sdk Python 客户端

## 适用场景

- 用浏览器向导从表格数据训练分类/回归模型
- 让 Claude Code 等 AI 工具通过 MCP 直接训练模型并读取预测
- 将训练好的模型以 REST API 形式部署为预测服务
- 从 PostgreSQL/MySQL/MariaDB 查询结果构建训练数据集

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Fione is an open-source AutoML server that makes predictions your AI can use. Train a model from a
> L31: - **Its own AutoML engine**: gradient boosting with LightGBM, XGBoost and CatBoost, random
> L70: MCP clients such as Claude Code or Codex use Fione at `/mcp` with an API token or, where

## 星数曲线

```mermaid
xychart-beta
    title "codelibs/fione 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `21c1e5131b06` · [字段定义](../../DATASET.md)*
