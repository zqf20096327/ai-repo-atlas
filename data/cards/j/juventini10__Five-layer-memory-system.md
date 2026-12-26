# juventini10/Five-layer-memory-system

⭐ 29 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/juventini10/Five-layer-memory-system) · [官网](https://github.com/juventini10/Five-layer-memory-system) · 个人维护 · 中文 README

**为13端AI客户端安装五层个人记忆与Skill体系**

通过Markdown系统文件、事件钩子与Skill向13个AI客户端（WorkBuddy、Qoder、Trae CN、豆包办公、千问办公等）注入五层记忆结构（核心/认知/行为/情境/潜意识）。用户答33道题后由AI生成记忆文件、全彩HTML洞察报告与11个联动的Skill（日志、对话、复盘、知识包等），并配有TSL自检脚本与per-end能力矩阵。安装通过将包交给AI读取INSTALL.md自动执行，版本以Releases为准。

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

- 33道题生成L1-L5五层记忆结构与HTML洞察报告
- 13端per-end交付物：系统文件、规则文件、事件钩子（40个钩子/18个插件/11个Skill等）
- 11个Skill间数据联动，含人格注入、路由、守卫插件
- TSL验证树自检：唯一生产者tsl_emit.py，sha256校验与verify.sh入口

## 适用场景

- 让WorkBuddy/豆包/千问等AI工具记住我长期的价值取向与工作节奏
- 用每日伙伴/晚复盘Skill持续管理我的规划与成长记录
- 给AI客户端装一套带钩子的上下文与知识管理规则

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L6: > 适配 **13 端**（包内 13 个 `capability.yaml`；TeleAgent 为规划占位，不计入支持数）——WorkBuddy / Qoder CN / Qoder Desktop / Trae CN / Mi
> L46: 不是"喂一堆资料"，是让你答33道精心设计的题——关于你的取舍、你的盲点、你的行为模式。你手上的 AI（按 Step -0.5 判定的端能力装载）根据你的真实回答，自动建立起五层记忆结构：
> L113: 1. 把整个安装包放到你的电脑上——随便哪个目录都行

## 星数曲线

```mermaid
xychart-beta
    title "juventini10/Five-layer-memory-system 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 30
    line [24, 25, 26, 27, 28, 29]
```

2026-11-27 24 → 2026-12-26 29（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6c0e685659bf` · [字段定义](../../DATASET.md)*
