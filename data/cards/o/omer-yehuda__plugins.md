# omer-yehuda/plugins

⭐ 3 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/omer-yehuda/plugins) · [官网](https://omer-yehuda.github.io/plugins/) · 个人维护

**为 Claude Code 提供经过测试的插件市场（多 agent 编排/视频生成）**

面向 Claude Code 用户的插件集合，以 marketplace 形式分发四个核心插件：army 以参谋长模式调度 18 个子代理单元并内置 trial/admit/exam 等 8 种演练；studio 生成讲解视频、有声卡通短片与短影片；video-creator 提供 14 种风格包的图像/视频生成流程；skill-installer 在安装技能前做扫描、固定 commit 与哈希审计。通过 /plugin install 命令安装，要求 Claude Code v2.1.275 以上；旧插件已迁移为 army/studio 命令，下一版将移除。MIT 许可，skill-installer 为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- army：18 个专职子代理单元、110 份按需加载手册，含 token 预算与安全门控
- studio：讲解/卡通/影片三种格式，Kokoro 语音与希伯来语 RTL 卡拉OK字幕
- video-creator：14 种风格包，可 mix/restyle 与自定义
- skill-installer：安装前扫描、pinned commit、skills.lock.json 哈希审计

## 适用场景

- 在 Claude Code 里用一条指令调度多 agent 完成研究、编码、法务审查等任务
- 从主题生成动态字幕讲解视频或配音卡通短片
- 给 Claude Code 安装第三方技能前做安全审计

## 场景标签

`多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A curated marketplace of tested plugins for Claude Code.**
> L17: Four plugins cover everything. Run this in Claude Code (v2.1.275 or later):
> L20: /plugin install army --marketplace omer-yehuda/plugins

## 星数曲线

```mermaid
xychart-beta
    title "omer-yehuda/plugins 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `c82770f39cce` · [字段定义](../../DATASET.md)*
