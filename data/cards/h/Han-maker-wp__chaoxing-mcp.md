# Han-maker-wp/chaoxing-mcp

⭐ 24 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Han-maker-wp/chaoxing-mcp) · [官网](https://shiyehub.studio/xuexitong/) · 个人维护 · 中文 README

**给学生的学习通 MCP 服务器：让 AI 助手查询作业与课程**

单文件纯 Python 实现的学习通 MCP 服务器，通过 HTTP 直连学习通服务器（不经浏览器），内置逆向完成的 AES-CBC 登录加密流程，提供课程列表、作业状态、作业详情页结构化解析、页面正文读取等只读工具；登录态以 cookie 文件持久化并自动重登，每门课需配置一次 enc 参数。面向学习通学生用户，接入 Claude Desktop、ZCode、Codex 等 MCP 客户端后可用自然语言查询作业。刻意不提供提交作业功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP 直连学习通服务器，实测 36 门课列表 0.3 秒
- AES 登录加密已逆向封装，cookie 持久化并自动重登
- 提供 xt_homework/xt_courses 等只读 MCP 工具与 SSRF 域名限制
- 与 xuexitong-cli-skill 可共享 cookie 与 enc 配置

## 适用场景

- 用自然语言向 AI 助手查询未交作业与截止时间
- 让 AI 每日扫描全部课程提醒快到期作业
- 读取作业详情页的题目要求与提交格式

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: 把这个 MCP 装进你的 AI 助手（Claude Desktop / ZCode / Codex 等都行），然后你只需要说人话：
> L31: |接入 AI 助手|要自己粘代码|基本没有|**标准 MCP 协议，装上就能对话**|
> L39: 4. **就一个文件**。没有 SDK 依赖、没有构建步骤，`server.py` 拖进任何 MCP 客户端配置就能跑。想改？单文件读一遍就会了。

## 星数曲线

```mermaid
xychart-beta
    title "Han-maker-wp/chaoxing-mcp 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-20 21 → 2027-01-01 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d6461fe0a3fb` · [字段定义](../../DATASET.md)*
