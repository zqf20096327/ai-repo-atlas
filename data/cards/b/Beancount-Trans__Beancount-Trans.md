# Beancount-Trans/Beancount-Trans

⭐ 82 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Beancount-Trans/Beancount-Trans) · [官网](https://trans.dhr2333.cn/) · 个人维护 · 中文 README

**给记账用户：账单自动转 Beancount 复式账本并出报表**

Web 平台，用户上传支付宝/微信等账单后自动转换为可审计的 Beancount 复式记账数据，并提供财务报表分析。分类在本地完成、不经大模型，解析页不保留上传文件；使用 bert-base-chinese 预训练模型（需从 Hugging Face 拉取）。提供云平台注册使用与自托管两种路径，自托管通过 git clone 加 docker compose 运行；另提供 DeepSeek Harness 插件用于账本查询与分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上传账单自动转换为可审计的 Beancount 复式记账数据
- 分类在本地完成，不经大模型，账单隐私不出本机
- 提供云平台与 docker compose 自托管两种使用方式
- 提供 DeepSeek Harness 插件（账本查询工具、分析预设、日记账面板）

## 适用场景

- 把导出的账单快速转成 Beancount 账本而少手工录入
- 自托管一套私有记账转换服务，账单数据留在本地
- 在 AI 客户端中直接查询和分析自己的账本

## 场景标签

 · 领域:个人财务/记账工具

## 证据(README 行号)

> L9: **上传账单，自动转换为可审计的 Beancount 复式记账数据，并在几分钟内分析财务报表**。
> L15: 解析页不保留上传文件；分类在本地完成，不经大模型，无需担心账单隐私。

## 星数曲线

```mermaid
xychart-beta
    title "Beancount-Trans/Beancount-Trans 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 81 --> 84
    line [82, 83, 82, 82]
```

2026-12-03 82 → 2027-01-01 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5f95e31181d2` · [字段定义](../../DATASET.md)*
