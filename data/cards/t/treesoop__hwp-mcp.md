# treesoop/hwp-mcp

⭐ 121 · TypeScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/treesoop/hwp-mcp) · [官网](https://github.com/treesoop/hwp-mcp) · 组织维护

**让 Claude/Cursor/ChatGPT 等AI 读取和编写韩文 HWP/HWPX 文档的 MCP 服务器**

面向 MCP 客户端的韩文文档（.hwp/.hwpx）服务器，底层是 rhwp 的 Rust+WebAssembly 格式引擎。提供本地 36 个工具（读取、表格转 Markdown、SVG 渲染、文本/结构/格式写入、新建 .hwpx）并按需暴露 rhwp 的 184 个工具，默认 curated 配置共 51 个，可用 HWP_MCP_PROFILE=full 全开；引擎二进制按缓存/PATH/GitHub Release（SHA256 校验）自动获取。运行需 Node.js 20+，跨 macOS/Windows/Linux，无需安装韩文办公软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 36 个工具 + rhwp 184 个工具，默认 curated 51 个，配置文件切换
- 本地写入工具支持 .hwpx 的文本替换、模板填充、表格/图片/样式编辑；.hwp 写入经由 rhwp 工具完成
- 包含脱敏（redact/sanitize）、间接提示注入检测、隐藏文本检查、断言式批量修改等安全类工具
- 基于 WebAssembly 引擎，无需韩文办公软件，macOS（含 Apple Silicon）可用

## 适用场景

- 用对话方式读取政府/机构发放的韩文 HWP 公文
- 批量填充模板字段生成通知函等文档（邮件合并）
- 将韩文文档转换为 Markdown 或页面 SVG 供分析
- 批量脱敏、清除元数据后再分发韩文文档

## 场景标签

`文档解析` `文档问答` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: `hwp-mcp`은 한컴오피스 문서를 AI 에이전트가 직접 다루도록 해주는 MCP(Model Context Protocol) 서버입니다. **읽기뿐 아니라 텍스트 수정, 템플릿 채우기, 새 문서 생성까지 가
> L31: 요약: **AI 에이전트가 한글 문서를 읽고 쓸 수 있게 해주는 어댑터**입니다. 포맷 처리는 rhwp, 에이전트 연동은 hwp-mcp 가 담당합니다.
> L49: claude mcp add hwp-mcp -- npx -y hwp-mcp

## 星数曲线

```mermaid
xychart-beta
    title "treesoop/hwp-mcp 星数(近 13 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 106 --> 122
    line [107, 108, 109, 110, 113, 114, 115, 116, 117, 118, 120, 121, 121]
```

2026-11-17 107 → 2026-12-16 121（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f75c835c5791` · [字段定义](../../DATASET.md)*
