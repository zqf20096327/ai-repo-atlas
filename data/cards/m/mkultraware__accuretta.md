# mkultraware/accuretta

⭐ 103 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/mkultraware/accuretta) · [官网](https://www.sekura.se/accuretta) · 个人维护

**基于本地 GPU 模型的零信任 AI 代理工作台与微型 IDE**

围绕本地 GGUF 模型构建的单窗口代理工作台：提供文件读写、终端、HTML 实时预览、听写、远程 Mac 控制与安全分析工具。桥接层用 Python 标准库实现，引擎为 llama.cpp 与 Project Maya，推理 100% 本地。机制上按 GGUF 头自动调上下文与 GPU offload；审批层在桥内强制执行，含硬停止规则与隐藏指令警告卡。限制：单人维护，输出质量取决于所用本地模型，并非完整源码编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 头自动选择上下文、GPU offload、KV cache 与投机解码
- 审批层运行于 Python 桥内，含硬停止与隐藏指令警告卡（桥内强制，非系统提示）
- 内置 MCP stdio 客户端、Discord 桥与 skills/ 目录的 markdown 技能
- 本地 Moonshine 英语听写（CPU 运行，音频不落盘）

## 适用场景

- 在本地 GPU 上运行具备文件与终端访问的编码代理
- 对代理命令执行设置强制审批与硬停止安全边界
- 通过 Tailscale HTTPS 从手机查看任务进度并审批操作

## 场景标签

`推理引擎` `编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  A local agent workspace built around models running on your own GPU.
> L116: - Accuretta is a front end and tool harness for `llama.cpp` and Project Maya. It does not replace those engines.

## 星数曲线

```mermaid
xychart-beta
    title "mkultraware/accuretta 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 89 --> 104
    line [90, 92, 94, 96, 97, 98, 99, 100, 103, 103]
```

2026-12-03 90 → 2027-01-01 103（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `735782dde145` · [字段定义](../../DATASET.md)*
