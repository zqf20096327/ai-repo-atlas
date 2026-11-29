# mkultraware/accuretta

⭐ 90 · Python · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/mkultraware/accuretta) · [官网](https://www.sekura.se/accuretta) · 个人维护

**基于本地 GPU 模型的自主 agent 工作台与微型 IDE**

围绕本地 GGUF 模型构建的 agent 工作空间：自动读取模型文件与 GPU 信息，选择上下文长度、GPU offload 与 KV cache 配置；提供文件读写、语法检查、测试运行、Git 操作等编码工具，配合历史压缩与任务状态保存支持长时任务；对不可逆操作设置审批与硬停止规则。界面为静态 HTML/CSS/JS 加单个 Python bridge，数据全部留在本机，无托管账户。Windows 提供安装包，也可源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 元数据与 GPU 自动调优推理配置
- 长任务：历史压缩为笔记并保留结构化任务状态
- 不可逆操作需审批，禁用安全软件/外发密钥等硬停止
- 加载 MCP 服务器扩展工具，支持 Tailscale/SSH 远程操作

## 适用场景

- 在自己 GPU 上离线运行具备工具调用能力的本地 agent
- 让模型在选定工作区内编辑代码、跑测试并审查变更
- 在无云订阅的前提下完成长时自动化任务
- 在授权范围内开展带证据留痕的红队测试流程

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Accuretta is an agent workspace built around a local model on your own GPU. Most agents treat local models as an af
> L33: |Agent workspace|Reads and edits files, maps projects, finds symbols and references, checks syntax, runs tests, and

## 星数曲线

```mermaid
xychart-beta
    title "mkultraware/accuretta 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 76 --> 91
    line [77, 78, 79, 77, 83, 84, 85, 86, 89, 90, 90]
```

2026-10-27 77 → 2026-11-29 90（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `8da210547f0b` · [字段定义](../../DATASET.md)*
