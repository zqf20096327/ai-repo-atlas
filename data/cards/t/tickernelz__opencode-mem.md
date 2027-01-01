# tickernelz/opencode-mem

⭐ 1,995 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**给 OpenCode 编码 agent 提供跨会话持久记忆的插件**

OpenCode 插件，为 AI 编码 agent 提供持久记忆：会话空闲时由后台 AI 请求抽取项目记忆，检索时将相关记忆与用户画像注入模型上下文。存储采用内嵌 Turso 数据库的向量检索（精确余弦距离），无需独立向量库；支持 12+ 本地 CPU 嵌入模型或 OpenAI 兼容嵌入 API；带凭证脱敏、加密、导出/备份同步与 Web UI。需 OpenCode v2 与 Bun 运行环境；musl Linux 与 Intel Mac 无数据库绑定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话空闲自动抽取记忆，检索时注入模型上下文
- 内嵌 Turso 向量检索，无需独立向量数据库
- 12+ 本地 CPU 嵌入模型，无 GPU 需求
- 凭证脱敏、<private> 标签与可选静态加密

## 适用场景

- 让编码 agent 在多次会话间保留项目上下文
- 跨项目沉淀个人偏好与工作流画像
- 多设备间备份或同步 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L19: - **Intelligent prompt-based memory extraction (auto-capture):** when a session goes idle, a background AI request 
> L116: For OpenCode v2, add the package to the native `plugins` list:

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1901 --> 2003
    line [1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944, 1945, 1948, 1950, 1952, 1956, 1961, 1967, 1970, 1972, 1975, 1979, 1983, 1991, 1990, 1995]
```

2026-12-03 1,909 → 2027-01-01 1,995（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fce2d079ea78` · [字段定义](../../DATASET.md)*
