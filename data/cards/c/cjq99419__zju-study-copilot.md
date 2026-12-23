# cjq99419/zju-study-copilot

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/cjq99419/zju-study-copilot) · 个人维护 · 中文 README

**浙大研究生的本地学习工作台：课表、智云 PPT×ASR、课程资料**

面向浙大研究生的本地 Web 应用（Node.js ≥22，零 npm 依赖，npm start 运行）：通过统一身份认证登录研究生教务拉取课表与教学周历，自动绑定智云课堂采集每讲 PPT 截图与 ASR 转写并逐页对齐；支持本地拖拽上传课件/字幕/录音、逐页批注、DDL 管理、⌘K 全文检索与 Markdown/Obsidian/.ics 导出。数据保存在本机 SQLite（FTS5 索引）与 AES-256-GCM 加密文件。模型配置为可选：高级课表校准与 AI 助教问答需自行配置 OpenAI 兼容或 Anthropic 接口，未配置时核心功能完全可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 智云课堂 PPT 截图与带时间戳 ASR 转写逐页对齐、回放定位
- 零 npm 依赖本地运行，数据存于本机 SQLite 与加密文件
- 未配模型时课表快速模式、批注与 ⌘K 全库检索完全可用
- 支持 .ics 日历、Markdown 与 Obsidian 导出

## 适用场景

- 集中管理课表、作业 DDL 与课程资料
- 按页对照课堂 PPT 与转写复习并做批注
- 把课程笔记导出到 Obsidian 知识库
- 不配置外部模型，离线检索课堂内容

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: **本地优先的浙大研究生学习工作台：课表、智云课堂 PPT × ASR、课程资料，只跑在你自己的电脑上。**
> L46: **全库检索 & 可选 AI 溯源助教**
> L87: - 高级模式需要模型；不配置模型时快速模式完全可用。

## 星数曲线

```mermaid
xychart-beta
    title "cjq99419/zju-study-copilot 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f6a1231b3f6f` · [字段定义](../../DATASET.md)*
