# NeelM0906/Mference

⭐ 130 · Swift · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/NeelM0906/Mference) · [官网](https://neelm0906.github.io/Mference/) · 个人维护

**Mac 本地隐私 AI 应用：与文件对话、检索、邮件、日历、笔记**

面向 Apple Silicon Mac 的本地 AI 应用：在设备上运行多个模型（快速 4B、深度 27B、从 SSD 流式读取专家权重的 MoE 大模型），提供与文件对话、按内容检索文件、图像扫描、经内置 SearXNG 的联网搜索（带编号来源）、日历与待办同步、笔记与会议转写、邮件草稿等功能。数据保留在本地，离线模式可关闭联网与模型下载。提供签名公证的 dmg 下载、终端一键安装脚本及源码构建路径；自研 Swift+Metal 引擎，另内置 llama.cpp 后端与 OpenAI 兼容本地服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 全部模型在 Mac 本地运行，自研 Swift + Metal 推理引擎
- MoE 大模型仅常驻共享权重、逐 token 从 SSD 读取专家权重
- 文件内容检索：词匹配即时显示、语义匹配跟随，索引与小模型留在本地
- 内置 SearXNG 元搜索引擎，联网回答附编号来源；离线模式一并关闭

## 适用场景

- 在本地与租约、报价单、笔记等文件问答并给出出处文件
- 按内容描述在 Mac 上检索文件、图片、音视频
- 离线环境下完成会议转写、邮件草拟、行程规划
- 作为开发者使用其 OpenAI 兼容本地服务器或引擎 API

## 场景标签

`AI 助手` `知识库管理` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L6:  Run several models and pick the right one for the job. Chat with your files,
> L24: - **Runs several models, all on your Mac.** Quick ones for everyday replies,
> L159: The app runs on `MferenceEngine`, which serves every model through one API

## 星数曲线

```mermaid
xychart-beta
    title "NeelM0906/Mference 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 129 --> 131
    line [130, 130]
```

2026-12-05 130 → 2026-12-06 130（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f58dab38367e` · [字段定义](../../DATASET.md)*
