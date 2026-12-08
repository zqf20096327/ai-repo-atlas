# snoworwind/pocket-harness-ohos

⭐ 3 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/snoworwind/pocket-harness-ohos) · 个人维护 · 中文 README

**把 DeepSeek Harness 编码 Agent 搬进 HarmonyOS 手机的原生壳**

社区维护的非官方项目，将官方 DeepSeek Harness（@deepseek-ai/dsh）嵌入鸿蒙应用：界面复用官方 Web GUI，Agent Loop、工具调用、审批与会话均由官方引擎提供；本项目负责把 Node、Bash、Git、ripgrep、CPython 等针对 aarch64-linux-ohos 交叉编译成原生库随 HAP 分发，并用 libvterm 实现内置终端。仅经 GitHub Release 发布未签名 arm64 HAP，不上架应用市场，用户需自行用调试证书签名安装；不含 MCP 控制台与插件市场。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 Web GUI + @deepseek-ai/dsh 引擎完整移植，不重写界面
- Node/Bash/Git/ripgrep/CPython 等针对 aarch64-linux-ohos 交叉编译，无需 adb/Termux
- libvterm 原生终端（PTY、作业控制）与内置 HTTPS Git、LibreOffice 文档转换
- 针对鸿蒙的运行时补丁：jitless fetch polyfill、TLS CA bundle、附件上传降级

## 适用场景

- 在 HarmonyOS 手机上运行 DeepSeek Harness 编码 Agent
- 移动端执行 Agent 工具调用并查看内置终端输出
- 鸿蒙设备上转换 DOCX/XLSX/PPTX 等文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: 把**官方 DeepSeek Harness** 整个搬进鸿蒙应用：界面就是官方 Web GUI（`dsh --profile web` 的浏览器前端），Agent Loop、工具调用、审批、会话、工作区都由官方 `@deepsee
> L15: |引擎|`@deepseek-ai/dsh` 0.2.2-rc.5（web profile）|
> L40: - **官方 Web GUI**：Agent Loop、工具调用、审批、会话、工作区全部走官方引擎，界面不重写。Web 服务端口跨启动复用（`harness-home/web-port`），重启后能恢复上次会话、侧栏与草稿等客户端

## 星数曲线

```mermaid
xychart-beta
    title "snoworwind/pocket-harness-ohos 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `413bfed6a221` · [字段定义](../../DATASET.md)*
