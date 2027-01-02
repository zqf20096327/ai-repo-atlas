# yukkcat/gemini-business2api

⭐ 1,332 · Python · NOASSERTION · 推送 2026-05-21 · [GitHub](https://github.com/yukkcat/gemini-business2api) · [官网](https://api.klong.lat) · 个人维护 · 中文 README

**把 Gemini Business 转为 OpenAI 兼容接口的网关服务**

网关服务：将 Gemini Business 能力转换为 OpenAI 兼容接口，内置管理后台，提供多账号调度（轮询、可用性切换、批量管理）、图片生成/编辑、视频生成与文件多模态链路。支持 SQLite/PostgreSQL 存储，提供仪表盘、监控、日志与画廊；v0.3.0 起注册与刷新流程已拆出，刷新能力通过可选的 refresh-worker 外挂接入。通过 Docker Compose 或安装脚本部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容接口，可直接对接 OpenAI SDK / 中间层
- 多账号负载均衡：轮询、可用性切换、批量管理
- 覆盖图片生成/编辑与视频生成的多模态端点
- 管理后台支持账号导入/导出与状态筛选

## 适用场景

- 让仅支持 OpenAI 接口的客户端调用 Gemini Business
- 统一管理多个 Gemini Business 账号的调度
- 通过 API 生成图片与视频

## 场景标签

`模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Gemini Business → OpenAI 兼容 API 网关
> L18: Gemini Business2API 是一个把 Gemini Business 能力转换为 **OpenAI 兼容接口** 的网关服务，内置后台管理面板，适合统一管理账号池、系统设置、图片 / 视频能力与运行状态。
> L26: - OpenAI 兼容接口，可直接对接常见 OpenAI SDK / 中间层

## 星数曲线

```mermaid
xychart-beta
    title "yukkcat/gemini-business2api 星数(近 14 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1331 --> 1339
    line [1333, 1332, 1333, 1332, 1333, 1334, 1335, 1336, 1337, 1338, 1336, 1335, 1332, 1332]
```

2026-12-09 1,333 → 2027-01-02 1,332（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6b16a82fafc8` · [字段定义](../../DATASET.md)*
