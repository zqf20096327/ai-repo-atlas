# zayokami/labunbun-code

⭐ 10 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zayokami/labunbun-code) · 个人维护 · 中文 README

**终端 AI 编码代理：读改文件与执行命令并接入多家模型**

以命令行工具形式运行于终端，交互模式与单次 prompt 模式（-p）两种入口。工具将请求发给语言模型，由模型调用内置工具集完成任务：文件读写与精确编辑（含 diff 预览）、正则搜索、文件名匹配、后台命令管理、SQLite/二进制/压缩包/抓包文件检查、网络抓取与搜索、任务管理及子代理调度。安全机制包含三轴控制（权限模式、OS 级沙箱、网络代理）、危险命令分类器、权限规则与审批 diff。支持 Claude/ChatGPT/Gemini 订阅登录，凭据存于 OS keychain。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 20 个内置工具：文件读写编辑、搜索、后台命令、任务与子代理调度
- 多模型接入：Anthropic/OpenAI/Google/Ollama 及 Chat Completions、Responses、Anthropic Messages 三种协议的自定义端点
- 三轴安全控制：权限模式、OS 级沙箱（sandbox-exec/bwrap/Windows 容器后端）、本地 HTTP+SOCKS5 网络代理
- Claude/ChatGPT/Gemini 订阅可替代 API key 登录，凭据存 OS keychain

## 适用场景

- 在终端里让模型读取代码并直接修改文件、运行测试
- 本地运行 Ollama 模型驱动编码代理，不依赖云端 API
- 通过沙箱与网络域名白名单限制代理的执行边界
- 检查 SQLite、二进制、压缩包等工件后再做修改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: LaBunbun Code is a terminal coding agent.
> L17: LaBunbun Code reads files, changes files, and runs commands. It sends your requests to one language model. The mode
> L53: LaBunbun Code supports these providers:

## 星数曲线

```mermaid
xychart-beta
    title "zayokami/labunbun-code 星数(近 2 点)"
    x-axis ["2026-12-13", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `7d2554ea1f16` · [字段定义](../../DATASET.md)*
