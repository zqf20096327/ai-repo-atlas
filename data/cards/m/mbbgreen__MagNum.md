# mbbgreen/MagNum

⭐ 5 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mbbgreen/MagNum) · [官网](https://magnum.nethersgames.com/) · 个人维护

**本地运行的自主编程 Agent 工作区，经浏览器自动化直连模型**

基于 Tauri v2、Rust 与 React 构建的桌面端自主软件工程工作区，仅支持 Windows。通过客户端隐身浏览器自动化连接 DeepSeek 与 Google AI Studio（Gemini），不经过云中继，不粘贴 API key 到第三方。Agent 循环支持读文件、grep、创建文件、执行 shell 命令与多文件补丁生成，提供 /plan、/debug 等技能与补丁/命令审批门。会话与 diff 存于本地 SQLite，端口通信使用一次性加密 token，支持无 Git 的可逆 diff 回滚。需 Node.js、Rust 工具链与 C++ 构建工具从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮自主 Agent 循环：读文件、grep、建文件、执行 shell、生成多文件补丁
- DeepSeek 与 Gemini 双模型切换，含思考等级调节
- 本地 SQLite 持久化聊天与 diff，支持无 Git 仓库的单文件回滚
- 补丁应用与 shell 执行的审批门（human-in-the-loop）

## 适用场景

- 让 Agent 在本地代码库中自主完成多文件修改并逐块审阅 diff
- 不经云中继、不提交 API key 给第三方地使用订阅制模型
- 在无 Git 仓库的目录中保留每次代码修改的前后 diff 并回滚

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Autonomous Software Engineering Workspace & AI Coding Agent
> L13:  MagNum is a high-performance, local-first autonomous software engineering workspace built with Tauri v2, Rust, and

## 星数曲线

```mermaid
xychart-beta
    title "mbbgreen/MagNum 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-04 5 → 2026-12-10 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d1ef2241a330` · [字段定义](../../DATASET.md)*
