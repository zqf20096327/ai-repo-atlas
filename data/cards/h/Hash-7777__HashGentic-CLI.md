# Hash-7777/HashGentic-CLI

⭐ 20 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Hash-7777/HashGentic-CLI) · [官网](https://hashcortx.com) · 个人维护

**Rust 终端编码 agent：本地/云模型审查补丁并跑测试**

以单个编译可执行文件形式提供的终端 coding agent：在项目中按清单规划任务、生成补丁并请求确认，可启用编辑后自动运行项目测试并回读结果；支持 /model 切换本地或云模型、/project 授予文件访问、/tracker 保存计划。附带动图合成（Chromium 导出 GIF/PNG，FFmpeg 编码）、离线配音（四种语言的内置语音引擎，输出 WAV）与文档/表格/图片检查等终端工具。项目命令依赖各系统沙箱机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手动模式先展示 diff 再接受编辑，可自动运行项目测试并 /undo
- 本地或云模型可切换，云模型会收到共享上下文
- 本地画布合成动图，经 Chromium 导出、FFmpeg 编码
- 内置离线语音引擎支持四种语言与 delivery cues，无需模型或账号

## 适用场景

- 在终端里让 agent 复现 bug、生成补丁并运行测试验证
- 离线环境下用本地模型处理代码任务
- 为发布生成短视频/动图与配乐旁白
- 用 /tracker 跟踪多步项目计划与文件访问记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Review the patch and run your tests in one terminal. Choose a local model or a cloud provider.**
> L53: Run `hashgentic` for chat or `hashgentic -C .` in a project folder. Choose a model with `/model`. A cloud provider 
> L76: For longer jobs, follow the checklist above the prompt. The agent adjusts its tools and planning guidance to the ta

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashGentic-CLI 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 5 --> 21
    line [6, 7, 9, 17, 20, 20]
```

2026-12-17 6 → 2026-12-25 20（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c94bfb9ae20b` · [字段定义](../../DATASET.md)*
