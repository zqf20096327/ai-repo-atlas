# airmang/python-hwpx-automation

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**给 AI agent 读写 HWPX 文档能力的 MCP 服务器与 Python 库**

面向韩国行政/教育场景的 HWPX（OWPML, KS X 6101）文档自动化包：通过名称标签定位填表、邮件合并批量生成证书、Markdown/JSON 规格编译成含甘特图与预算表的 HWPX、格式规则检查与预览。以 python-hwpx 引擎为底座构建，提供 hwpx CLI、MCP 服务器及 Claude Code·Codex·claude.ai·ChatGPT 插件，代理在副本上工作并经 SavePipeline 安全门校验写入。无需安装Hancom Office 即可运行，但文档中的字体文件不随包分发，PDF 渲染需本机装有 Hancom。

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

- 名称标签定位的表单填充，三步字节保留事务（分析→填充→验证）
- MCP 服务器提供读取/编辑/校验/生成工具，含小型本地模型的 minimal 配置
- CSV·Excel 邮件合并批量生成证书与通知文件
- SavePipeline 门与 capability handshake 的 fail-closed 写入校验

## 适用场景

- 机构发来的申请表保留原版式只填数值
- 会议记录转成公文格式报告
- 用名单批量生成获奖证书
- 发送前检查文档中的个人信息与公文格式

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L52: 에이전트는 원본 대신 사본에서 작업하고, raw XML을 직접 만지는 대신 검증된 MCP 도구만 호출하며, 저장할 때마다 python-hwpx의 안전 게이트를 통과합니다.
> L58: 이 패키지는 그 위에서 실무 자동화(양식 채우기·메일 머지·보고서 생성·미리보기·한컴 렌더)와 AI 에이전트 연동을 맡습니다.
> L64: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-17"]
    y-axis "stars" 68 --> 73
    line [69, 70, 71, 72, 72]
```

2026-11-18 69 → 2026-12-17 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `faa62fe625fb` · [字段定义](../../DATASET.md)*
