# Tardo/OdooTerminal

⭐ 155 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Tardo/OdooTerminal) · 个人维护

**面向 Odoo 开发者的浏览器终端扩展，含 AI agent 模式**

以 WebExtension 形式为 Odoo（11–20 版）提供类终端操作界面，通过 json-rpc 执行记录的创建/搜索/读取/写入、模块安装、别名定义等命令；支持 recordsets 赋值、嵌套调用、for 循环批量操作、文件发送与 websocket 连接。扩展声明不修改 Odoo 类，终端首次打开时初始化，开销约 24ms，屏幕缓冲上限 750 行。另含自主 agent 的 AI 模式，运行期间锁定 Odoo，可 Stop 取消或 Unlock 继续。提供 Mozilla/Chrome/Edge 商店安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在浏览器中通过命令行调用 Odoo json-rpc（支持 Odoo 11–20）
- 支持 recordsets、嵌套调用、for 循环与 silent 关键字的批量操作
- AI 模式提供自主 agent，可中途停止或解锁
- 提供 $$RMOD/$$RID/$$UID 等活动记录 helper 与别名机制

## 适用场景

- 在 Odoo 页面上快速增删查改记录而无需进入开发者模式
- 用循环脚本批量创建或取消数千条记录
- 让 AI agent 代为执行 Odoo 管理任务
- 安装/调试自定义模块时快速调用 ORM 命令

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: This web extension adds a terminal-like to control Odoo (11 to 20). All implemented commands use the tools provided
> L32: The terminal also includes an **AI mode** (autonomous agent) accessible via the AI button in the terminal toolbar. 
> L107: The AI agent can't use these defaults in `write`, `create`, `call` and `unlink`: it must set the arguments explici

## 星数曲线

```mermaid
xychart-beta
    title "Tardo/OdooTerminal 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 154 --> 156
    line [155, 155]
```

2026-12-03 155 → 2027-01-02 155（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6c0c7b3a04ac` · [字段定义](../../DATASET.md)*
