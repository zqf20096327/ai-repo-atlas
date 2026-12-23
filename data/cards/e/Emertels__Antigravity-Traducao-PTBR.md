# Emertels/Antigravity-Traducao-PTBR

⭐ 25 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Emertels/Antigravity-Traducao-PTBR) · [官网](https://www.youtube.com/watch?v=jZhrmjrK5p4) · 个人维护

**把 Google Antigravity Desktop 界面本地化为巴西葡萄牙语的便携补丁包**

针对 Google Antigravity Desktop（Electron 应用）的巴西葡萄牙语本地化便携包，替换 app.asar 与 web-bundle 等资源，覆盖登录、聊天、命令面板、权限对话框、原生菜单、系统托盘及 Swarm Board 等侧边面板。内置便携 Node.js 运行时，离线运行；补丁器检测已装版本并校验结构，修改前按版本备份原始文件，提供一键恢复出厂英文与幂等重装；应用官方更新后需重新执行补丁。仅面向 Windows 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两击安装（Instalar-Traducao.bat）与一键恢复原版（Restaurar-Original.bat）
- 按版本备份 app.asar 与可执行文件，防止重复运行时覆盖原始备份
- 保护 language_server.exe 后台进程与 Monaco/Lexical/Slate 编辑器组件不被破坏
- 便携运行：内置 Node.js 运行时，可从任意文件夹或 U 盘离线运行

## 适用场景

- 让巴西葡萄牙语用户以母语使用 Antigravity Desktop 界面
- Antigravity 官方更新后重新套用本地化补丁
- 需要随时还原英文原版安装的场合

## 场景标签

 · 领域:软件本地化/桌面工具

## 证据(README 行号)

> L8: Pacote portátil de tradução e localização completa do **Antigravity** para **Português do Brasil (`pt-BR`)**, desenv
> L41: Este pacote foi arquitetado para oferecer uma experiência nativa em português do Brasil, com segurança total para a

## 星数曲线

```mermaid
xychart-beta
    title "Emertels/Antigravity-Traducao-PTBR 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11 --> 26
    line [12, 14, 15, 16, 17, 18, 19, 20, 22, 23, 24, 25, 25]
```

2026-11-24 12 → 2026-12-23 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7c9e5be17dcf` · [字段定义](../../DATASET.md)*
