# binkljinokef/strix

⭐ 573 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/binkljinokef/strix) · [官网](https://binkljinokef.github.io/strix/) · 个人维护 · 中文 README

**给应用开发者的自主 AI 渗透测试工具，找漏洞并给修复**

Strix 以多 Agent 协作方式执行渗透测试：一个规划 Agent 带多个 worker Agent 运行扫描、探测与验证工具，每条漏洞发现须附可复现 PoC 证据与修复建议。扫描目标覆盖本地目录、GitHub 仓库、URL、OpenAPI/Swagger 文件与 Postman 集合。运行依赖 Docker 沙箱与用户自备的 LLM API key；提供 `strix view` 实时面板查看发现、Agent 地图与历史运行。以 PyPI 包 strix-agent 与 git clone 源码方式分发，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规划 Agent + worker Agent 的多 Agent 协作渗透测试
- 每条漏洞附可复现 PoC 与修复建议
- 多目标：本地目录/GitHub 仓库/URL/OpenAPI/Postman 集合
- Docker 沙箱本地运行，自备 LLM key

## 适用场景

- 上线前对本地代码或 GitHub 仓库做自主漏洞扫描
- 对线上站点和 OpenAPI/Postman 定义的接口做渗透测试
- 用实时面板跟踪 Agent 运行与漏洞发现

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: # strix · AI 渗透测试工具（自主 AI 黑客）
> L15: Strix 是**自主 AI 渗透测试**：一个规划 Agent 带着一群 worker Agent 真正跑工具（扫描、探测、验证），
> L22: - **本地运行**：Docker 沙箱 + 你自己的 LLM key

## 星数曲线

```mermaid
xychart-beta
    title "binkljinokef/strix 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 556 --> 574
    line [557, 558, 573, 573]
```

2026-12-26 557 → 2027-01-01 573（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `70e3b0c009e0` · [字段定义](../../DATASET.md)*
