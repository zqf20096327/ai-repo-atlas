# alexiosus/KOTfor1C

⭐ 54 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/alexiosus/KOTfor1C) · [官网](https://marketplace.visualstudio.com/items?itemName=AlexeyEremeev.kot-test-toolkit) · 组织维护

**在 VS Code 中编写、运行和维护 1С 测试的测试工作台扩展**

面向 1С 自动化测试人员的 VS Code 扩展：帮助编写 СППР 与 Vanessa Automation 测试场景，提供步骤与参数的 IntelliSense 补全、步骤库检索（本地语义搜索，无 AI 服务）、F12 跳转、YAML/feature 源码编辑、编译与执行管理、测试管理器、信息库配置与错误诊断。通过 MCP 会话控制运行中的 Vanessa，并提供 MCP 接入供 AI 代理（Codex、Claude Code 等）执行测试创建、失败排查与修复。编译与执行测试需 Windows 及 1С 平台；macOS/Linux 本地 1С 操作尚非受支持场景。MIT 许可。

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

- 步骤/参数/变量的 IntelliSense 与本地步骤库搜索（无 AI 服务）
- 通过 MCP 连接并管理运行中的 Vanessa 会话
- MCP 接入支持 AI 代理创建、运行、修复测试
- 测试管理器、信息库配置与错误诊断一体化的工作空间

## 适用场景

- 在 VS Code 中编写和维护 СППР/Vanessa 自动化测试
- 为已有 СППР 测试项目接入编辑与编译工作流
- 让 AI 代理通过 MCP 排查测试失败并修改测试

## 场景标签

 · 领域:开发工具/自动化测试

## 证据(README 行号)

> L13: KOT помогает писать сценарии СППР и Vanessa Automation: подсказывает шаги и параметры, открывает вложенные вызовы, 
> L89: Исходник СППР проходит компиляцию. Самостоятельная feature Vanessa запускается без этого этапа. Дальше Vanessa упра
> L129: |Использовать ИИ|Codex, Claude Code или другой локальный MCP-клиент; мастер **Подключить ИИ** готовит подключение 

## 星数曲线

```mermaid
xychart-beta
    title "alexiosus/KOTfor1C 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21"]
    y-axis "stars" 47 --> 55
    line [48, 49, 50, 53, 54, 54]
```

2026-11-22 48 → 2026-12-21 54（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ad16382d909c` · [字段定义](../../DATASET.md)*
