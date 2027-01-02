# Xpropel/Pi-Remote

⭐ 350 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Xpropel/Pi-Remote) · 组织维护 · 中文 README

**为 pi 编码代理提供手机/浏览器远程查看与控制的镜像工具**

通过 pi 的官方扩展 API 附加到本机运行的 pi 会话，把输出、思考、工具调用与 diff 实时镜像到浏览器、Android 或 iOS 客户端；用户可在远程端读取回复、回答模型提问、批准工具调用、切换模型、运行命令与启动新会话。架构分同步扩展、设备守护进程、自托管 relay 服务器与 React Web UI 四部分，端到端加密，支持断线增量追赶、会话归档文件预览与六种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 经 pi 官方扩展 API 附加，不修改 pi 源码、不接管终端
- 远程应答 ask_user 提问与工具审批，支持排队与追问
- Android Live Updates 与 iOS 灵动岛实时任务状态
- 内置云端语音转文字（DashScope/DeepSeek ASR/自定义提供商）与按住说话

## 适用场景

- 在手机上远程查看并回复家中/服务器上运行的 pi 会话
- 出门时回答模型的提问并批准工具调用
- 跨多台主机通过二维码配对到一个 relay 统一管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30: Pi-Remote attaches to a running pi session through pi's official extension API. It never modifies pi's source code 
> L32: > **Relationship to pi**: Pi-Remote is a companion tool built for pi, Earendil's terminal coding agent, using pi's 
> L98: |Component|Location|Role|

## 星数曲线

```mermaid
xychart-beta
    title "Xpropel/Pi-Remote 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 337 --> 351
    line [338, 339, 340, 342, 343, 341, 342, 343, 345, 347, 349, 350, 350]
```

2026-12-03 338 → 2027-01-02 350（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `5ac1ed24b91e` · [字段定义](../../DATASET.md)*
