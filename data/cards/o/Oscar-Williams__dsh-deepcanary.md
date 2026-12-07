# Oscar-Williams/dsh-deepcanary

⭐ 182 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Oscar-Williams/dsh-deepcanary) · [官网](https://www.npmjs.com/package/dsh-deepcanary) · 个人维护 · 中文 README

**DeepSeek Harness 任务收件箱与本地/远程提醒插件**

以 DSH 第三方插件形式分发，监视 DeepSeek Harness 中运行的会话、子代理、用户提问与后台任务，将阻塞审批、失败与停滞按 C3/C2/C1/C0 四级确定性分类，通过原生工作区、侧边栏指示、本地通知呈现，并可按延迟将未处理告警以仅元数据的 webhook 升级到 Feishu/DingTalk/WeCom/Bark/ntfy 等通道，支持免打扰时段与每小时 C2 上限，不持久化或传输提示词与凭据。Windows Desktop 与 WebUI 双形态，WebUI 需 Node.js >=24.9.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四级确定性告警分类（C3 阻塞/C2 失败停滞/C1 活动/C0 健康）
- 原生 DSH 工作区集成：两栏面板、侧边栏状态点、快捷抽屉与键盘快捷键
- SSE 实时多标签同步与 ETag 回退
- 仅元数据 webhook 升级，可选 HMAC-SHA256 签名

## 适用场景

- 多会话并行跑 DSH 任务时不再手动轮询各标签页
- 离开电脑时通过飞书/钉钉/ntfy 等接收未处理的阻塞审批提醒
- 为后台长任务设置免打扰时段与失败告警上限

## 场景标签

 · 领域:开发工具/agent 运行监控

## 证据(README 行号)

> L3: **Native task inbox, real-time local notifications, and away-from-desk webhook alerts for DeepSeek Harness.**
> L18: DeepCanary monitors running sessions, subagents, user questions, and background jobs in DeepSeek Harness so you do 
> L36: |**Deterministic Triage**|Classifies every session signal into **C3** blocking waits, **C2** failures or stalls, **

## 星数曲线

```mermaid
xychart-beta
    title "Oscar-Williams/dsh-deepcanary 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-20", "2026-12-02", "2026-12-07"]
    y-axis "stars" 110 --> 189
    line [116, 131, 141, 154, 160, 169, 182, 183, 182, 182]
```

2026-11-08 116 → 2026-12-07 182（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6b153dbacec1` · [字段定义](../../DATASET.md)*
