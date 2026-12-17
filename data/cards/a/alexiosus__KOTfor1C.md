# alexiosus/KOTfor1C

⭐ 54 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/alexiosus/KOTfor1C) · [官网](https://marketplace.visualstudio.com/items?itemName=AlexeyEremeev.kot-test-toolkit) · 组织维护

**1C 自动化测试开发者的 VS Code 扩展：编写、运行与维护测试**

面向 1C:Enterprise 自动化测试的 VS Code 扩展：帮助编写 СППР 与 Vanessa Automation 测试场景，提供步骤/参数/变量补全、按语义搜索步骤、嵌套调用导航、测试管理器、编译与执行、Form Explorer 从表单录制步骤，并通过 MCP 会话控制运行中的 Vanessa。读写测试只需 VS Code 1.106+；编译 СППР 与执行测试需 Windows、1C 平台及 Vanessa Automation；macOS/Linux 的本地 1C 操作暂为非支持场景。含 MCP 接入的 AI 功能区。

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

- 步骤/参数/变量 IntelliSense 与本地语义搜索（无 AI 服务）
- 通过 MCP 控制运行中的 Vanessa 会话，查看执行结果
- Form Explorer 从活动 1C 表单生成步骤参数
- 连接 MCP 客户端（Codex/Claude Code）执行测试排查与修复

## 适用场景

- 在 VS Code 中编写与维护 1C 的 СППР/Vanessa 自动化测试
- 从应用表单录制操作生成测试步骤
- 接入 MCP 客户端排查失败的测试并生成修复

## 场景标签

 · 领域:软件开发工具/测试自动化

## 证据(README 行号)

> L13: KOT помогает писать сценарии СППР и Vanessa Automation: подсказывает шаги и параметры, открывает вложенные вызовы, 
> L38: |Использовать ИИ агентов|Подключение MCP, расследование падений, создание, запуск и исправление тестов и конфигурац
> L130: |Использовать ИИ|Codex, Claude Code или другой локальный MCP-клиент; мастер **Подключить ИИ** готовит подключение 

## 星数曲线

```mermaid
xychart-beta
    title "alexiosus/KOTfor1C 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 47 --> 55
    line [48, 49, 50, 53, 54, 54]
```

2026-11-18 48 → 2026-12-17 54（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `16769c8c44cd` · [字段定义](../../DATASET.md)*
