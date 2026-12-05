# sjh9714/dsh-win32

⭐ 172 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sjh9714/dsh-win32) · [官网](https://www.npmjs.com/package/dsh-win32) · 个人维护 · 中文 README

**在原生 Windows 上检测并修复 DeepSeek Harness 的 CLI**

面向原生 Windows 环境的 DeepSeek Harness（DSH）诊断与修复命令行工具：检查官方 PowerShell 7 与 koffi 组件栈、修复已知损坏的 koffi 绑定、创建桌面快捷方式，并在隔离沙箱中对已安装的 DSH 栈做无模型、无 API key 的验收探测（PTY 持久性、Workspace Write、Windows ACL 限制）。另提供 doctor/preflight 只读检查与升级前兼容性预判。通过 npx 分发，不支持 Node 23。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- setup/doctor/verify/fix/preflight 六类子命令，含 JSON 输出与退出码约定
- 隔离验收探测：无模型调用、无 API key、不留用户配置改动
- 只修复可证明损坏的 koffi 绑定，不改动官方 profile 与 preset
- CI 在真实 Windows 上对 npm 与严格 pnpm 布局做每周上游跟踪验收

## 适用场景

- DSH 在 Windows 上无法启动或检查失败时按排错流程定位问题
- 升级 DSH 前预判插件与 Node 版本兼容性
- 验证已安装 DSH 栈的沙箱与终端组件是否真实可用

## 场景标签

 · 领域:开发工具/环境诊断

## 证据(README 行号)

> L9: **Fix and live-verify DeepSeek Harness on native Windows. Official PowerShell. Workspace Write. No WSL.**
> L17: Current DeepSeek Harness already includes persistent PowerShell and a Windows ACL sandbox. `dsh-win32` checks that 
> L43: |`npx dsh-win32 doctor [--json]`|Read-only|Win · macOS · Linux|Verifies published Windows package contract & local 

## 星数曲线

```mermaid
xychart-beta
    title "sjh9714/dsh-win32 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05"]
    y-axis "stars" 134 --> 176
    line [154, 137, 162, 166, 167, 168, 169, 170, 172, 173, 172, 172]
```

2026-11-02 154 → 2026-12-05 172（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fd0a6632ec5d` · [字段定义](../../DATASET.md)*
