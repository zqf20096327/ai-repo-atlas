# lhz56/bento

⭐ 206 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/lhz56/bento) · [官网](https://takeitapart.app) · 个人维护

**Mac 应用：粘贴 GitHub 仓库，用已有 AI 订阅生成可运行课程**

开源免费 Mac 应用（Electron），面向想理解真实软件如何构建的学习者：输入问题或粘贴 GitHub 仓库链接，调用本机已登录的 AI CLI（Claude/ChatGPT/Gemini/Copilot）生成课程文本，在本地沙箱中运行代码并逐行解释；将拆解的仓库生成整体蓝图图、热点分析、按功能分类的文件索引与学习路径。要求 macOS 13+，无需 API key 或账号，应用内无遥测。浏览器版仅运行预置课程，需要 AI 的部分在 Mac 应用内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 问题自动生成可运行课程，代码在本地 WebAssembly CPython 沙箱执行
- 粘贴 GitHub 链接生成仓库蓝图、热点、文件分类与 7 条学习路径
- 驱动本机已登录的 Claude/ChatGPT/Gemini/Copilot CLI，关闭其工具仅输出文本
- 34 个从十项扩展到十亿规模的面试题现场跑排序竞赛

## 适用场景

- 想逐行理解 Uber/Discord 等真实工程实现时生成可运行课程
- 拆解任意 GitHub 仓库查看整体结构与请求流转
- 准备算法面试，观察数据规模扩大时的性能变化

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L43:  How it works: you ask, the AI already signed in on your Mac writes a lesson, Bento runs it in a sandbox. All on yo
> L67: Any one is enough. Bento drives the official tool already signed in on your Mac, with its tools switched off, so th

## 星数曲线

```mermaid
xychart-beta
    title "lhz56/bento 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 0 --> 225
    line [7, 11, 15, 17, 19, 23, 26, 28, 206]
```

2026-11-29 7 → 2026-12-09 206（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6404cc55d5a6` · [字段定义](../../DATASET.md)*
