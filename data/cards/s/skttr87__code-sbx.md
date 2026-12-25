# skttr87/code-sbx

⭐ 4 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/skttr87/code-sbx) · 个人维护

**在 Windows 沙箱中运行 AI 编码代理的代码编辑器**

基于 VSCodium 的 Windows 代码编辑器，用 AppContainer 沙箱隔离运行 AI 编码代理（Claude Code、Antigravity、Cline）、终端、Git 与 Python，限制其访问项目文件夹外的文件、剪贴板与网络设备。免虚拟机、无需管理员权限，从 GitHub Release 下载解压后经 setup.bat 下载约 450 MB 工具即可运行。定位为 preview，作者声明仅在一台 Windows 11 24H2 PC 上测试；不支持公司代理，未内置 Node.js/npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AppContainer 沙箱隔离 AI 代理，免 VM、免管理员权限
- 通过扩展视图安装并登录 Claude Code、Antigravity 或 Cline
- 代理与终端、Git、Python 一同运行在沙箱内，workspace 外路径与私网地址被拒
- 自带 diagnose.bat 生成脱敏 report.txt 用于 bug 报告

## 适用场景

- 让 AI 编码代理操作项目但限制其对整机文件系统的访问
- 在公共网络下限制沙箱内程序的网络出口
- 不想用虚拟机但仍需要代理隔离的开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: code-sbx opens a code editor (based on VSCodium, the community build of VS Code) inside a locked room on your PC, a
> L9: *A code editor for Windows that keeps AI agents inside your project folder. No virtual machine, no admin rights.*

## 星数曲线

```mermaid
xychart-beta
    title "skttr87/code-sbx 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `d59f0cf415dd` · [字段定义](../../DATASET.md)*
