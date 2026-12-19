# tomasz-tomczyk/crit

⭐ 1,426 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tomasz-tomczyk/crit) · [官网](https://crit.md) · 个人维护

**在浏览器里评审 AI 编码 agent 计划、diff 与运行应用的本地工具**

Crit 是一个本地优先的评审工具：将 agent 产出的计划文档渲染为可逐行评论的页面、将 git 变更显示为语法高亮 diff、通过代理为运行中的开发服务器叠加评论层。全部功能由单一二进制本地运行，评论写入评审文件供 agent 读取。支持 Brew/Go/Nix/Arch/Windows 等安装方式，通过插件或斜杠命令与各类编码 agent 集成，另有 story mode 分章解读大改动、分享评审获取他人反馈等机制。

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

- 四类输出各有专用评审 UI：markdown 计划、git diff、运行中应用代理、静态 HTML/Excalidraw
- 单一二进制本地运行，评论文件存于本地状态目录
- story mode 以 LLM 生成分章概览解读大型分支/PR 变更
- 分享评审生成公开 URL，支持等待远端评审者响应后回传给 agent

## 适用场景

- 在 agent 修改代码后逐行留评论让其返工
- 评审 agent 写出的实施计划并附行级意见
- 代理运行中的 dev server 对页面元素直接评论
- 分享评审链接请同事在浏览器中给出反馈

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Review your coding agent's plans, diffs and running apps in the browser. Click a line, leave a comment, and the agen
> L24: Everything runs locally from a single binary.
> L67: Crit also works with Cursor, GitHub Copilot, OpenCode, OMO, omp, Codex, Gemini, Qwen, Hermes, Windsurf, Cline, Grok

## 星数曲线

```mermaid
xychart-beta
    title "tomasz-tomczyk/crit 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1335 --> 1432
    line [1343, 1346, 1349, 1351, 1354, 1360, 1362, 1366, 1365, 1367, 1374, 1380, 1386, 1385, 1386, 1391, 1398, 1401, 1405, 1407, 1410, 1413, 1415, 1420, 1424]
```

2026-11-20 1,343 → 2026-12-19 1,424（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `75e2570a6b85` · [字段定义](../../DATASET.md)*
