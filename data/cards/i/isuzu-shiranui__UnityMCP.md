# isuzu-shiranui/UnityMCP

⭐ 400 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/isuzu-shiranui/UnityMCP) · [官网](https://unity-mcp.shiranui-isuzu.dev/en/) · 个人维护

**让 AI agent 或终端通过 MCP 直接驱动 Unity Editor 的框架**

Unity Editor 自身作为 MCP 服务器，通过 Streamable HTTP 端点（127.0.0.1 + bearer token）暴露 114 件工具，无需额外常驻进程或 Node/Python/.NET 运行时。工具覆盖诊断、场景/资产/Prefab 编写、渲染（GPU 读回、差分对比、性能统计）、Timeline/Recorder、构建、C# 代码片段执行与输入模拟，一次调用对应一次 Undo。配套的原生 CLI（isuzu-unity-cli）走与 MCP 相同的代码路径，并提供 setup 命令为各 agent 客户端安装技能。要求 Unity Editor 2022.3+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Editor 内嵌 MCP 服务器，无第二进程，全请求 bearer token 认证
- 114 件工具：诊断/编写/渲染/Timeline/构建/C# 执行/输入模拟
- [McpTool] 属性一步定义工具，JSON Schema 自动生成
- 渲染诊断以数值与 GPU 统计输出而非截图

## 适用场景

- 让 Claude Code 或 Cursor 直接操作 Unity Editor 完成场景编辑与调试
- 用 CLI 脚本批量执行编译验证与测试
- 以数值化工具诊断渲染管线与 shader 问题
- VRChat 项目通过 VPM 仓库（VCC/ALCOM）安装使用

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Unity Editor 自身が MCP サーバーです。別プロセスは起動しません。MCP クライアントは、Editor が公開する Streamable HTTP エンドポイント `http://127.0.0.1:<port>/
> L130: ツール一覧 には 114 件のツールがあります。この数には、Timeline / Recorder / Test Framework のパッケージがあるときだけ現れる条件付きのツールを含みます。
> L132: 診断（コンソール、`Editor.log`、コンパイル状態、テスト、シーンヒエラルキー、アセットの読み取り）、オーサリング（GameObject・コンポーネント・アセット・シーン・Prefab・Animator Controll

## 星数曲线

```mermaid
xychart-beta
    title "isuzu-shiranui/UnityMCP 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 342 --> 405
    line [347, 348, 350, 351, 352, 354, 387, 400, 400]
```

2026-12-03 347 → 2027-01-02 400（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a03cc3b9ec43` · [字段定义](../../DATASET.md)*
