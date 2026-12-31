# levent-dogan/zcode-nvidia-nim-fix

⭐ 13 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/levent-dogan/zcode-nvidia-nim-fix) · 个人维护

**本地 OpenAI 兼容代理：让 ZCode/OpenCode 接入 NVIDIA NIM**

运行于 Windows 的本地 Chat Completions 代理，监听 127.0.0.1:18787，为 NVIDIA NIM 提供 OpenAI 兼容端点。起因是 ZCode 请求 GLM 5.2 时上游拒绝 extra_body 字段返回 400，代理通过剥离不支持字段做请求清洗。支持三种密钥模式：Pool（本地私有凭据+最多 6 把 NVIDIA 密钥轮换、401/403 隔离）、Client（每客户端直用真实密钥）、Env（进程环境单一密钥），并提供请求队列、SSE 流式转发、缓存模型目录及 OpenCode 配置中的模型同步。仅实现 Chat Completions 与模型列表，不含 Embeddings/图像/音频 API。无第三方运行时依赖，需 Python 3.10+ 与至少一把 NVIDIA API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种密钥模式：Pool 轮换、Client 分键、Env 单键，401/403 密钥隔离
- 请求清洗：移除上游不支持的 extra_body 等字段，保留消息与结构化工具调用
- OpenCode 模型同步：从 NVIDIA 公开目录刷新模型并写入配置，修改前自动备份
- JSON/SSE 流式转发与每密钥 FIFO 请求队列

## 适用场景

- 让 ZCode/OpenCode 通过自定义 OpenAI 兼容端点调用 NVIDIA NIM 模型
- 多个本地项目共享一组 NVIDIA API key 并自动轮换
- 绕开客户端发送的不兼容请求字段导致的 HTTP 400

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: `zcode-nvidia-nim-fix` is a Windows-friendly, local OpenAI-compatible Chat Completions proxy for NVIDIA NIM. It work
> L20: The proxy removes unsupported request fields, preserves messages and structured tool calls, and forwards JSON or SS

## 星数曲线

```mermaid
xychart-beta
    title "levent-dogan/zcode-nvidia-nim-fix 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f5cab8f0f637` · [字段定义](../../DATASET.md)*
