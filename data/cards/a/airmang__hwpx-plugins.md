# airmang/hwpx-plugins

⭐ 38 · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/airmang/hwpx-plugins) · [官网](https://airmang.github.io/python-hwpx/) · 个人维护

**让 AI 代理用自然语言处理 HWPX 文档的技能插件包**

python-hwpx 项目官方维护的第一方代理技能（skill）仓库：通过 SKILL.md 决策树让 Claude Code、Codex、Cursor、OpenClaw、Hermes 等代理按请求性质自行选择脚本与 MCP 工具，以纯 Python 引擎读写、填充、生成、修复 HWPX/HWP 文档。按宿主环境提供不同捆绑包：Claude Code 用 uv 运行锁定版本运行时，claude.ai/ChatGPT 聊天路径改用内置引擎副本，需环境提供 lxml/pydantic。限制包括 .hwp 仅可读、加密/DRM 文档无法打开。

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

- SKILL.md 决策树让代理自动选择脚本与 MCP 工具
- 纯 Python 引擎处理 HWPX：读取、表单填充、生成、mail merge、修复
- 按宿主差异化捆绑：MCP 路径（uv）与离线内置引擎路径并存
- 版本锁定与验证坐标机制（HWPX_STACK_CHANNEL=verified）

## 适用场景

- 通过自然语言让代理提取 HWPX 文档全文（含表格、脚注）
- 保持格式不变地填充表单字段并生成新文件
- 为需要页眉、页码的公文类文档组装新文件
- 修复在韩文字处理软件中无法打开的 HWPX 文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  python-hwpx 프로젝트가 직접 유지보수하는 first-party HWPX 에이전트 스킬
> L27: |🎯|`hwpx-plugins`|에이전트가 알맞은 도구를 고르도록 돕는 플러그인/스킬 번들|
> L143: - **MCP 서버 동봉 배선** — 호스트별 MCP 설정과 런처가 포함되어 스킬과 도구가 한 번에 로드

## 星数曲线

```mermaid
xychart-beta
    title "airmang/hwpx-plugins 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-30", "2026-12-07"]
    y-axis "stars" 33 --> 39
    line [34, 36, 37, 38, 38]
```

2026-11-07 34 → 2026-12-07 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `bc429e326005` · [字段定义](../../DATASET.md)*
