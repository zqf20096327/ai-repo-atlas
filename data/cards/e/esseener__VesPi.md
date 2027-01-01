# esseener/VesPi

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/esseener/VesPi) · [官网](https://esseener.github.io/VesPi/) · 个人维护 · 中文 README

**给 Windows 用户的 OMP coding agent 桌面客户端**

Oh My Pi（OMP）的 Windows 桌面外壳：Agent 交互在内嵌的 OMP TUI 终端中完成，GUI 只负责窗口管理、多工作区切换、会话索引与设置写入 OMP profile，并提供 TUI 英文界面的中文覆盖显示层。内核 omp.exe 随安装包交付，无需预装 Node/Bun。提供 Windows x64 安装包（未签名），也可从源码构建；会话与配置仅存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 PTY 内嵌 OMP TUI，Agent 能力由内核提供
- 多工作区标签，切换即换 cwd 并重启 TUI
- GUI 设置合并写入 OMP config.yml，与 TUI 共用配置
- TUI 中文显示覆盖层（等宽替换，保留框线对齐）

## 适用场景

- 在 Windows 桌面里使用 OMP 终端编码 agent
- 多项目并行时按工作区管理 agent 会话
- 希望以中文界面操作英文 TUI 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **VesPi** 是 **Oh My Pi（OMP）** 的 Windows 桌面外壳。
> L29: |主交互面|终端内嵌 `omp --profile vespi` TUI（完整能力）|
> L36: **OMP 是能力真源。** 工具、子代理、会话、斜杠命令全部由 TUI 提供；VesPi 的按钮

## 星数曲线

```mermaid
xychart-beta
    title "esseener/VesPi 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f4b91a8d9712` · [字段定义](../../DATASET.md)*
