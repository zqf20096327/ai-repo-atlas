# PerryLink/dsh-lsp-actions

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-lsp-actions) · [官网](https://www.npmjs.com/package/dsh-lsp-actions) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供 LSP 动作工具集的社区插件**

面向 DeepSeek Harness 的插件，把诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名八类 LSP 动作接入真实语言服务器（typescript-language-server、gopls、pyright、rust-analyzer 等）。动作优先走官方 ctx.lsp seam，缺席或旧版时回落内置 stdio 客户端；默认只读，格式化与重命名需 enableWriteTools 并经官方 fs/write-intent 与沙箱审批。另提供冻结版本的编辑器 JSON-RPC action 协议与纯 UI 的 VS Code 扩展示例。通过 dsh plugin 命令安装（git/npm/tarball 三通道）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个 lsp_* 工具，默认仅注册五个只读工具
- 写操作走官方 fs/write-intent waterfall 与沙箱审批，默认只读
- 编辑器 action 协议 v1：版本冻结、只做加法演进、稳定错误码
- 结果条数、字符数、字节数与超时均有上限，服务器进程按需懒启动

## 适用场景

- 让 agent 在编码时读取真实语言服务器的诊断与补全反馈
- VS Code 等编辑器经 lsp.actions.* 协议复用插件能力而不自实现 LSP
- 在只读权限预设下安全地提供代码分析类工具

## 场景标签

 · 领域:开发者工具/编程助手基础设施

## 证据(README 行号)

> L9: **让 agent 在真实语言服务器上写代码、改代码——诊断、格式化、补全、代码动作、符号、签名、内联提示与重命名一步到位。**
> L42: `dsh-lsp-actions` 把 agent 写代码时最需要的那圈反馈接到真实语言服务器上：诊断、格式化、补全、代码动作、符号、签名提示、内联提示与重命名，全部由你 IDE 正在用的那些服务器（`typescript-lan
> L87: 本插件**只补齐动作面**：导航仍由官方 `ctx.lsp` seam 提供，动作在 seam 缺席、版本过旧或该文件没有 provider 时回落到插件自带的最小 stdio 客户端。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-lsp-actions 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 43, 44, 45, 44, 44]
```

2026-11-23 42 → 2026-12-22 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b2c5d5b2ce98` · [字段定义](../../DATASET.md)*
