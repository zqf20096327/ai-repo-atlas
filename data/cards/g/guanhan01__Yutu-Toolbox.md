# guanhan01/Yutu-Toolbox

⭐ 14 · Kotlin · Apache-2.0 · 推送 2026-10-10 · [GitHub](https://github.com/guanhan01/Yutu-Toolbox) · [官网](https://github.com/guanhan01/Yutu-Toolbox#readme) · 个人维护 · 中文 README

**手机上的 AI Agent：自然语言调用 100+ 工具操作本机**

安装在 Android 手机上的 AI Agent 应用，主界面为对话窗口，模型通过 function calling 调用内置工具执行设备操作，包括文件读写、应用管理、HTTPS 抓包、APK 反编译、chroot Linux 环境与界面自动化，全部在本机执行。内置 MCP 客户端与 MCP Server，外部 Server 工具需逐个开启，且单 Server 最多注入 40 个工具。提供 11 家模型服务商接入与自定义 OpenAI 兼容端点，API Key 经系统 Keystore 加密存本机。最低 Android 8.0；Linux 环境与部分高权限能力需要 Root 或 Shizuku/无障碍服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 105 个内置工具经 function calling 接入，支持多步链式调用
- 内置 MCP Server 将 31 个只读/低风险工具暴露给外部 AI 客户端
- 本地 VPN + TLS 中间人实现 HTTPS 抓包解密，可导出 HAR/JSON/cURL
- Debian 13 / Alpine 按需 rootfs，附 Python/Node/OpenJDK/JADX 等组件管理

## 适用场景

- 在手机上用自然语言完成 APK 信息查看与反编译分析
- 对自有应用做 HTTPS 抓包调试并导出请求记录
- 在手机 Linux 环境里运行 Python/Node 命令
- 让桌面 AI 助手（如 Claude Desktop）远程操作手机上的只读工具

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L67: 除 AI 之外，每个能力也都有独立的图形界面：
> L69: |模块|内容|
> L34: |工具调用|105 个内置工具经 function calling 接入，调用过程实时显示为可展开的步骤卡片|

## 星数曲线

```mermaid
xychart-beta
    title "guanhan01/Yutu-Toolbox 星数(近 9 点)"
    x-axis ["2026-10-21", "2026-10-29", "2026-11-06", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 15
    line [6, 7, 6, 10, 11, 12, 13, 14, 14]
```

2026-10-21 6 → 2027-01-01 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `00bf492a5c20` · [字段定义](../../DATASET.md)*
