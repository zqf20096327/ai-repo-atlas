# ccairs/AS_ExtP

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ccairs/AS_ExtP) · 个人维护 · 中文 README

**把 LLM Agent 与 ComfyUI 生成接入 After Effects 的 CEP 扩展平台**

面向 After Effects 的多模块 CEP 扩展，含两个原生 AE 插件（GLSL 效果宿主与 Hotbox 热盒）。核心 Agent 模块用自然语言驱动 AE 自动化工具（建合成、加图层、打关键帧、渲染），可生成并校验 ExtendScript 脚本与 GLSL 效果；另含 ComfyUI 图像/视频生成、素材库、MCP 服务器双向接入、Skill、记忆与模型管理。Agent 工具集可作 MCP Server 供 Claude Code/Cursor 等外部客户端操作 AE。限制：面向 Windows 部署路径，需 AE 运行；外部授权默认关闭，高危操作按权限档位确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 模块自然语言驱动 AE 自动化，支持五种模式与四 Agent 团队协作
- 外接模式把 42 个工具以 MCP Server 形式供外部 Agent 调用
- 内置 13 套 ComfyUI 工作流并可检索 600+ 官方模板，结果直接导入 AE
- 原生 GLSL 效果宿主支持热重载与相机/灯光 uniform 联动

## 适用场景

- 用中文描述需求让 AI 自动完成 AE 合成、动画与渲染
- 在 Claude Code / Cursor 里远程操作 AE 建合成
- 通过 ComfyUI 生成图像视频并直接导入 AE 工程
- 管理 AE 素材、预设与工程文件

## 场景标签

`工作流自动化` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: > 一个把 AI 接入 After Effects 的多模块扩展平台（CEP）。
> L9: AS_ExtP 是面向 After Effects 的 AI 扩展平台——一个 CEP 面板加两个原生 AE 插件（GLSL 效果宿主与 AE 热盒）。面板由多个模块构成：**Agent**（基于大语言模型的对话式操作）、**Com
> L74: - **大肥鱼桌宠**：可启用 AI 桌面宠物（鲸鱼拟人角色，AI 生成），包含空闲漫步、点击弹跳、拖拽跟随、打瞌睡、说梦话等行为，支持对话、定时播报、主动回复与网页搜索

## 星数曲线

```mermaid
xychart-beta
    title "ccairs/AS_ExtP 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `dc02449e9acb` · [字段定义](../../DATASET.md)*
