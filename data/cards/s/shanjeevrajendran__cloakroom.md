# shanjeevrajendran/cloakroom

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/shanjeevrajendran/cloakroom) · [官网](https://cloakroom.sh/) · 个人维护

**在 AI 编码代理读取前掩蔽本机密钥与个人数据的工具**

以钩子形式运行在 Claude Code、Codex CLI、Gemini CLI、Cursor 等编码代理的工具调用前后：进入方向用规则加本地小模型识别密钥与 PII，替换为会话内一致的占位符；写出方向在执行前把占位符换回真实值。真实值存于本机加密保险库，密钥放在操作系统密钥库，模型下载外其余数据不出本机。提供 doctor/dashboard/exposure/give/proxy 等命令，支持本地 OCR 检查图片与 PDF。README 同时列明各代理覆盖范围的缺口（如 Cursor 命令行代理部分场景、输入过滤不可改写等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 钩子机制在代理工具调用前后双向替换密钥与 PII 为会话一致占位符
- 加密保险库存本机、密钥置于 OS keystore（Keychain/Credential Manager/Secret Service）
- exposure 命令列出代理曾见过的密钥以提示轮换，give 命令以隐藏输入方式发放密钥
- 自带 held-out 测试基准结果（1,005 项个人细节与 77 组密钥格式）

## 适用场景

- 使用 AI 编码代理时防止 .env 中的密钥进入模型上下文
- 检查旧代理会话中泄露过的密钥并决定轮换
- 代理需要某 API 密钥时通过隐藏输入获取占位符而非明文粘贴
- 把密钥挡在 git 提交之外

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L19: **Cloakroom masks API keys, passwords and personal data on your machine before your AI coding agent sees them, and
> L61: Cloakroom runs as hooks: checks the agent calls before and after each tool call. On the way in, pattern rules plus 
> L91: |File reads, command output, MCP results|✓|✓ · ✗ long-running commands|✓|✓|

## 星数曲线

```mermaid
xychart-beta
    title "shanjeevrajendran/cloakroom 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 13 --> 22
    line [14, 15, 17, 18, 19, 20, 21, 21]
```

2026-12-03 14 → 2027-01-01 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ca552db542c1` · [字段定义](../../DATASET.md)*
