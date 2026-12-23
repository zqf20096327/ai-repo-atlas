# Akas333/TYSA

⭐ 21 · TypeScript · AGPL-3.0 · 推送 2026-11-04 · [GitHub](https://github.com/Akas333/TYSA) · [官网](https://akas333.github.io/TYSA/) · 个人维护

**面向学习者的自适应教学桌面应用：定位理解断点再教学**

基于 Meta Muse 模型的 Electron 桌面学习应用，按测量→规划→教学→练习四步循环运行：先探测学习者已理解与未理解的边界，生成可见的知识依赖图并经确认后逐步教学，依据回答动态调整计划。所学内容以声明与推理链存入本地知识图谱供后续课程与练习复用，支持从 PDF、图片、笔记导入自建课程。数据以明文文件本地存储，支持加密导出导入；BYOK 模式无账号无订阅。应用尚未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 测量→规划→教学→练习的教学循环，规划图需学习者确认
- 本地知识图谱存储声明与推理链，跨会话延续
- 支持 Ollama 本地模型完全离线运行，无需 API key
- 内置语音听写（Muse Voice Transcribe）实时转写

## 适用场景

- 让 AI 先摸底我的理解水平再定制课程路径
- 把自己的 PDF/笔记做成章节化课程逐步学习
- 离线环境下用本地模型进行无 key 学习

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L28: Most AI learning tools just explain. TYSA is an engineered learning harness: it first measures what *you* already u
> L55: Open the `.dmg` and drag **TYSA** into **Applications** (Mac), or run the `.exe` (Windows). On Linux, make the AppI
> L92: |**Muse Spark**|The teaching agent: measures understanding, plans, teaches, runs practice|Working|

## 星数曲线

```mermaid
xychart-beta
    title "Akas333/TYSA 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cd692b3130f1` · [字段定义](../../DATASET.md)*
