# shepsci/kaggle-skill

⭐ 115 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/shepsci/kaggle-skill) · [官网](https://github.com/shepsci/kaggle-skill) · 个人维护

**给 AI 编码 agent 接入 Kaggle 的技能插件：查赛况、管提交**

一个名为 kaggle 的非官方 SKILL.md 技能与插件，供加载技能包的编码 agent 调用：查询竞赛信息与方案 writeup、下载数据集与模型、检查提交文件、确认后提交、推送与运行 notebook、发布数据集/模型、收集 badge。公开内容读取无需凭据；账户操作需 Kaggle 凭据并依赖 pip 安装的 kaggle 与 kagglehub。所有写操作默认先 dry run，需 --yes 才执行；支持只读与隐藏账户的环境变量开关；本地记录提交历史，含可选遥测面板原型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖竞赛查询、数据下载、提交检查、notebook 推送与 badge 收集
- 写操作默认 dry run，需 --yes 确认；KAGGLE_SKILL_READ_ONLY=1 可全部拒绝写入
- 公开读取无需凭据，公开数据下载上限 20 GB 例外需确认
- 通过 Claude Code 插件市场、Codex、skills.sh、OpenClaw 或手动克隆安装

## 适用场景

- 让编码 agent 回答 Kaggle 竞赛的截止日期、奖金与评测指标
- 在提交前让 agent 检查提交文件格式并 dry run 预览
- 下载竞赛数据集与 top 方案 writeup 做研究
- 跟踪自己的排名、剩余提交次数与 GPU 配额

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: Ask your coding agent about a Kaggle competition and get a short, sourced
> L12: An independent, unofficial skill and plugin named `kaggle`, for Claude Code,
> L97: |The skill|`SKILL.md` and Python commands under `skills/kaggle/`|The Kaggle credential on your machine|

## 星数曲线

```mermaid
xychart-beta
    title "shepsci/kaggle-skill 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 111 --> 118
    line [112, 113, 114, 115, 116, 115, 116, 117, 116, 115, 115]
```

2026-11-14 112 → 2026-12-13 115（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `4217096b68aa` · [字段定义](../../DATASET.md)*
