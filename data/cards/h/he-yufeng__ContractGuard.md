# he-yufeng/ContractGuard

⭐ 156 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/he-yufeng/ContractGuard) · 个人维护 · 中文 README

**给签约者秒级体检合同，输出红旗条款与修改建议**

CLI 形式的合同分析 agent：读取 PDF/DOCX/RTF/TXT/MD 合同，先解析文本并自动识别合同类型，再调用 LLM 将条款分类为红旗、警告、保护条款与缺失保护，生成 A+ 至 F 的公平性评分；同时并行运行确定性法规核对清单，支持中国与加州等辖区的硬性规则校验。结果以 Rich 终端报告呈现，也可导出 Markdown/JSON/HTML。通过 OpenAI 兼容接口接入任意 LLM 提供商。声明为教育工具，不构成法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 条款四分类输出（红旗/警告/保护/缺失保护）与公平性评分（A+~F）
- 确定性法规清单与 LLM 并行校验，支持 cn/us-ca 辖区判定
- 支持 PDF（含 OCR）、DOCX（含修订痕迹）、RTF、TXT、MD 输入
- 任意 OpenAI 兼容 API 接入，含 Ollama 本地私有模式

## 适用场景

- 签约租房/工作合同前扫描红旗与不公平条款
- 审查 NDA 或竞业限制条款的时长与补偿
- 本地 Ollama 模式处理保密合同不上云
- CI/CD 中用 --json 输出批量检查合同文件

## 场景标签

`文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: **ContractGuard** changes that. It's an open-source AI agent that reads every clause of your contract, flags proble
> L130: 3. **Analyze** — The AI agent reviews every clause and categorizes findings into four groups:
> L138: 5. **Verify** — A deterministic statute checklist runs alongside the LLM, checking the rules where a wrong answer 

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/ContractGuard 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-19", "2027-01-02"]
    y-axis "stars" 153 --> 157
    line [154, 155, 156, 156]
```

2026-12-04 154 → 2027-01-02 156（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0340145f04a7` · [字段定义](../../DATASET.md)*
