# PerryLink/dsh-auto-review

⭐ 262 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户加第二模型审批复核插件**

面向 DeepSeek Harness 的社区审批插件：当工具调用越过沙箱边界并命中 ai 策略时，只读审查子代理（或本地 Phocinae 决策模型）读取工作区证据与脱敏参数，返回带理由的结构化 allow/deny 裁决。超时/崩溃按 fallbackPolicy 默认失败关闭，全链路写入会话日志可回放。通过 dsh plugin 安装，需宿主 >=0.3.0-rc.4、Node >=24.9.0，声明自身为建议性策略而非安全内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读审查子代理返回结构化裁决 {decision, reason, riskLevel}
- 失败关闭：超时/崩溃/畸形输出默认 rejected 收口
- 全链路审计事件可从会话日志完整回放
- 可选本地 Phocinae 后端无需 API key，支持 36 个配置键

## 适用场景

- 让第二模型复核 agent 的 bash/write 等越界操作
- 需要可审计的自动化审批决策链
- 不想每次手动确认低风险工具调用的开发者

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理（或本地 Phocinae 决策模型）读取证据并返回带理由的裁决，默认失败关闭。在 `>=0.3.0-rc.4` 宿主上开箱
> L92: 1. **官方接缝** —— 只认领解析为 `ai` 策略的请求，其余一律经 `next()` 委派，人类审批链永不短路。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 254 --> 263
    line [255, 256, 257, 259, 260, 261, 262, 262]
```

2026-11-24 255 → 2026-12-23 262（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c5230f1aa8d9` · [字段定义](../../DATASET.md)*
