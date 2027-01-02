# bickov/slimsnap-schema

⭐ 17 · MIT · 推送 2026-11-07 · [GitHub](https://github.com/bickov/slimsnap-schema) · [官网](https://slimsnap.ai) · 个人维护

**面向 AI agent 的截图/录屏 JSON 规范（MIT）**

本仓库是 SlimSnap 截图与屏幕录制 JSON 格式的开放规范（JSON Schema draft 2020-12），MIT 许可。格式包含 frames（含滚动截屏分帧）、元素 bbox、结构化人工标注（intent + target_ref）、确定性元素 ID，v2.1 新增录制模式：逐屏 temporal frames、click/scroll 交互边、语音 caption 与 transcript。配套 Mac/Windows 桌面应用为闭源（slimsnap.ai，计划付费层），但任何人可读写、校验或自行实现该格式；仓库提供 schema 文件、示例与 Ajv 校验命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- screenshots、scroll captures、screen recordings 三种 capture 的统一 JSON Schema（2020-12）
- 元素与标注带全局唯一稳定 ID，agent 可用 target_ref 精确引用
- 坐标归一化 0..1，frames 划分保证长页面坐标一致
- 录制模式含 interactions、transcript 与 source: "voice" caption

## 适用场景

- 给不支持图片输入的终端 agent 传达 UI 截图内容
- 录制 bug 报告供 agent 按交互序列重放定位元素
- 实现自己的截图转 SlimSnap JSON 的生产工具

## 场景标签

 · 领域:AI agent 生态/数据格式规范

## 证据(README 行号)

> L9: This repository is the open, MIT-licensed **specification** of that JSON format. The desktop app that produces it is
> L38: The formal JSON Schema (draft 2020-12) lives at `schema/v2.1.json`. Use it to validate any SlimSnap export. `schema

## 星数曲线

```mermaid
xychart-beta
    title "bickov/slimsnap-schema 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `47fb9f220a2f` · [字段定义](../../DATASET.md)*
