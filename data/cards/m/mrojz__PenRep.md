# mrojz/PenRep

⭐ 6 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mrojz/PenRep) · 个人维护

**自托管渗透测试报告与项目管理平台，集成 Burp Suite 与 AI 分析**

覆盖渗透测试从首个请求到最终报告的流程：通过 Burp Suite 扩展将请求转为带 Burp 风格证据的 findings，按角色记录登录流并由 AI 分析提取会话 token、标记 OTP 步骤；提供一键复测、Web/API/Android/iOS 安全清单（含 AI 判定与证明）、客户仪表盘、DOCX/PDF 报告生成（支持自定义模板），以及供 Claude Code 或 GitHub Copilot 等 agent 通过 MCP 使用的服务端。技术栈为 FastAPI + Next.js + MongoDB，MIT 许可，Docker 或源码部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Burp Suite 扩展：请求转 findings、按角色回放登录流、执行复测与清单
- MCP server 与 agent skill，支持 Claude Code / GitHub Copilot 通过聊天操作
- 一键生成 Word/PDF 报告，OWASP 表与清单结果联动
- 多角色权限体系（Admin/Manager/Pentester/Developer/Viewer）与客户仪表盘

## 适用场景

- 渗透测试团队统一管理 findings、证据与复测记录
- 一键生成可交付客户的渗透测试报告
- 让 AI agent 通过 MCP 协助记录与查询测试结果
- 向管理者展示各客户的漏洞统计与修复进度

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: A self-hosted platform that takes a penetration test from first request to final report, built
> L16: template or the built-in one) is generated in one click. An **MCP server** and agent skill let AI
> L96: - **AI assistant** (GitHub Copilot): draft or improve a finding from a short description, accepting or rejecting ea

## 星数曲线

```mermaid
xychart-beta
    title "mrojz/PenRep 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-21 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `833d683611ee` · [字段定义](../../DATASET.md)*
