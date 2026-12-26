# MinhOmega/sochi

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/MinhOmega/sochi) · [官网](https://sochi.annamlabs.com/) · 个人维护

**越南语个人记账应用：iOS 快捷指令自动从银行通知记流水**

基于 Cloudflare Workers + D1 + Workers AI 的个人收支记账 Web 应用（PWA），Google 登录，每账户独立账本。核心机制：iOS 27 快捷指令把 MyVIB、ACB ONE、VietinBank iPay 等银行通知转发到 /api/ingest，解析金额、余额、尾号并防重复记账；同一内容 3 次一致审核后自动分类（可调阈值或关闭），含两级分类、日历、月/年报表、预算预警。限制：仅自动记账需 iOS 27，本地模式不调用 Workers AI 与 Codex，AI 助手每日 20 次。Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iOS 27 快捷指令自动解析银行通知，识别 30 个银行 app 与钱包，去重记账
- AI 记忆：同一内容 3 次一致审核后自动分类，阈值 2–10 可调
- Trợ lý AI 按月度数据回答问题，Codex CLI 容器调用 GPT-OSS 120B 分析
- 隐私机制：仅存 Google 账户哈希，含 OTP/密码的通知被拒收，日志 7 天自删

## 适用场景

- 用 iPhone 快捷指令把银行扣款通知自动记入个人账本
- 管理两级分类与月度预算并在接近限额时收到提醒
- 让 AI 助手回答本月收支数据相关问题
- 在 Android 或旧版 iOS 上手动输入或粘贴通知文本记账

## 场景标签

 · 领域:个人理财/记账工具

## 证据(README 行号)

> L3: Sổ thu chi cá nhân tự ghi từ thông báo ngân hàng. Mở trên điện thoại hoặc máy tính, đăng nhập bằng Google, mỗi tài k
> L19: - **Tự ghi sổ từ thông báo ngân hàng.** Phím tắt SoChi trên iOS 27 gửi thông báo của MyVIB, ACB ONE, VietinBank iPa
> L25: - **Trợ lý AI** trả lời câu hỏi về số liệu tháng (Cloudflare Workers AI).

## 星数曲线

```mermaid
xychart-beta
    title "MinhOmega/sochi 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a9d628bad5ad` · [字段定义](../../DATASET.md)*
