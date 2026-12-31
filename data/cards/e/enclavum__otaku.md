# enclavum/otaku

⭐ 198 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/enclavum/otaku) · [官网](https://play.otaku.sh) · 组织维护

**本地运行的 LLM 角色扮演前端：连接本地后端与云端供应商**

开源角色扮演应用，提供 Web（为移动端优化）与终端两套界面，故事与功能在两者间共享。核心机制包括短期/长期记忆系统（按场景生成两级与角色视角摘要）、上下文管理（中间消息以摘要替换并显示各段 token 占用）、四个后台 agent（supervisor 状态追踪、illustrator 插图、extractor 摘要抽取、warm-up KV 缓存预热）。浏览器版可免安装运行，数据存本地 SQLite 并支持静态加密。Docker 版不支持终端界面，Safari 浏览器版无法连接本地后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web 与终端双界面，故事数据互通可随时切换
- supervisor/illustrator/extractor/warm-up 四个后台 agent，含 KV 缓存预热
- 两级摘要记忆与按 token 分段的上下文管理
- 本地 SQLite 存储、每日快照备份与可选静态加密

## 适用场景

- 在本地模型上玩文字角色扮演，数据不出设备
- 长篇互动小说创作，自动生成场景摘要与角色记忆
- 为场景生成插图并支持 /draw 自定义作画
- 把已玩过的故事以书页视图重读

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L10: Otaku is a free open source LLM frontend for roleplay. It runs on your machine and connects to
> L109: You can use otaku without installing anything. Open https://play.otaku.sh:
> L122: **Memory system** — otaku has *short-term* and *long-term* memories. Short-term memory is updated

## 星数曲线

```mermaid
xychart-beta
    title "enclavum/otaku 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 167 --> 200
    line [169, 170, 171, 172, 174, 175, 176, 178, 179, 182, 185, 187, 190, 192, 193, 194, 195, 196, 198, 198]
```

2026-12-02 169 → 2026-12-31 198（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1369a21a4d11` · [字段定义](../../DATASET.md)*
