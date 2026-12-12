# LeistDev/arena-model-hunter

⭐ 4 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/LeistDev/arena-model-hunter) · 个人维护 · 中文 README

**批量开启 arena.ai 会话并指纹识别所答模型的自动化工具**

基于 Playwright Chromium 的终端工具：用户登录 arena.ai 后，批量开启 N 个 agent 会话，向每个会话重放三个指纹采样提示词，将回复粘贴到指纹识别站点，读取识别出的模型与置信度，并以「模型名 置信度」重命名会话标题。支持单线程/多线程两种模式、100 个会话上限（可关闭）、三种界面语言。需要 arena.ai 账号，每个会话占用两个浏览器标签页；README 自述此类自动化使用可能违反 arena.ai 服务条款。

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

- 每个会话重放 3 个指纹采样，读取第三方指纹站点给出的模型与置信度
- 以「模型名 置信度」自动重命名 arena.ai 会话标题
- 单线程/多线程两种运行模式，支持过夜批量运行
- 界面支持英语/俄语/中文切换，无需重启

## 适用场景

- 批量开 arena.ai 会话，找到运行特定模型的那个会话
- 夜间批量运行，早上从重命名后的会话列表中挑选所需模型
- 了解 arena.ai 在 agent 模式下实际分派了哪些模型

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Model hunter for arena.ai: run a batch of agent chats, fingerprint every answer to find out which model replied, a
> L28: This tool turns that lottery into a search. It opens a batch of agent chats, replays the three fingerprint samples 
> L34: - **Sign in once, stay signed in.** A real (headed) Chromium window opens; you log in to arena.ai as usual. The app

## 星数曲线

```mermaid
xychart-beta
    title "LeistDev/arena-model-hunter 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-09 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8d6d8c62c7da` · [字段定义](../../DATASET.md)*
