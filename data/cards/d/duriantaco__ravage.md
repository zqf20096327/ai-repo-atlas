# duriantaco/ravage

⭐ 60 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/duriantaco/ravage) · 个人维护

**面向授权目标的证据优先 AI Web 安全测试 CLI**

针对自有的或明确授权测试的运行中 Web 应用做评估的命令行工具：确定性侦察与验证为核心，可选接入模型驱动的攻击循环，范围、认证、流量记账与证据均保持在代码级边界内。首次扫描无需模型密钥、浏览器或 Docker；模型驱动命令需要 provider API key，付费模型需显式确认，进程类攻击默认在 Docker 中运行。远程执行 fail-closed 需显式标志。当前为 pre-1.0 研究alpha，只产出发现不修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性侦察/表面扫描无需模型密钥即可运行
- 模型驱动攻击采用证据门控，未验证的模型断言不作为确认发现
- 托管认证：表单登录、bearer token、角色感知映射与授权矩阵
- 源码引导验证：本地映射 Flask/FastAPI 路由到 sink 流，边界受限

## 适用场景

- 对自己开发或获授权的 Web 应用做安全评估
- 用受控身份测试登录后的多角色权限差异
- 用 XBEN 基准做本地化的模型攻击能力评测

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Ravage is an evidence-first CLI for assessing a running web application that
> L7: reconnaissance and validation with an optional model-driven attack loop, while
> L82: Add a supported provider key, such as <code>OPENAI_API_KEY</code>, to

## 星数曲线

```mermaid
xychart-beta
    title "duriantaco/ravage 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-26", "2026-11-30", "2026-12-03"]
    y-axis "stars" 55 --> 61
    line [56, 58, 59, 60, 60]
```

2026-10-31 56 → 2026-12-03 60（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0b393eefc545` · [字段定义](../../DATASET.md)*
