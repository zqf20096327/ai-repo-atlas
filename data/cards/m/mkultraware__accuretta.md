# mkultraware/accuretta

⭐ 103 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/mkultraware/accuretta) · [官网](https://www.sekura.se/accuretta) · 组织维护

**本地 GPU 上运行的零信任 AI agent 微型 IDE**

围绕本地 GGUF 模型构建的 agent 工作区：读取模型文件与 GPU 信息自动选择上下文大小、GPU offload 与 KV cache 配置；agent 可读写文件、跑测试、操作 Git、生成网页并实时预览，长任务通过历史压缩维持运行。通过 llama-server 启动 llama.cpp 推理，无托管模型账号，数据保留在本机。提供 Windows 安装包与源码运行方式，支持 MCP 扩展、Windows 语音听写与 Tailscale 远程访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 元数据与 GPU，自动调优上下文/GPU offload/KV cache 参数
- 内置 llama-server 管理：找模型、启动、崩溃恢复，支持 MCP 扩展
- Agent 工作区：文件编辑、符号查找、语法检查、测试运行、Git 操作、实时网页预览
- 不可逆操作审批机制，禁用安全软件/删除备份/外传密钥在所有模式下硬停

## 适用场景

- 在自己 GPU 上离线运行编码 agent 完成文件编辑与测试
- 本地处理安全分析任务（PCAP、APK、二进制、YARA）
- 隐私敏感场景下不使用云端模型账号的开发工作区

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Accuretta is an agent workspace built around a local model on your own GPU. Give it a job and it plans the steps, wr
> L16: Most agents treat local models as an afterthought. Accuretta is built around them:
> L27: |Local model runtime|Finds GGUF files, launches llama-server, switches models, watches for crashes, and restores th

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3834abe431e4` · [字段定义](../../DATASET.md)*
