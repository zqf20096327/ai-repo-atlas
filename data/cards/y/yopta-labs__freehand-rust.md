# yopta-labs/freehand-rust

⭐ 3 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yopta-labs/freehand-rust) · [官网](https://github.com/yopta-labs/freehand-rust/releases/latest) · 组织维护

**面向开发者的 Mac/浏览器/终端多形态 AI 编码代理**

以 Rust 和 Tauri 构建的编码代理，提供 macOS 桌面应用、CLI、终端 TUI 和本地 Web 服务器多种形态，会话可在不同入口间延续。代理读取项目、修改文件并执行命令；支持对话队列、长对话全文检索、MCP 服务器与 OAuth、Skills 目录、会话 token 统计（含 TTFT 与缓存命中率）、Git 草稿提交。语音输入依赖本地下载的 GigaAM 模型。macOS 构建为 ad-hoc 签名、未经 Apple 公证，代理以当前用户权限执行命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用/CLI/TUI/Web 四种形态，会话可跨入口延续
- 本地语音听写（下载 GigaAM 模型），识别文本保留在草稿中可编辑
- 会话 token 统计：TTFT、缓存命中率、工具耗时与自动压缩
- MCP 服务器配置与 OAuth 入口、~/.agents/skills 共享技能

## 适用场景

- 在 Mac 桌面应用里让代理读代码、改文件、跑命令
- 在终端用 TUI 或单次请求处理编码任务
- 统计和审计每次会话的 token 消耗与模型响应时间

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Freehand Rust - агент для работы с кодом в приложении на Mac, в браузере и в терминале.
> L8: Он читает проект, меняет файлы и запускает команды. Начатый в приложении диалог можно продолжить из CLI.
> L61: - **Работа в терминале.** Откройте интерактивный TUI, отправьте одиночный запрос или запустите локальный веб-сервер

## 星数曲线

```mermaid
xychart-beta
    title "yopta-labs/freehand-rust 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c183ccc1a881` · [字段定义](../../DATASET.md)*
