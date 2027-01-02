# MerlonWAF/merlon

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/MerlonWAF/merlon) · [官网](https://merlonwaf.com/) · 个人维护

**自托管 Web 应用防火墙：Rust 反代+规则+ML 仲裁**

以反向代理形式部署在 Web 应用前：Rust 规则层跑 OWASP CRS v4 签名、速率计数与 IP 信誉，给出 0-100 风险分；灰区请求交给进程内 ONNX 微调 ModernBERT 分类器判定攻击类别与严重度（默认 25ms 截止），GoRules 决策表输出 allow/log/challenge/rate_limit/block。每条决策产生结构化脱敏事件，模型不能单独 block、硬规则不可降级。默认 monitor 模式只记录不拦截，作者声明尚未在生产流量验证，不应作为唯一安全控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双层架构：CRS 规则层全量检查，ML 分类器只判灰区
- 决策可解释：记录命中规则、风险分、模型校准分数与版本
- 隐私设计：密钥/邮箱/卡号在进入模型与日志前脱敏，无遥测
- 模型热替换、策略表热加载、monitor/enforce 模式免重启切换

## 适用场景

- 为自托管 Web 应用加一层不外发数据的 WAF
- 用挑战页与内置 PoW 验证应对爬虫与撞库
- 先 monitor 模式积累决策日志再切 enforce

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L4: reverse proxy. A fast Rust rules layer checks every request. A machine-learning classifier judges
> L96: 4. **Tier 2** (`merlon-judge`). A fine-tuned ModernBERT model with three heads answers three

## 星数曲线

```mermaid
xychart-beta
    title "MerlonWAF/merlon 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c1cd0cc2fdd6` · [字段定义](../../DATASET.md)*
