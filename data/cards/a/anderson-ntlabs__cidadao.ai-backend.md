# anderson-ntlabs/cidadao.ai-backend

⭐ 35 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/anderson-ntlabs/cidadao.ai-backend) · [官网](https://anderson-ntlabs.github.io/cidadao.ai-technical-docs/docs/intro) · 个人维护

**面向巴西政府透明数据的 20 智能体调查分析后端**

Cidadão.AI 的后端 API 仓库（MIT 开源镜像），用 FastAPI 构建多智能体系统，接入 30+ 巴西联邦与州级政府公开数据 API，对政府合同与支出做异常检测（FFT、Z-score、IQR）、模式分析与报告生成，用户通过葡萄牙语自然语言聊天（SSE 流式）获得调查结果。部署在 Railway，依赖 PostgreSQL 与 Redis（本地可退回 SQLite 与内存缓存），含 1,514 个测试。注意：本仓库为镜像，issues 与 PR 不被跟进，维护在站外进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个具巴西文化身份的专业化智能体，含编排器与异常检测
- 接入 30+ 政府透明度 API（联邦 8 个、州级 5 个）
- 葡萄牙语自然语言聊天界面，SSE 流式响应
- 提供 Ollama/PostgreSQL/Redis 组件的自托管文档

## 适用场景

- 调查巴西政府合同与支出中的异常模式
- 通过自然语言提问获取政府公开数据的分析结果
- 自托管一套政府透明度多智能体分析服务

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L115: **Cidadão.AI** analisa contratos governamentais brasileiros usando **20 agentes de IA especializados** com identid
> L50: **Democratizando o acesso aos dados de transparência governamental brasileira através de 20 agentes de IA especiali

## 星数曲线

```mermaid
xychart-beta
    title "anderson-ntlabs/cidadao.ai-backend 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-13 35 → 2026-12-12 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1581d77121f6` · [字段定义](../../DATASET.md)*
