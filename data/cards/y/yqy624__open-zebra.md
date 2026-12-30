# yqy624/open-zebra

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/yqy624/open-zebra) · [官网](https://yqy624.github.io/open-zebra/) · 个人维护 · 中文 README

**给施工计划人员：从 .mpp/Excel 生成时标网络图与 CAD 图，MCP 接入 AI Agent**

纯 Rust 单二进制工程进度工具：读取 Microsoft Project .mpp（2003–2024）与含公式的 Excel .xlsx，毫秒级计算 CPM 关键路径，输出 9 列甘特图、JGJ/T 121 双代号时标网络图、同轴劳动力曲线、300-DPI PNG 与分层 AutoCAD .dxf；内置 MCP JSON-RPC 服务器，可被 Claude Code、Cursor 等 AI Agent 一句话调用；另提供离线 HTML5 工作台，支持拖拽编辑、前锋线、逻辑体检与倒排工期。AGPL-3.0 许可，闭源商业嵌入需联系作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制嵌入 CPM/ADM 求解器、.mpp/.xlsx 解析器与 DXF 写入器，零运行时依赖
- 输出国标 JGJ/T 121 双代号时标网络图与分层 AutoCAD .dxf
- MCP JSON-RPC 服务器，AI Agent 一句话调用
- 离线 HTML5 工作台：拖拽调整、前锋线纠偏、按完工日倒排

## 适用场景

- 把 MS Project 或 Excel 进度表转成 CAD 施工图纸
- 在会议室离线环境直接浏览器打开编辑与打印进度计划
- 用 AI Agent 通过对话生成并验证施工进度网络图
- 检查网络图逻辑缺陷（悬空节点、冗余搭接）并自动闭合

## 场景标签

 · 领域:土木工程/施工进度管理

## 证据(README 行号)

> L13: **No commercial Zebra Progress (¥3,000/yr + cloud login), no MS Project / Primavera P6, and no Python/Java/Chrome r
> L20:  - Compiles into one self-contained native binary (~8.6 MB) embedding the full CPM/ADM solver, `.mpp`/`.xlsx` parse
> L44: Clone https://github.com/yqy624/open-zebra , run ./install.sh to build and install the native Rust `open-zebra` bin


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `63b7367acba9` · [字段定义](../../DATASET.md)*
