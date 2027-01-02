# youbai1995/ai-agent-mirrors

⭐ 3 · 推送 2027-01-01 · [GitHub](https://github.com/youbai1995/ai-agent-mirrors) · [官网](https://github.com/youbai1995/wireloom) · 个人维护 · 中文 README

**面向国内用户的 AI 编码工具官方安装包镜像与校验源**

通过 GitHub Actions 每 6 小时从 Google、Anthropic、OpenAI 官方分发端点自动拉取 Google Antigravity（桌面版与 agy CLI）、Claude Desktop、OpenAI Codex Desktop 的原版安装包，保留原始数字签名、不解包重打包，提供 GitHub Release 直链与中国大陆加速下载链接及 SHA-256 校验值。另提供机器可读的 manifest.json（jsDelivr/GitHub Raw CDN），供脚本获取版本号、下载链接与完整校验值，并推荐配套桌面工具 WireLoom 做图形化安装与配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 6 小时自动同步官方安装包，保留原始数字签名、零修改
- 覆盖 Windows x64/ARM64、macOS Intel/Apple Silicon、Linux x64/ARM64 多架构
- 提供国内 CDN 加速下载链接与 SHA-256 校验值
- manifest.json 机器可读清单供脚本调用

## 适用场景

- 在国内网络环境下载 Claude Desktop、Codex Desktop 等工具的安装包
- 脚本化获取最新版本号与下载链接用于自动更新
- 下载后校验安装包完整性与签名来源

## 场景标签

 · 领域:开发工具/分发镜像

## 证据(README 行号)

> L3: > **Automated Official Installer Mirror for AI Coding Agents** — **Google Antigravity (Desktop & `agy` CLI)**, **Cla
> L5: > 每 6 小时自动从官方源同步最新原版安装包（保留 Anthropic / Google / OpenAI 原始数字签名，零修改），提供 GitHub Release 直链与中国大陆加速下载链接。
> L55: 本仓库完全由 GitHub Actions 自动化脚本从 Google、Anthropic、OpenAI 官方分发端点拉取并原样上传，不做任何解包或重打包。所有安装包均保留原厂商数字签名（Windows Authenticode 

## 星数曲线

```mermaid
xychart-beta
    title "youbai1995/ai-agent-mirrors 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `17441c7cf01b` · [字段定义](../../DATASET.md)*
