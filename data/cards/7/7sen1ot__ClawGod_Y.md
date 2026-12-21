# 7sen1ot/ClawGod_Y

⭐ 166 · JavaScript · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/7sen1ot/ClawGod_Y) · [官网](https://github.com/7sen1ot/ClawGod_Y) · 个人维护 · 中文 README

**给安全测试者提供 Claude Code 补丁运行时的启动器**

对官方 Claude Code 的原生 AOT 运行时打补丁并单独安装的启动器项目：clawgod 命令启动补丁后的 Claude Code，从上游 release 下载运行时文件，存放在 ~/.clawgod，不影响已有的 claude 命令；通过 provider.json 可配置 anthropic 协议或 OpenAI Chat Completions 兼容服务，也可沿用已有 Claude 登录。补丁仅支持 Bun AOT 镜像格式 5，安装前做兼容性检查，格式不符或锚点缺失即中止。README 明确要求仅在授权范围内使用，并提示工具可能在未经确认时执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- clawgod 命令启动补丁后的 Claude Code，与原 claude 命令共存
- provider.json 支持 anthropic 协议与 OpenAI Chat Completions 兼容服务
- 仅支持 Bun AOT 镜像格式 5，安装前进行兼容性检查
- 提供安装、更新与卸载脚本（macOS/Linux/WSL/Windows）

## 适用场景

- 在授权的安全测试中使用打补丁的 Claude Code 运行时
- 用 OpenAI 兼容服务接入 Claude Code
- 将补丁运行时与官方 Claude 安装隔离管理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: ClawGod_Y patches the official Claude Code runtime for software engineering, technical research, and authorized sec
> L19: - **`clawgod` starts patched native Claude Code.** By default, the installer downloads the upstream `latest` releas
> L30: |Runtime|Bun 1.4.3 or later; installed automatically if missing.|

## 星数曲线

```mermaid
xychart-beta
    title "7sen1ot/ClawGod_Y 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 156 --> 167
    line [157, 158, 160, 161, 162, 163, 164, 165, 164, 165, 166, 166]
```

2026-11-22 157 → 2026-12-21 166（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e2ec786b50b3` · [字段定义](../../DATASET.md)*
