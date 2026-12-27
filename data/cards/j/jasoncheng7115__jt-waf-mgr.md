# jasoncheng7115/jt-waf-mgr

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/jasoncheng7115/jt-waf-mgr) · [官网](https://jasoncheng7115.github.io/jt-waf-mgr/) · 组织维护 · 中文 README

**给 nginx+ModSecurity 运维团队的 WAF 事件管理与变更审批工具**

自托管的 nginx + libmodsecurity v3 + OWASP CRS 4 网页管理器，运行在 nginx 主机上但不处于请求路径。核心功能：将 JSON 审计日志转为可读的事件视图（按站点、攻击类型、来源国家统计），通过模板→静态检查→日志取证→沙箱回归→审批→一键回滚的变更流程管理规则，并提供带哈希链的追加式审计日志与 ISO/IEC 27001 合规视图。可选接入自托管 OpenAI 兼容 LLM 做事件分诊与威胁情报，模型仅提议、放宽数必须人工审批。仅支持单节点，不支持 Apache/HAProxy 等其他代理或引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则变更全程工作流：静态检查、真实流量取证、一次性 nginx 沙箱回归、审批与回滚
- 哈希链追加式审计日志，锚定在数据库之外与 syslog，支持 ISO/IEC 27001 合规视图
- 可选自托管 OpenAI 兼容 LLM 做事件分析与威胁情报，仅提议、程序校验、放宽需人工
- 敏感字段在存储前脱敏；国家封禁、临时 IP 封禁、请求量统计等可选模块

## 适用场景

- 小团队管理单台 nginx 主机上的 WAF，要求每次规则变更可审计可回滚
- 排查 CRS 误报并走审批流程生成排除规则
- 定期用本地 LLM 分析 WAF 事件并推送告警到 Teams/Telegram 等渠道
- 跟踪站点所用软件的被在野利用漏洞并生成虚拟补丁

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: > A self-hosted web manager for **nginx + libmodsecurity v3 + OWASP CRS 4**: read what the WAF did, tune it through
> L35: - **Let a model help, never decide alone**: a scheduled analysis with your own OpenAI-compatible LLM server propose
> L119:  **AI can be wrong, in both directions**: the model only suggests; loosening always needs a person, only tightenin

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-waf-mgr 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-10", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-28 15 → 2026-12-27 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `af4f15164012` · [字段定义](../../DATASET.md)*
