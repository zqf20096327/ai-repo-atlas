# wangyuahn/nori

⭐ 6 · JavaScript · 推送 2026-12-31 · [GitHub](https://github.com/wangyuahn/nori) · 个人维护 · 中文 README

**Rust 编写的编码 agent 运行框架：插件热加载+可编辑上下文+任务分派**

以 Rust 实现的编码 agent 框架，由回合循环、可手工编辑的会话上下文文件、七个内置工具、支持热加载的插件系统和带依赖解析的插件包管理器组成。内置 Manager 将工作拆分为活动（activity）并分派，活动以会话形式在界面统一搜索切换。通过 nori-cli 的 nori serve 启动本地 HTTP/SSE 服务供 UI 使用，插件管理可在终端或浮窗完成。除 Markdown 外的插件需要 Python 3.11+。另提供基于 Tauri WebView 的桌面版，多平台安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持热加载的插件系统与带依赖解析的包管理器（nori pkg）
- 每个会话一份可直接手工编辑的上下文文件
- Manager 将工作拆分为活动并分派，简单改动可直接在聊天中完成
- Tauri WebView 桌面版覆盖 Linux/macOS/Windows 多架构安装包

## 适用场景

- 在本地用插件化框架运行编码 agent 会话
- 通过包管理器安装/更新/链接插件并管理依赖
- 需要桌面客户端与本地服务共用数据目录的开发环境

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: 新 Nori 的核心：一个回合循环、一份可以直接编辑的上下文文件、七个基础工具、可热加载的插件，以及一个带依赖解析的插件包管理器。活动就是会话，在右侧统一搜索和切换。设置和插件管理在浮窗中打开。
> L11: |`nori-core`|`crates/nori-core`|回合循环、上下文文件、工具、模型接口、插件与钩子、进程插件|
> L15: |`nori-cli`|`crates/nori-cli`|`nori serve` 启动应用，`nori pkg` 在终端里管理插件|

## 星数曲线

```mermaid
xychart-beta
    title "wangyuahn/nori 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-18 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `536564e3ced6` · [字段定义](../../DATASET.md)*
