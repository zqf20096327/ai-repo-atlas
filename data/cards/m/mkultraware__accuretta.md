# mkultraware/accuretta

⭐ 103 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/mkultraware/accuretta) · [官网](https://www.sekura.se/accuretta) · 个人维护

**在自有 GPU 上运行的零信任本地 AI agent 工作台与微型 IDE**

围绕本地 GGUF 模型构建的 agent 工作区：接受任务后规划步骤、读写文件、运行检查与测试，并在聊天旁实时渲染生成的 HTML 页面。核心机制包括读取模型元数据与 GPU 自动选择上下文长度、GPU offload 与 KV cache 配置，启动 llama-server 并监测崩溃恢复；旧对话折叠为紧凑笔记以在小上下文下运行长任务；对不可逆且非用户要求的操作弹出审批，禁用安全软件、删除备份、外传密钥等操作在所有模式下被硬性阻止。Windows 提供安装包，也可源码运行。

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

- 读取 GGUF 元数据与 GPU 自动调优上下文、offload、KV cache 与投机解码配置
- 旧历史折叠为紧凑笔记，支持数小时长任务与中断恢复
- 不可逆操作审批门控，禁用安全软件/删备份/外泄密钥在所有模式下硬阻止
- 支持 MCP 服务器扩展加载与 Discord 审批桥

## 适用场景

- 用自有 GPU 离线运行编码 agent，生成并预览网页
- 对授权目标执行带证据台账的红队测试流程
- 在本地分析 Windows 事件、PCAP、APK、固件与 YARA 匹配
- 通过 Tailscale HTTPS 远程访问 agent 工作台

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Accuretta is an agent workspace built around a local model on your own GPU. Give it a job and it plans the steps, wr
> L10: The model weights, prompts, history, settings, and workspace live on the computer running the bridge. There is no h
> L27: |Local model runtime|Finds GGUF files, launches llama-server, switches models, watches for crashes, and restores th

## 星数曲线

```mermaid
xychart-beta
    title "mkultraware/accuretta 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 89 --> 104
    line [90, 92, 94, 96, 97, 98, 99, 100, 103]
```

2026-12-02 90 → 2026-12-31 103（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0d25919ff53e` · [字段定义](../../DATASET.md)*
