# abcabc354/zhongzhuancha-relay-audit

⭐ 13 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/abcabc354/zhongzhuancha-relay-audit) · [官网](https://zhongzhuancha.com/) · 个人维护 · 中文 README

**AI 中转站可用性审计 CLI：检测协议面是否可用**

面向 OpenAI 兼容中转站的审计工具（Python 3.11+，MIT，public alpha），是「中转查」导航评测站的 audit-only 工具。工作流为探测 /responses 端点，不支持则回退 Chat-only；主分考察稳定性、对话、能力、目录四个维度，协议契约、错误码与包装写入附录作证据。明确边界：不认证底层型号身份、不排除同门型号替换、不采集 API key 与真实报告。支持 PyPI 安装与源码安装，保留旧 relay-audit 系列命令并推荐新的 zzc-* 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 探测 /responses 端点，不支持时自动回退 Chat-only
- 主分四维（稳定性/对话/能力/目录），协议证据分离到附录
- 不写入 API key、证据或真实报告的 audit-only 设计
- 保留旧 relay-audit/relay-inspect 等命令兼容

## 适用场景

- 接入中转站前检查 Responses/Chat 接口是否可用
- 检测流式、工具调用、结构化输出、视觉是否正常
- 核查目录中列出的型号能否真实调用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7:  给 OpenAI 兼容中转做一次“能不能用、协议面是否像官方”的体检。
> L29: 这个仓库是它的 **clean audit-only** 工具：只回答“能不能用、协议面是否像官方”，不认证型号身份。
> L32: - 主分只看稳定性、对话、能力、目录；

## 星数曲线

```mermaid
xychart-beta
    title "abcabc354/zhongzhuancha-relay-audit 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `018ab89e9e99` · [字段定义](../../DATASET.md)*
