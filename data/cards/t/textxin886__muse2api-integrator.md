# textxin886/muse2api-integrator

⭐ 3 · TypeScript · 推送 2026-12-31 · [GitHub](https://github.com/textxin886/muse2api-integrator) · 个人维护 · 中文 README

**Muse 账号池整合包：OpenAI 兼容 API 与节点创作画布工作台**

把多个 Muse 账号汇成账号池，对外提供 OpenAI 兼容的聊天/生图/生视频接口（/v1/chat/completions、/v1/images/generations、/v1/videos 等），并自带 Vue 3 + Element Plus 的节点式创作画布工作台。账号池支持 cookie 导入、额度水位与健康度调度、额度不足自动换号；模型池统一管理 Muse 内置模型与外部 OpenAI 兼容渠道（多 Key 轮询）。后端 Fastify + TypeScript 单进程，协议直连内核（Noise 加密 WebSocket），数据存 SQLite。提供 Windows/Linux 绿色包、桌面 exe、源码与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1 接口（chat/images/videos/responses/messages）与 MCP 服务
- 多 Muse 账号池调度：额度水位、健康状态、在途并发、自动换号重试
- 节点式创作画布：文本/图片/视频/音频节点拖拽连线、项目自动保存
- 模型池统一管理内置与外部渠道模型，多 Key 权重轮询

## 适用场景

- 把多个 Muse 账号汇成账号池给 Trae/Codex/Cherry Studio 等客户端调用
- 在画布里拖节点连线做图片/视频/音频生成创作
- 统一管理 Muse 模型与第三方 OpenAI 兼容渠道
- 本地或服务器部署一套自用生成 API

## 场景标签

`图像生成` `视频生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: 把多个 Muse 账号汇成一个账号池，对外提供 OpenAI 兼容 API
> L61: 接口地址 `http://127.0.0.1:18610/v1`（部署服务器换你的域名），
> L77: 左侧二级栏点选直达。另有 MCP 服务 `POST /mcp`

## 星数曲线

```mermaid
xychart-beta
    title "textxin886/muse2api-integrator 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ec770a798a6d` · [字段定义](../../DATASET.md)*
