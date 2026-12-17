# magicapple123/ResumeForge

⭐ 476 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/magicapple123/ResumeForge) · [官网](https://magicapple123.github.io/ResumeForge-official/) · 个人维护 · 中文 README

**求职者用的本地简历工作台：排版可控并阻断简历编造**

面向求职者的本地优先简历工作台，覆盖从职位筛选到面试复盘的流程：JD 解析与匹配分析、13 区块的 Profile 素材库与 Plan 管理、细粒度排版与 A4 精确预览、多格式导出、网申表单填充、模拟面试与投递记录。关键机制是事实台账：生成内容与 Profile 库逐条比对，不一致触发防编造警告，含【待补】标记时阻止导出。无账号，数据留在本机；Windows/macOS 提供安装包或启动脚本，另提供只读在线演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实台账逐条比对生成内容与 Profile 库，含待补标记时阻止导出
- 细粒度排版控制，A4 精确预览即导出 PDF 本身
- 无账号、本地优先，简历照片不发送给模型
- 扫描件 OCR 可选 DeepSeek/Vision 引擎，文本 PDF 走本地 pypdf

## 适用场景

- 根据多个 JD 生成并管理投递到不同公司的简历版本
- 追踪职位、投递进度与面试复盘
- 担心生成式模型在简历中编造经历时做事实校验
- 填写网申表单时自动识别并填充已有资料

## 场景标签

 · 领域:求职/办公效率工具

## 证据(README 行号)

> L14: **A local-first AI resume workbench: no account, no sign-in, and all data stays on your machine.**
> L56: A second problem matters more: **generative models polish wording and also fabricate.** The greatest risk in a resu

## 星数曲线

```mermaid
xychart-beta
    title "magicapple123/ResumeForge 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 418 --> 480
    line [423, 428, 433, 435, 439, 442, 445, 452, 457, 459, 462, 465, 466, 467, 468, 471, 472, 473, 474, 475]
```

2026-11-18 423 → 2026-12-17 475（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8f913d5e4deb` · [字段定义](../../DATASET.md)*
