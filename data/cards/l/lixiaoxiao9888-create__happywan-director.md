# lixiaoxiao9888-create/happywan-director

⭐ 43 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/lixiaoxiao9888-create/happywan-director) · 个人维护 · 中文 README

**面向阿里 HappyWan 的纯分镜与视频提示词导演 Agent Skill**

一个 Agent Skill 仓库，用途是把剧本或小说片段转换成 HappyWan 视频提示词：以表演引擎与 Blocking First 空间调度为工作框架，按锁定项（画幅、画风、素材挂载、戏份类型）走四步流程，从 8 份 reference 模块按需加载规则，最后跑 HW1~HW21 机检脚本至 0 FAIL。含 3 个 Python 脚本（模块路由切片、机检、包检查）与好/坏回归夹具。边界明确：不写剧本、不出图、不剪辑；受 HappyWan 原生规格限制（2–45s、24fps、20,000 字符、70 路引用）。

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

- 四步工作流：意图拆解 → Blocking First → 纯画面提示词 → HW1~HW21 机检至 0 FAIL
- 8 份 reference 模块按需加载，配 Python 路由切片脚本
- 70 路 @图N/@视频N/@音频N 引用槽与素材唯一职责绑定
- 坏稿必红（7 FAIL）/好稿必绿（21 PASS）的回归夹具

## 适用场景

- 把剧本或小说片段转成 HappyWan 电影级分镜提示词
- 为带 @图N/@视频N/@音频N 参考素材的项目写防穿帮提示词
- 对已有提示词稿跑 HW1~HW21 机检并修复穿帮问题

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L18: 一套面向 **阿里 HappyWan** 的工业级**纯分镜与视频提示词导演系统**（Agent Skill）。以电影级**表演引擎 × Blocking First 空间调度**为大脑，核心贯彻**「写给 AI 看的纯画面语言」
> L55: 1. **Step 1 · 导演意图与表演拆解** → 读 `director-decision.md`（戏眼、全员活人微反应、目标/阻碍/策略/节拍）
> L130: **Four-step workflow**: director intent & acting breakdown → Blocking First spatial topology → translate into visi

## 星数曲线

```mermaid
xychart-beta
    title "lixiaoxiao9888-create/happywan-director 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 44
    line [6, 9, 16, 30, 38, 41, 41]
```

2026-12-26 6 → 2027-01-02 41（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `975746bf0f79` · [字段定义](../../DATASET.md)*
