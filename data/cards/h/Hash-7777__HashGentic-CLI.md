# Hash-7777/HashGentic-CLI

⭐ 20 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Hash-7777/HashGentic-CLI) · [官网](https://hashcortx.com) · 个人维护

**终端里的 Rust 编码 agent：本地优先，改代码前先询问**

单文件 Rust 二进制的终端编码 agent，覆盖 Linux/macOS/Windows 的 Intel 与 ARM，无需 Node、Python 或运行时。工作机制：变更文件前请求确认（四级权限、编译期内置 blocklist、macOS/Linux 沙箱、/undo），以用户自己的测试通过作为完成判定。模型经 Ollama 或 LM Studio 本地运行，或以 key 接入十个云 provider，一个不可用时由备份接管；还可处理 Word/Excel/PDF 等文件并查看本机状态。MIT 许可，无付费层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单编译二进制，无 Node/Python/运行时依赖，安装器校验 checksum
- 以用户自身测试通过并点名验证命令作为完成标准，否则标记 Not proven
- 本地模型经 Ollama/LM Studio，或接入十个云 provider 并支持备份切换
- 变更前询问、编译期内置 blocklist、macOS/Linux 沙箱与 /undo

## 适用场景

- 在终端里让 agent 修复失败测试并生成缺失函数
- 用本地模型离线编辑代码，代码不上传第三方服务器
- 需要变更确认与沙箱保护的受控开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ### The coding agent for your terminal, written in Rust. Proven by your own tests.
> L30:  Any model Free local models through Ollama or LM Studio, or ten cloud providers with your key. A backup takes over
> L29:  Proven, not promised Done means your own tests pass, and it names the command that proved it. If they still fail, 

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashGentic-CLI 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5 --> 21
    line [6, 7, 9, 17, 20]
```

2026-12-17 6 → 2026-12-21 20（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `12f1c70df661` · [字段定义](../../DATASET.md)*
