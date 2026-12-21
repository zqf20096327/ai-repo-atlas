# luiscleto/opsimath

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/luiscleto/opsimath) · 个人维护

**多角色 AI agent 自学工具：教务规划、导师授课、考官检验**

以 Rust 编写的本地自学工具，把 AI agent 拆成三个角色：dean 通过对话起草课程与实验、tutor 授课并做前置知识修补、examiner 在独立会话中检验掌握情况。课程图、笔记与 append-only 证据日志以纯文件保存在本地，课程状态按固定规则计算，agent 不能直接改动进度。运行依赖用户自己的 agent CLI 订阅（Claude Code、Codex 等），无自身遥测或网络调用，暂无安装包需从源码构建，Windows 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- dean/tutor/examiner 三角色分工，考官用独立会话与模型保持评分独立
- 课程数据以纯文件存盘，进度按固定规则计算，agent 无权直接改进度
- 支持 Claude Code、Codex、Gemini CLI、pi、OpenCode、Cursor Agent 六种 agent CLI，可按角色指定模型
- 本地运行，无遥测，AI 调用走用户自己的 CLI 订阅

## 适用场景

- 自定目标后让 AI 规划整套课程并逐课教学
- 通过独立考官检验并确认每部分掌握情况
- 中断多日后继续学习而不积累复习欠账

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L7: It splits your AI agent into separate roles: **the dean** plans your curriculum
> L76: Works with Claude Code (`claude`), Codex (`codex`), Gemini CLI (`gemini`), pi

## 星数曲线

```mermaid
xychart-beta
    title "luiscleto/opsimath 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `30b00430c4b0` · [字段定义](../../DATASET.md)*
