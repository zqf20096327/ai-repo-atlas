# hyusband/droid-agent

⭐ 3 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/hyusband/droid-agent) · 个人维护

**让 AI agent 操作真实 Android 设备的零依赖 CLI 与 MCP 服务器**

通过 adb 控制真实 Android 设备的 CLI 工具：将 uiautomator 树提炼为带编号的可交互元素列表，agent 依据编号执行 tap/type/swipe 等操作，形成 dump→act→verify 循环。纯 Python 标准库实现，设备端无需安装任何组件；内置 stdio MCP 服务器暴露 33 个工具，支持 --json 输出、无线 adb、实时浏览器镜像 watch，并提供密码掩码、注入清洗、--safe/--readonly 等安全分级。需设备开启 USB 或无线调试。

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

- 零设备端安装，仅需 adb，纯标准库实现零 Python 依赖
- 内置 MCP 服务器暴露 33 个工具，含 tap_text/type_into 等复合操作
- watch 提供实时浏览器镜像（硬件 h264 编码流）与 agent 动作叠加
- 安全机制：密码字段掩码、隐形 Unicode 注入清洗、--safe/--readonly/--confirm 工具分级

## 适用场景

- 让 Claude Code/Cursor 类 agent 直接操作真机或模拟器完成 Android 任务
- 在 CI 中指向模拟器做移动端自动化测试
- 调试时通过浏览器实时观看 agent 在手机上的操作过程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: - 🤖 **agent-first** — every command has `--json`; ships a built-in MCP server
> L77: 33 tools exposed — the primitives (`tap`, `swipe`, `key`, `dump_ui`, `shell`)

## 星数曲线

```mermaid
xychart-beta
    title "hyusband/droid-agent 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `340d6a6516d4` · [字段定义](../../DATASET.md)*
