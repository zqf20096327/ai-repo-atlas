# Shannon-Tool/shannon-cli

⭐ 9 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Shannon-Tool/shannon-cli) · [官网](https://shannon-ai.com) · 组织维护

**终端里的 AI 编程助手：读项目、改文件、跑测试**

SHANNON 是一个运行于终端的 AI 编码代理 CLI：读取并搜索项目文件、编辑代码、运行命令与测试，并以 /diff 展示全部改动，支持 /undo、/redo 回退。默认使用 Shannon Coder 1 模型，需注册 SHANNON 账号并经浏览器授权或 API key 登录；费用在界面中按剩余额度展示。支持 Build/Plan 双模式、多会话、MCP 服务器、自定义命令与插件（兼容 OpenCode 插件），提供 shannon run 用于脚本与 CI。安装走 npm 或安装脚本，Alpine 需先装 libstdc++/libgcc。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取、搜索并编辑项目文件，运行命令与测试直至任务完成
- /diff 并排查看改动，/undo、/redo 步进回退
- Build agent 与 Plan agent 通过 Shift+Tab 切换
- 支持 MCP 服务器、skills、自定义命令及 OpenCode 插件

## 适用场景

- 让 AI 找到并修复失败测试的原因
- 在 CI 中运行 shannon run 做提交审查
- 通过对话为接口添加分页并生成测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The coding agent for your terminal.
> L77: - **Works in your project.** Reads, searches and edits files, runs your commands and tests, and keeps going until t

## 星数曲线

```mermaid
xychart-beta
    title "Shannon-Tool/shannon-cli 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 7, 7]
```

2026-12-31 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `33a44ff0dd8e` · [字段定义](../../DATASET.md)*
