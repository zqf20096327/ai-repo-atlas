# Kanai2003/shelp

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Kanai2003/shelp) · 个人维护

**离线自然语言转 shell 命令的本地 CLI 工具**

shelp 在终端中把英文请求转换为单条 shell 命令并附安全标签（safe/confirm/blocked）和简短说明，命令放入提示行由用户确认后执行，工具本身不执行命令。模型在本地 CPU 运行，无需账号或 API key。后台进程保活模型 5 分钟；常见请求命中内置已验证命令表，其余交给模型。支持 bash 与 zsh 钩子，v0.2.2 为预览版，仅支持部分 Linux 发行版与 Apple Silicon Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 CPU 运行 GGUF 模型，完全离线，无 API key
- 三级安全标签，危险模式不被标为 safe
- 内置已验证命令表即时响应常见请求
- 提供三个可切换模型（292MB/292MB/145MB）

## 适用场景

- 在终端用英文查询而不记得具体命令写法
- 避免直接执行危险命令，先读建议再确认
- 无网络环境下获取 shell 命令建议

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: `shelp` turns a request like `shelp what is my ip address` into one shell command, with a
> L12: safety label and a short explanation. It runs a tiny language model **locally on your CPU**: no
> L16: shelp turns "undo the last commit but keep the changes" into git reset --soft HEAD~1 and puts it on the next prompt

## 星数曲线

```mermaid
xychart-beta
    title "Kanai2003/shelp 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-24 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `23c0b2b3db38` · [字段定义](../../DATASET.md)*
