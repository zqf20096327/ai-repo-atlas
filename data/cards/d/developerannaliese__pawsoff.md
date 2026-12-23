# developerannaliese/pawsoff

⭐ 4 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/developerannaliese/pawsoff) · [官网](https://pawsoff.mdkt.dev) · 个人维护

**本地 PII 脱敏网关：控制 AI 编码工具能读什么数据**

面向使用 AI 编码工具的开发者的本地隐私防护工具：通过一个策略文件（.pawsoff.yml）控制 AI 工具对文件的读取与编辑权限，在数据离开本机前对 16 类 PII（覆盖 5 个司法辖区）做本地脱敏。提供四种集成机制：hooks 拦截文件读写（fail-closed）、MCP 服务器供按需扫描脱敏、localhost HTTP 代理剥离 API 流量中的真实数据、透明 TLS 代理捕获绕过代理设置的工具；AI 返回占位符后在本地换回真实值。需 Node.js 18+，零外部依赖，全部本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 类 PII 检测覆盖 5 个辖区，含校验和验证防误报
- hooks/MCP/HTTP 网关/透明 TLS 代理四种拦截机制
- 基于 Tesseract 与 macOS Vision 的图片 OCR 扫描
- GitHub Action 检测 AI 提交并校验审计日志哈希链

## 适用场景

- 使用 Claude Code/Cursor 时防止敏感代码与个人数据外发
- 在 CI 中检查 AI 写入的变更是否触碰受保护文件
- 按策略对文件设置 ai_read/ai_edit 级别的访问控制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: - **One policy file** controls what AI tools can read and edit
> L60: PawsOff sits between your code and every AI tool. **Hooks** intercept file reads and edits before the AI sees them,
> L158: **Free** — everything. Hooks, gateway, transparent proxy, redaction (16 types), fake mode, local AI model, audit l

## 星数曲线

```mermaid
xychart-beta
    title "developerannaliese/pawsoff 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `9a74a3788048` · [字段定义](../../DATASET.md)*
