# duriantaco/ravage

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/duriantaco/ravage) · 个人维护

**对授权目标的 Web 安全测试 CLI：确定性侦察+可选模型驱动攻击**

Ravage 是面向自有权或明确授权应用的命令行安全评估工具，将确定性侦察与验证和可选的模型驱动攻击循环结合，范围、认证、流量记账与证据均在代码边界内控制。首次扫描无需模型 key、浏览器或 Docker；模型驱动攻击需配置 provider API key，且所有结论需差异运行时证据，模型断言不作为确认发现。提供 report.json/Markdown/SARIF 输出、认证身份测试、流量检查回放与 XBEN/TestFire 演示。当前为 pre-1.0 研究alpha，建议用一次性环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性侦察与探测无需模型 key（ravage scan）
- 模型驱动攻击带范围锁定、请求预算与证据门槛
- 支持表单登录、bearer token 及多身份授权矩阵测试
- 输出 report.json/Markdown/SARIF，含 CWE 标签与证据完整性

## 适用场景

- 对自有开发/测试环境做授权安全评估
- 带认证身份的角色越权路由映射与验证
- 本地 XBEN 基准上评测模型驱动的攻击能力

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Ravage is an evidence-first CLI for assessing a running web application that
> L7: reconnaissance and validation with an optional model-driven attack loop, while
> L35: The normal first scan needs no model key, browser, Docker daemon, or external

## 星数曲线

```mermaid
xychart-beta
    title "duriantaco/ravage 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-09"]
    y-axis "stars" 57 --> 62
    line [58, 59, 60, 61, 61]
```

2026-11-10 58 → 2026-12-09 61（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c6a69d04978e` · [字段定义](../../DATASET.md)*
