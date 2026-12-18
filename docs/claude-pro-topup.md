# Claude Pro 充值：Pro、Max、Ultra 选哪档，怎么开到自己账号

最后核对：2026-12-18

> **利益相关**：本仓库由 [PlusDodo](https://plusdodo.com/?utm_source=github&utm_medium=repo&utm_campaign=topup_checklist) 维护，我们自己做 AI 会员代充，和 Anthropic 没有隶属或合作关系。下面的判断方法对任何一家都适用。

## 三档怎么选

按 [Claude 定价页](https://claude.com/pricing) 整理（2026-12-12 核对）：

| 档位 | 用量 | 适合 |
|---|---|---|
| Pro | 有每 5 小时限额和每周限额 | 日常聊天、写作，偶尔用 Claude Code |
| Max（5x） | 每 5 小时和每周用量都是 Pro 的 5 倍 | 每天写代码，Pro 经常撞上限 |
| Ultra（原 Max 20x） | 每周用量是 Pro 的 10 倍，已核实的账号没有 5 小时限额 | 长时间跑 Claude Code、多任务并行 |

三档都能用 Claude Code，网页、桌面端和 Claude Code 共用同一份额度。拿不准就先开 Pro，不够再升。可以用 [Claude 套餐选择器](https://plusdodo.com/tools/claude-plan-picker?utm_source=github&utm_medium=repo&utm_campaign=topup_checklist) 对一下。

## 三种开通方式

| | 自己在官方付款 | 代充 | 成品号 |
|---|---|---|---|
| 会员开在哪 | 你自己的账号 | 你自己的账号 | 卖家给的另一个账号 |
| 你要准备什么 | 官方结账页接受的付款方式 | 能正常登录的 Claude 账号 | 不需要已有账号 |
| 原来的项目和对话 | 还在 | 还在 | 新号，没有 |

能在官方直接付款，就直接付。

## 找代充之前

1. 对照 [付款前 7 个问题](../README.md#付款前7-个问题) 问一遍卖家。
2. 确认要开的账号邮箱，下单时写对。
3. 密码、邮箱验证码，谁要都不给。

## 付款之后

- 登录说好的那个账号，在设置里看套餐是不是你买的那一档。
- Claude Code 里用 `/status` 看当前是用订阅登录还是 API Key，以及额度还剩多少。系统里设了 `ANTHROPIC_API_KEY` 的，Claude Code 会优先走 API Key 计费，不用订阅额度。
- 中途掉了会员，带上订单号找卖家；官方渠道买的，找 Anthropic 官方支持。

## PlusDodo 的做法

Pro、Max、Ultra 都可以充到你自己的账号，不要密码；也有独享成品号。付款后加客服微信，由客服带你开通，质保订阅 30 天。详见 [Claude 代充](https://plusdodo.com/claude?utm_source=github&utm_medium=repo&utm_campaign=topup_checklist)。
