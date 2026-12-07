# teocns/neocursor.nvim

⭐ 81 · Lua · MIT · 推送 2026-12-02 · [GitHub](https://github.com/teocns/neocursor.nvim) · 个人维护

**Neovim 插件：通过 Cursor 官方后端提供 Tab 补全与跳转**

将 Cursor 的 Tab（StreamCpp 后端）接入 Neovim 的插件，提供 ghost text 补全、diff 式行重写、next-edit 预测与光标跳转链。工作方式为 Python sidecar 读取本地已登录 Cursor 桌面应用的会话 token，向 Cursor 私有 API 发起与官方客户端相同的请求，Lua 侧不直接联网。要求 Neovim ≥ 0.10、已安装并登录的 Cursor、PATH 上的 uv；无需 API key 或额外订阅。README 声明该项目为个人使用的互操作性项目，未获 Anysphere 关联，使用 Cursor 未公开 API，可能与其服务条款冲突，当前为 Beta 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用已登录 Cursor 会话，无需 API key 或新账号
- 提供 accept/jump/chain 三合一的 Tab-tab-tab 编辑流
- 逐词部分接受、分层 dismiss、连续拒绝 20 次后暂停被动触发
- 支持 macOS/Linux/Windows，经 OS keychain 解密 3.32+ 加密 token

## 适用场景

- 在 Neovim 中获得 Cursor Tab 风格的下一处编辑预测与跳转
- 重命名字段后用 Tab 逐个跳转到过时调用点并接受重写
- 在 nvim-cmp/blink.cmp 共存配置中使用代码补全

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  Cursor's Tab — the real next-edit model — inside Neovim.
> L188: neocursor doesn't reimplement or retrain a model — it *is* Cursor's Tab, reached
> L198: The sidecar reads your local Cursor session, speaks the exact `StreamCpp` call

## 星数曲线

```mermaid
xychart-beta
    title "teocns/neocursor.nvim 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-12-07"]
    y-axis "stars" 75 --> 82
    line [76, 78, 79, 80, 79, 80, 81, 81]
```

2026-11-07 76 → 2026-12-07 81（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4a75699e867a` · [字段定义](../../DATASET.md)*
