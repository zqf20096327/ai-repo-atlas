# dev-formata-io/stof

⭐ 67 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/dev-formata-io/stof) · [官网](https://stof.dev) · 组织维护

**给需要运行外部逻辑的团队：带函数的 JSON 沙箱文档**

Stof 是一种带函数的 JSON 数据格式及其多语言运行时：逻辑与数据放在同一文档中，应用以 Rust、JavaScript/TypeScript、Python SDK 调用文档中的函数，在进程内沙箱执行。默认无文件系统、网络、环境访问，网络可按主机白名单放行，每次调用有时间与内存限制，支持 seal 与 untrusted 解析隔离不可信代码。文档间可带 sha256 校验的固定版本依赖，并可与 JSON/YAML/TOML 互导入导出。适合运行模型或客户编写的规则、过滤与 agent 工具；重计算与常驻服务仍需在宿主语言实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 语法文档内嵌函数，Rust/JS/Python 三语言 SDK 进程内调用
- 沙箱默认无文件系统/网络/环境访问，网络可按主机白名单开放
- 每次调用带默认 2 分钟时间与 256 MB 内存限制，支持 seal 与 untrusted 解析
- 提供单位、类型校验、文档内测试及 JSON/YAML/TOML 互转

## 适用场景

- 让模型或客户提交的定价规则、过滤器、评分逻辑在沙箱里每次请求时运行
- 每个客户一份文档存规则与状态，无需部署即可按客户改变行为
- 配置文件自带校验与计算，仍可导出纯 JSON/YAML/TOML
- 把含逻辑的文档发给浏览器、服务器或 worker 得到相同结果

## 场景标签

 · 领域:编程语言/数据格式与运行时

## 证据(README 行号)

> L81: - **Logic someone else writes.** A model, a user, or a customer gives you rules, filters, transforms, scoring, or
> L82:  agent tools. Check them, test them, and run them in-process on every request.
> L148: **Is it safe to run a document a model wrote?**

## 星数曲线

```mermaid
xychart-beta
    title "dev-formata-io/stof 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-01"]
    y-axis "stars" 62 --> 68
    line [63, 64, 63, 64, 65, 66, 67, 67]
```

2026-10-29 63 → 2026-12-01 67（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7098e64e76ad` · [字段定义](../../DATASET.md)*
