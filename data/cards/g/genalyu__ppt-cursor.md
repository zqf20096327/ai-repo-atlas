# genalyu/ppt-cursor

⭐ 31 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/genalyu/ppt-cursor) · [官网](https://genalyu.github.io/ppt-cursor/) · 个人维护 · 中文 README

**macOS 上 PowerPoint 的 AI 编辑助手：预览建议后采纳**

以伴生应用形式运行在 PowerPoint 旁：读取当前页文字与对象属性及最近内容状态，由配置的模型生成下一条编辑建议，以缩略图预览呈现，用户按 Tab 或点击采纳后写入，写入前重新核对当前页。支持文本与格式修改、原生图形与组合图形编辑、移动缩放旋转等几何操作，并可自动生成关键词搜索 Wikimedia Commons 公有领域/CC0 图片插入。需 macOS 13+、桌面版 PowerPoint、本机 Python 3 + Pillow 与 LibreOffice；应用尚未 Apple 公证，Intel Mac 需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 预览后采纳的编辑协作流程，写入前重新核对当前页
- 支持原生图形、组合图形修改与纯几何快速示意预览
- 模型自动生成关键词搜索 Commons 公有领域/CC0 配图
- API 密钥存 macOS 钥匙串，无应用分析埋点

## 适用场景

- 在 PowerPoint 中让 AI 针对当前页提出并执行文字或图形修改
- 自动为幻灯片搜索并插入可商用的公有领域配图
- 保持原有 PPTX 可编辑性的前提下让 AI 接续排版布局

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: **PPT Cursor 是住在 PowerPoint 旁边的开源 AI 编辑助手。** 你继续编辑熟悉的 PPTX，AI 根据当前页和最近改动提出下一步建议。先看预览，再按 Tab 或点击采纳；文字编辑时可用 ⌥⌘Return。
> L71: 2. 在「模型连接…」选择 Codex CLI、OpenAI 或阿里云百炼。API 密钥保存在 macOS 钥匙串；Codex CLI 需先登录。


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c09bccb0ca5a` · [字段定义](../../DATASET.md)*
