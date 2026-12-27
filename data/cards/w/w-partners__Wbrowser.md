# w-partners/Wbrowser

⭐ 31 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/w-partners/Wbrowser) · 组织维护

**让 AI 助手驱动你已登录的本机 Chrome 的 CLI/MCP 工具**

一个通过 Chrome 调试端口驱动真实 Chrome 窗口的工具：用户手动登录一次，终端或 AI 助手即可在独立标签页中操作已登录会话，支持打开页面、读取内容、点击元素、移交标签页（wb take）。凭据不经模型——手动登录或存入本地加密保险库（AES-256-GCM）。通过 setup.sh 注册为本地 stdio MCP 服务器，也可在其他 agent 运行时手动注册。跨 Windows/macOS/Linux/WSL，MIT 许可，约 2,600 行 JS/Python/shell。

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

- 驱动用户手动登录的真实 Chrome，会话持久且不复制数据
- MCP 服务器注册（本地 stdio）+ agent skill 安装
- 本地加密凭据保险库（AES-256-GCM），密码不经模型
- 跨 Windows/macOS/Linux/WSL 运行，支持 headless 模式

## 适用场景

- 让 AI 助手操作登录后的邮箱、仪表盘或内部系统
-  tedious 任务做一半时把标签页移交给 agent 继续
- 在 headless 服务器上以导入会话方式驱动浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L196: skill **and registers wbrowser as an MCP server** so your assistant both knows the tool
> L204: use Claude CLI it is registered for you; on any other agent runtime, setup prints the one

## 星数曲线

```mermaid
xychart-beta
    title "w-partners/Wbrowser 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-28 31 → 2026-12-27 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `83fe8ebf8c36` · [字段定义](../../DATASET.md)*
