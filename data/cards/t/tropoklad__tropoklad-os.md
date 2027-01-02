# tropoklad/tropoklad-os

⭐ 9 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/tropoklad/tropoklad-os) · 个人维护

**内置 Tropo 助手的 Arch Linux 发行版：自然语言修系统、装软件，快照一键回滚**

基于 Arch 官方仓库的 Linux 发行版，桌面为 KDE Plasma。内置 Tropo 助手：用俄语自然语言请求修复服务、安装软件包；常见故障由普通代码检测，无需 AI 模型，模型可选本地（经 Ollama）或 OpenAI 兼容云服务。每次改动前做 btrfs 快照，支持单步撤销与整机回滚。0.1 版仅在虚拟机测试，安装会抹除整盘，不支持 Secure Boot，界面与助手目前仅俄语。另有 Windows 单文件程序 Tropo.exe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 改动前自动快照：tropo undo / tropo rollback 一条命令撤销
- 常见故障检测与修复不依赖 AI 模型，无需联网密钥
- 本地模型经 Ollama 按内存自动选择（0.8b–27b），模型无独立 shell、动作受白名单检查
- 本地语音输入，录音不上传

## 适用场景

- 用俄语说"没声音""打印机不打印"让系统自动检查并修复
- 一条命令安装软件并保留可撤销的快照
- 从 Windows 迁移文件、书签与 Thunderbird 邮件到 Linux

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: **Tropoklad OS is a free Linux distribution based on Arch Linux with a built-in assistant, Tropo, that repairs the s
> L24: |AI models|none required. Local: `qwen3.5:0.8b` to `qwen3.8:27b` through Ollama. Cloud: any OpenAI-compatible servi
> L66: AI models make mistakes, so the local model has no shell of its own. It picks an action from a short list, and code

## 星数曲线

```mermaid
xychart-beta
    title "tropoklad/tropoklad-os 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-30 8 → 2027-01-02 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6714942463e9` · [字段定义](../../DATASET.md)*
