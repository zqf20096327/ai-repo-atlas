# yiqiu-go/yiqiu-go.github.io

⭐ 5 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/yiqiu-go/yiqiu-go.github.io) · [官网](https://yiqiu-go.github.io) · 个人维护 · 中文 README

**围棋爱好者：把 KataGo 胜率变化背后的棋理讲成白话**

Windows/macOS 桌面应用（Tauri 2）：加载棋谱或手动摆棋，由本机 KataGo v1.18.0（OpenCL）推演每一手，再用本地讲解模型把推演事实写成棋手能懂的解说；讲解不报坐标，落笔前先做事实校验。讲解模型可从 ModelScope/Hugging Face 下载并核对 SHA-256，加载前检查显存。支持网页版、命令行出报告与带讲解的 SGF、无头浏览器端到端测试；从源码运行需 Node ≥ 22.12，打包桌面版需 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KataGo 本机推演 + 本地讲解模型生成棋理说明
- 讲解先做事实提取与校验再输出
- 命令行模式生成报告和带讲解的 SGF
- three.js 写实棋盘场景与讲解卡片界面

## 适用场景

- 复盘时想知道哪一手下坏了、为什么
- 用本地模型离线生成带讲解的棋谱
- 在自己的电脑上跑围棋分析而不用调云端 API

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: 打开棋谱或者自己摆棋，KataGo 在你的电脑上推演每一手，本机的讲解模型再把推演出来的事实写成棋手听得懂的话。讲解不报坐标，只说棋理，写完先核对事实，再拿给你看。
> L41: |`src-tauri/`|桌面外壳（Tauri 2）：启动 KataGo 和 llama.cpp、读写文件、下载讲解模型并核对 SHA-256、加载前检查显存|

## 星数曲线

```mermaid
xychart-beta
    title "yiqiu-go/yiqiu-go.github.io 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-09 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4492b4ab40ab` · [字段定义](../../DATASET.md)*
