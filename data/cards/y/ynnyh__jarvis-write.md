# ynnyh/jarvis-write

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ynnyh/jarvis-write) · [官网](https://ynnyh.github.io/jarvis-write/) · 个人维护 · 中文 README

**面向长篇小说作者的本地优先 AI 写作控制层，防吃书与去 AI 味**

基于 FastAPI + React + Tauri 的长篇小说写作系统：生成文字交由外部大模型，本项目提供时序故事圣经、伏笔四态调度、大纲级联更新、FTS5 混合检索与 3 层记忆等一致性机制，以及段落级去 AI 味门禁与 6 维风格蒸馏。支持 Windows 安装包、Docker 自部署、Android/PWA 客户端与源码运行；数据存本地 SQLite，自动热备。用户自配 API Key（DeepSeek/Claude/OpenAI/Gemini 或兼容中转），官方 DeepSeek 50 章压测成本约 ¥2–5，全站启用 Prompt Caching。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索 + 3 层自适应记忆 + POV 防剧透红线，长篇一致性控制
- 段落级去 AI 味：9 类套话规则 + 零 LLM 机械保真守卫 + 6 维风格蒸馏
- 大纲级联更新：改动分级、下游影响分析、版本化可回退
- 小说转漫剧链路：爆点体检、资产锁脸、多供应商出片、剪映草稿 ZIP

## 适用场景

- 连载长篇网文时防止人设崩坏与伏笔丢失
- 对 AI 生成正文做定点去味并锁死人名数字
- 将已有 TXT/DOCX 小说导入翻新或开续集
- 把小说或原创剧本转成竖屏漫剧/短视频

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L20: **藏山（jarvis-write）不是又一个套壳聊天生成器**——生成文字的活交给大模型，本项目做的是包在大模型外面的**本地优先控制层**：时序故事圣经管事实、伏笔调度管回收、大纲级联管改动、去 AI 味门禁管文风——**模型
> L49: |支持 DeepSeek / Claude / Gemini / OpenAI 兼容中转站，全站自动开启 **Prompt Caching** 省 50%–75% 输入费用；也可先点首页「免 Key 看示范书」逛完再配。|输入一句
> L138: ### 方式一：Windows 桌面版（最简单 · 开箱即用）

## 星数曲线

```mermaid
xychart-beta
    title "ynnyh/jarvis-write 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-20", "2026-12-21", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [16, 15, 16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0b243f5d21ee` · [字段定义](../../DATASET.md)*
