# juventini10/Five-layer-memory-system

⭐ 29 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/juventini10/Five-layer-memory-system) · [官网](https://github.com/juventini10/Five-layer-memory-system) · 个人维护 · 中文 README

**给 13 个 AI 工具装上个人五层记忆系统的答题式安装包**

通过回答 33 道设计题，在用户的 AI 工具（WorkBuddy、Qoder、Trae、豆包办公、千问办公等 13 端）中建立五层个人记忆结构（核心/认知/行为/情境/潜意识层），按不同更新频率维护。安装以 Releases 发布包为单位，装包前需 sha256 或 verify.sh 校验；逐端能力差异记录在 13 个 capability.yaml 中。附带 11 个数据联动的 Skill（日志、深度对话、晨规划复盘等）及数字分身（童灵）机制，MIT 协议。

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

- 33 道题生成五层记忆结构，按年/季/月/触发式分级更新
- 适配 13 端，按端能力自动分流安装（规则文件+事件钩子）
- 11 个 Skill 数据联动，如素裁生成知识包、年轮生成全年账本
- TSL 验证树脚本 tsl_emit.py 做机械自检

## 适用场景

- 让 AI 工具记住我的价值观、工作节奏与当前卡点
- 给豆包办公/千问办公等客户端配置个人记忆与规则
- 用每日伙伴做晨规划、记账与晚复盘

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: > 适配 **13 端**（包内 13 个 `capability.yaml`；TeleAgent 为规划占位，不计入支持数）——WorkBuddy / Qoder CN / Qoder Desktop / Trae CN / Mi
> L46: 不是"喂一堆资料"，是让你答33道精心设计的题——关于你的取舍、你的盲点、你的行为模式。你手上的 AI（按 Step -0.5 判定的端能力装载）根据你的真实回答，自动建立起五层记忆结构：
> L114: 2. 打开 WorkBuddy，说：**"读取这个安装包，执行安装"**

## 星数曲线

```mermaid
xychart-beta
    title "juventini10/Five-layer-memory-system 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 23 --> 30
    line [24, 25, 26, 27, 28, 29, 29]
```

2026-11-28 24 → 2026-12-27 29（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `642bcb41179c` · [字段定义](../../DATASET.md)*
