# henderson-01/Ollama-uninstall-guides

⭐ 20 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/henderson-01/Ollama-uninstall-guides) · 个人维护

**Ollama 在三大系统的完整卸载指南与脚本**

个人整理后公开的 Ollama 卸载参考：按 macOS/Windows/Linux 分别逆向官方安装脚本，梳理其安装产物（应用包、/usr/local/bin 链接、systemd 服务、专用系统用户、.ollama 模型目录），给出对应的手动清除命令；同时附带三个交互式脚本（uninstall-mac.sh/uninstall-windows.ps1/uninstall-linux.sh），可选保留或删除已下载模型，并提供卸载验证命令。仅适用于通过官方下载链接或 curl 脚本安装的用户，包管理器安装者被指引改用其自带卸载方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 macOS/Windows/Linux 三平台的逆向拆解命令
- 附带 .sh/.ps1 交互式一键卸载脚本，可选保留模型文件
- 提供卸载后残留模型权重的验证命令
- 明确声明不适用于 Homebrew/Winget/Chocolatey/Docker 安装方式

## 适用场景

- 彻底卸载通过官方脚本安装的 Ollama
- 清理卸载后残留的大体积模型权重文件
- 编写自动化脚本批量移除机器上的 Ollama

## 场景标签

 · 领域:开发者工具/文档指南

## 证据(README 行号)

> L3: Currently, the official installation scripts make it incredibly easy to get Ollama running, but there is no readily 
> L5: Below, you will find the accurate, reverse-engineered manual teardown commands for macOS, Windows, and Linux. **I ha

## 星数曲线

```mermaid
xychart-beta
    title "henderson-01/Ollama-uninstall-guides 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-19", "2026-12-22", "2027-01-02"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-12-03 17 → 2027-01-02 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7504a332185b` · [字段定义](../../DATASET.md)*
