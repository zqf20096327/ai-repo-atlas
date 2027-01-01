# juliosuas/ghost

⭐ 15 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/juliosuas/ghost) · [官网](https://github.com/juliosuas/ghost) · 个人维护

**为授权 OSINT 自查提供本地案卷工作区与证据溯源管理**

面向授权自查场景的本地 OSINT 案卷工具：从单一目标（用户名、邮箱、电话、域名或照片）运行所选模块，将结果连同范围/授权记录存为 SQLite 案卷，输出带溯源的报告。内置 70 个用户名 HTTP 存在检查，支持邮箱、电话、域名、图像、社交、暗网等模块（后两者默认关闭）。OpenAI 分析为可选，配置 API key 才启用，否则走确定性启发式；提供 CLI、REST API 与 HTML/JSON 报告，PDF 需装 weasyprint 额外依赖，仪表盘 UI 尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 案卷存储与案级授权/范围记录（--authorized/--scope）
- 70 个内置用户名 HTTP 检查；PATH 上有 Sherlock 时可调用扩展覆盖
- OpenAI 相关性分析可选，--no-ai 使用确定性启发式
- ghost doctor 就绪检查，对不安全服务端默认配置失败关闭

## 适用场景

- 对自己账号做授权自查并留存可辩护的案卷
- 把用户名/邮箱/域名等多向量侦察结果统一导出交接
- 需要记录每个发现来源 URL 与执行过程的取证场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: **A local case-file workspace for authorized self-audits — SQLite storage, scope/authorization, and report provenan
> L67: - 🤖 **Optional AI correlation** — OpenAI analysis only when `OPENAI_API_KEY` is set; `--no-ai` uses deterministic h
> L74: - 📄 **Reports** — HTML and JSON always; PDF when the optional `weasyprint` extra is installed

## 星数曲线

```mermaid
xychart-beta
    title "juliosuas/ghost 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-28", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f4955a66de0c` · [字段定义](../../DATASET.md)*
