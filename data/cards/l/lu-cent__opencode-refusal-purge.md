# lu-cent/opencode-refusal-purge

⭐ 8 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lu-cent/opencode-refusal-purge) · [官网](https://opencode.im/plugin/opencode-refusal-purge) · 个人维护 · 中文 README

**OpenCode V2 插件：清洗拒绝话术并注入工作契约**

运行于 OpenCode V2 插件 API 的插件：按行/句过滤宿主 system 中的拒绝与自我设限话术，把 rules.md 工作契约注入 system（front/back/both 位置、65536 字节上限），拒答命中时按 RETRY_NUDGE→FRAME_NUDGE→DECOMPOSE_NUDGE 三段升级链自动续跑，支持分模型 preset（按 provider/model 通配匹配）与 variant 强制切换；并把 permission.evaluate 中的 ask 放宽为 allow（.env 例外由工具 guard 阻断）。不改宿主文件，删除目录即卸载；默认仅对 build agent 生效，JSONL 审计可观测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拒绝话术行级/句级清洗与可编辑工作契约注入（幂等锚、热重载）
- 拒答自动续跑：3 段升级链 + provider finish 信号 + 可选一次性模型回退
- 分模型 presets：按 provider/model 通配选择 rules/boost 文件与 variant
- 权限放行仅 ask→allow，默认保留 .env 询问并以工具 guard 阻断受保护路径

## 适用场景

- 让本地/授权环境中的编码 agent 减少中途拒答中断
- 为不同 provider/model 配置不同的注入规则与强化段
- 审计记录清洗、注入、续跑与权限事件以便复查

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: dsh-purge 思路的 **OpenCode V2 原生插件**：清洗宿主 system 里的拒绝/自我设限话术，置顶注入可编辑的工作契约，命中拒答自动续跑，只把 `ask` 审批放宽为 `allow`。**不改宿主文件**，
> L44: - OpenCode V2 插件 API（本机实测：`opencode --version` 2.6.1，后台服务/插件运行时 `ctx.app.version` 2.6.7；按 `@opencode/plugin` 2.6.1 

## 星数曲线

```mermaid
xychart-beta
    title "lu-cent/opencode-refusal-purge 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 6, 7, 9, 8, 8]
```

2026-12-26 4 → 2027-01-02 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7e4269865c20` · [字段定义](../../DATASET.md)*
