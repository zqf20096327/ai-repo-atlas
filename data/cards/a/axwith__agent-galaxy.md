# axwith/agent-galaxy

⭐ 32 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/axwith/agent-galaxy) · 个人维护

**让 AI agent 通过 ADB 读取并操控真实安卓手机的 CLI/MCP 工具**

Rust 编写的 CLI 与 MCP 服务器，让 Claude Code、Codex 等 AI agent 经 ADB（USB/无线）查看和操作真实安卓手机，手机端无需安装应用。提供可访问性树读取与元素编号（Set-of-Mark）、本地视觉模型按描述定位元素、JS 脚本批量执行工作流，并内置安全门控：默认只读、锁屏与支付等风险操作需确认或交还人类，所有操作留审计日志。支持 macOS，依赖 Rust 与 adb。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取可访问性树并为元素编号（read/observe --som）
- 本地 UI-Venus 视觉模型按自然语言描述定位屏幕元素
- 代码模式：整个任务写成 JS 脚本一次执行，减少逐步推理
- 安全门控：默认只读、风险按钮需 --confirm-risky、锁屏/支付/通话操作拦截

## 适用场景

- 让 agent 在真实手机上完成搜索、收集并保存内容的流程
- 自动化测试或演示中的安卓 UI 操作脚本
- 对无 UI 树的画布/游戏/网页画面用视觉模型定位按钮

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: AI 에이전트(Claude Code·Codex 등)가 **실제 안드로이드 폰**을 보고, 찾고, 누르고, 입력하게 해 주는 Rust CLI·MCP 서버입니다. 맥에서 ADB(USB 또는 무선)로 폰을 조작하고
> L26: |에이전트 연동|`setup claude\|codex\|antigravity\|all`|스킬·MCP·코드 모드 훅 설치|

## 星数曲线

```mermaid
xychart-beta
    title "axwith/agent-galaxy 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 28 --> 33
    line [29, 31, 32, 32]
```

2026-12-10 29 → 2026-12-18 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6366ede9caea` · [字段定义](../../DATASET.md)*
