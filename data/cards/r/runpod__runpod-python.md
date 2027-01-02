# runpod/runpod-python

⭐ 320 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/runpod/runpod-python) · [官网](https://pypi.org/project/runpod/) · 组织维护

**让开发者用 Python 装饰器在 Runpod 云端运行 GPU 函数**

Runpod 官方 Python 库与 CLI（rp），提供两条使用路径：一是通过装饰器定义 GPU 函数并部署到 Runpod 云端，支持实时开发会话（编辑后重跑、日志回传）与生产端点部署；二是作为 Serverless Worker SDK，把含模型定义的 Python 脚本打包为可部署到 Runpod 的自定义端点 API，支持容器模板与 Dockerfile 方式启动，并可在部署前本地测试 worker。需 Python 3.11+，可通过 rp CLI 管理密钥。周期性调度不被 runpod.apps 支持，需外部调度器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装后附带 rp CLI，一条命令完成登录认证
- rp flash dev 提供编辑-重跑-日志回传的实时开发会话
- Serverless Worker SDK 可将 Python 脚本部署为 Runpod 端点 API
- 支持部署前本地测试 worker（--rp_serve_api）

## 适用场景

- 把 Python 中的模型推理函数部署为云端 GPU 端点
- 为 Runpod Serverless 编写自定义 worker 并先在本地调试
- 通过 CLI 管理云端密钥并部署队列函数

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Define GPU functions in Python. Run them in the cloud with one decorator.**
> L43: ## ⚡ | Serverless Worker (SDK)
> L45: This python package can also be used to create a serverless worker that can be deployed to Runpod as a custom endpo

## 星数曲线

```mermaid
xychart-beta
    title "runpod/runpod-python 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 317 --> 321
    line [319, 318, 319, 318, 319, 320, 320]
```

2026-12-04 319 → 2027-01-02 320（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `428569250593` · [字段定义](../../DATASET.md)*
