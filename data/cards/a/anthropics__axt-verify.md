# anthropics/axt-verify

⭐ 12 · Go · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/anthropics/axt-verify) · 组织维护

**企业自验 Anthropic Access Transparency 日志与事件的合规校验工具**

面向加入 Anthropic Access Transparency 计划的组织，在其自有机器上验证 Anthropic 所服务的透明度日志：检查日志签名与仅追加属性，并逐一证明 Compliance API 返回的每条人员访问事件确实提交在日志中，篡改、回滚或分叉的历史会使运行失败。基于开放的 C2SP tlog-tiles 标准，公钥随版本内置，提供 run/checkpoint/events 子命令与 JSON 输出，适合放进 cron 定时执行并在非零退出时告警。不证明 feed 覆盖了日志中所有叶子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 验证日志签名、origin 与 append-only 一致性证明
- 逐条对 Access Transparency 事件做 inclusion proof
- 公钥随 release 内置，二进制无运行时依赖
- cron 定时 run + 退出码告警，--json 供 SIEM 消费

## 适用场景

- 定时校验 Anthropic 是否篡改或回滚组织的访问透明日志
- 合规审计中证明每条人员数据访问事件已提交进日志
- 对已有的 SIEM 导出事件文件做离线核验

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: `axt-verify` lets an organization enrolled in Anthropic **Access Transparency**
> L21: The log format is the open C2SP tlog-tiles
> L112: |`run`|The one to put in cron: verify the latest checkpoint, prove the log only appended since your last run, then

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/axt-verify 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-07 10 → 2026-12-24 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8f1b72a71d87` · [字段定义](../../DATASET.md)*
