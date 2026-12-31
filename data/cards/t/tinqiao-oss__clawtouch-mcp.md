# tinqiao-oss/clawtouch-mcp

⭐ 17 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tinqiao-oss/clawtouch-mcp) · [官网](https://clawtouch.cn) · 组织维护 · 中文 README

**给 AI agent 提供真实键鼠控制的 MCP 服务器**

运行在目标计算机上的 MCP 服务器，将接入的 USB-HID 硬件板（Raspberry Pi Pico 2 或 ESP32-S3）的鼠标键盘操作封装为 MCP 工具，任意 MCP 客户端（Claude Desktop、Cursor、Cline 等）通过 stdio JSON-RPC 调用后，经 USB 串口转发到板卡，由板卡发出标准 USB HID 报告。默认 17 个工具，`--allow-screenshot` 后 19 个。本地运行，无账号、无 API key、无网络调用；不含 LLM 与 agent loop。支持 `--mock` 无板模式，中文输入依赖剪贴板粘贴（Windows）。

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

- 将真实 USB 键鼠输入封装为 17-19 个 MCP 工具（hid.click/hid.type 等）
- 本地运行：无账号、无 API key、服务器不做网络调用
- 系统识别为物理鼠标键盘，无需输入驱动
- 提供 --mock 模式与 hid.release_all 紧急释放、批量调用

## 适用场景

- 让 agent 控制信息亭或锁定机器上的真实键鼠
- 无障碍辅助操作电脑
- 兼容性测试与测试机台的自动化输入

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: `clawtouch-mcp` runs on the computer you want to control and offers mouse and
> L26: - **Just the hands.** No LLM and no agent loop. Your agent reads the screen and

## 星数曲线

```mermaid
xychart-beta
    title "tinqiao-oss/clawtouch-mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6ba950bf87a1` · [字段定义](../../DATASET.md)*
