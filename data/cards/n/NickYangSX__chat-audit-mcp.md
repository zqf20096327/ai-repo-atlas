# NickYangSX/chat-audit-mcp

⭐ 8 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NickYangSX/chat-audit-mcp) · [官网](https://pypi.org/project/chat-audit-mcp/) · 个人维护 · 中文 README

**给 Agent 检索本地聊天记录并提供完整性证据的 MCP 服务**

以 MCP stdio 服务运行的本地聊天记录解析器，读取用户导出的 QQ CSV/JSON/JSONL 与 Telegram Desktop JSON 文件，向 Agent 提供按时间范围的检索、分页游标与摘要指引。每次查询返回完整性判定字段（EOF、解析错误数、覆盖证明、截断状态），消息保留 ID、时间与发言人；代码路径不发起网络请求，审计日志只记录元数据。当前为实验性脚手架，无平台官方 API 连接器，不做解密或读取客户端数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按时间范围检索聊天记录并返回完整性证据字段（fetch_status/is_truncated/complete_for_requested_scope）
- 代码路径不发起网络请求，审计日志不记录消息正文
- 分页游标绑定来源指纹并带签名，续读时重新计算源文件哈希检测变化
- evidence-mcp 将完整性判定提取为可独立安装的 Python 包

## 适用场景

- 让 Agent 总结导出的 QQ/Telegram 群聊记录并标注消息出处
- 对聊天检索结果要求可验证的完整性证据与可追溯结论
- 本地隐私敏感环境下为 Agent 提供只读聊天数据源

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **面向通用 Agent 的可审计聊天检索 MCP。**给 Agent 查询聊天记录时，同时提供消息来源、请求边界和完整性证据。当前支持用户导出的 QQ CSV/JSON/JSONL，以及 Telegram Desktop JSON
> L25: 插件只读取配置文件，代码路径不发起网络请求；审计日志记录元数据而不记录消息正文。导出文件的本地附件路径会从返回内容中剔除。Agent 主机仍可能把返回文本发送给它配置的模型，用户可以按自己的模型和客户端策略选择使用方式。
> L67: 将下面配置加入支持 MCP stdio 的客户端。将命令路径、导入目录和会话信息替换成实际值：

## 星数曲线

```mermaid
xychart-beta
    title "NickYangSX/chat-audit-mcp 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 6, 8, 8]
```

2026-12-04 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b8d5022debb7` · [字段定义](../../DATASET.md)*
