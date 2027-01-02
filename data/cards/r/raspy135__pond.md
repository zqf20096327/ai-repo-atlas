# raspy135/pond

⭐ 10 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/raspy135/pond) · 个人维护

**自托管主动式个人 AI 助手，本地模型运行**

单 Node.js 进程的自托管助手，运行在用户自己的硬件上，无需 Docker。主动监控邮件（IMAP/Gmail/Microsoft 365）与日历，按重要性分诊、推送通知、发送定时简报；通过 Playwright MCP 驱动真实浏览器执行操作，所有副作用经 Sentinel 审批门确认。提示词按字节稳定排列以提升 vLLM、SGLang、llama.cpp、Ollama 等服务器的前缀缓存命中。支持任意 OpenAI 兼容 API，PWA 安装到手机，提供技能、插件与外观自定义，支持英文/日文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主动监控邮件与日历并向用户先行发起消息
- Playwright MCP 驱动浏览器执行操作，副作用经 Sentinel 审批门
- 提示词字节稳定排列优化 vLLM/SGLang/llama.cpp/Ollama 前缀缓存
- 单进程零 npm 依赖，支持本地或云端 OpenAI 兼容模型

## 适用场景

- 让助手监控邮箱并按重要性提醒我处理邮件
- 用自然语言让它在浏览器里替我完成退订等操作
- 在本地模型上运行助手，数据留在自己机器上
- 通过手机 PWA 接收推送通知与简报

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A proactive personal AI assistant that lives on your own hardware.
> L8:  What Pond does: handles email and messages you first, watches prices, runs errands in your browser, builds dashboar
> L107: - Prompts are kept byte-stable between turns *and across chats* (static system prompt + tools first, per-chat

## 星数曲线

```mermaid
xychart-beta
    title "raspy135/pond 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-13", "2026-12-27", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 5, 9, 10, 10]
```

2026-12-05 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `14d8669904fa` · [字段定义](../../DATASET.md)*
