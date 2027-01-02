# hexsyro/diamond-price-api

⭐ 73 · Jupyter Notebook · 推送 2026-12-21 · [GitHub](https://github.com/hexsyro/diamond-price-api) · 个人维护

**面向开发学习者的钻石价格预测 REST API 服务**

用 FastAPI 封装 scikit-learn 回归流水线，提供钻石物理属性到价格的预测接口。请求经 Pydantic 校验（字段、类型、数值范围、类别值、批量上限），采用 X-API-Key 认证与常量时间比较，返回预测值及模型版本与请求 ID。启动时加载模型，模型不可用时 /predict 与 /ready 返回 503。提供 pytest 测试套件与 Docker 镜像；公开预测端点未配置。README 明确声明仅作演示学习用途，不用于估价或购买决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pydantic 请求校验：非法输入在推理前返回 422 与字段级错误
- X-API-Key 认证、环境变量配置与常量时间密钥比较
- API 与本地推理共享同一 predict_records 路径并有奇偶性测试
- 提供 Docker 镜像、/health 与 /ready 健康检查

## 适用场景

- 学习如何将 scikit-learn 模型封装为带认证与校验的 API
- 参考 Pydantic 校验与健康检查的 API 工程实践
- 本地或容器化部署一个回归预测服务做演示

## 场景标签

 · 领域:机器学习服务/预测 API

## 证据(README 行号)

> L3: **A validated, API-key-protected prediction service for estimating diamond prices from their physical attributes.**
> L5: This project serves a scikit-learn regression pipeline through FastAPI. It validates each request, returns predictio
> L37: |`POST /predict`|`X-API-Key` header|Predict prices for 1–100 diamonds|

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/diamond-price-api 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 76
    line [38, 44, 47, 51, 55, 61, 65, 70, 72, 73, 73]
```

2026-12-21 38 → 2027-01-02 73（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8a84ef97f81f` · [字段定义](../../DATASET.md)*
