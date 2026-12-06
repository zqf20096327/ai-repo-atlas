# Luo-root/personal-profile-skill

⭐ 3 · Python · MIT · 推送 2026-10-22 · [GitHub](https://github.com/Luo-root/personal-profile-skill) · [官网](https://github.com/Luo-root/personal-profile-skill) · 个人维护 · 中文 README

**给 AI Agent 用的可迁移个人画像 skill 模板**

一份个人画像 skill 模板：Agent 通过读取 SKILL.md 与 onboarding.md 采集用户身份、沟通偏好、授权边界、环境摘要等信息，生成分阶段落盘的画像文件；凭据不写入画像，只记录存放位置（指向 Bitwarden、系统钥匙串等）。画像以 untracked 文件存放于 skill 目录，git 更新模板时不触碰；提供索引式按需加载、脚本化写入通道（propose/apply/decline）、密钥误贴检查与哈希基线审计。支持 magpie 与 MiniMax Code 宿主安装，其他宿主按各自 skill 方式装载。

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

- 分三类信息管理：可读/默认不读/永不入文件，凭据只记接线图不写密钥
- 索引驱动加载：先读 _index.md，按任务展开所需画像
- 写入走单通道脚本，带审批记录与绕过改动审计（退出码契约）
- 画像 untracked 存放，git pull 更新模板不影响个人数据

## 适用场景

- 更换 Agent 或设备时让新 Agent 快速了解你的偏好与环境
- 让 Agent 记住称呼、回答长度等沟通偏好而不重复解释
- 在 Agent 可读画像的同时保持密码与密钥不在上下文中

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Agent 的能力可以迁移——网关配置、MCP、技能都能同步。但**你这个人**带不走。新装一个 Agent，它不知道该怎么称呼你、喜欢多长的回答、哪些事必须先问你、你的仓库和服务器在哪。
> L73: 2. **让 Agent 采集**：对新 Agent 说「读 `SKILL.md` 和 `onboarding.md`，帮我建个人画像」。阶段 1 只问 5 个问题，**每阶段问完就落盘**，中途停下也不丢。

## 星数曲线

```mermaid
xychart-beta
    title "Luo-root/personal-profile-skill 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `10afe9b6cd2a` · [字段定义](../../DATASET.md)*
