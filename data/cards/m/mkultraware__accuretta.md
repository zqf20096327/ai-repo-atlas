# mkultraware/accuretta

⭐ 98 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/mkultraware/accuretta) · [官网](https://www.sekura.se/accuretta) · 个人维护

**围绕本地 GPU 构建的零信任本地 AI agent 与微 IDE**

以本地 GGUF 模型为核心的 agent 工作区，读取模型文件与 GPU 配置自动选择上下文大小、GPU offload 与 KV cache 参数，并加载 llama.cpp（Windows 上首运行可自动下载匹配构建）或自研 Maya 引擎。功能涵盖文件读写、符号/引用查找、语法检查、测试运行、Git 操作、长任务状态压缩与恢复、不可逆操作审批闸门、MCP 扩展加载、HTML 实时预览与远程 SSH/Tailscale 操作。提供 Windows 安装包与源码两种方式，核心为静态前端加 Python bridge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 元数据与 GPU 信息自动调优上下文、GPU offload 与 KV cache 设置
- 支持 llama.cpp 与 Maya 引擎，可自动下载更新并在启动失败时回滚
- 仅对不可撤销且非用户要求的行为请求审批，硬性阻止关闭安全软件、删除备份与外泄密钥
- 加载 MCP 服务器扩展，支持 Tailscale HTTPS 界面与 SSH 白名单远程执行

## 适用场景

- 在自己 GPU 上离线运行具备文件、终端与浏览器工具的 agent
- 让本地模型长时间执行编码任务并保留任务状态与恢复点
- 在授权范围内执行红队测试的取证与报告流程
- 在 Windows 上获得常驻通知浮层并审批 agent 请求

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L16: Accuretta is an agent workspace built around a local model on your own GPU. Most agents treat local models as an af
> L31: |Local model runtime|Finds GGUF files, launches llama-server, switches models, watches for crashes, and restores th

## 星数曲线

```mermaid
xychart-beta
    title "mkultraware/accuretta 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-24"]
    y-axis "stars" 85 --> 99
    line [86, 89, 90, 92, 94, 96, 97, 98, 98]
```

2026-11-25 86 → 2026-12-24 98（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cd7121addb88` · [字段定义](../../DATASET.md)*
