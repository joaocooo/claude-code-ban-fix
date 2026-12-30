# Claude 封号排障与防封指南｜`Your account has been disabled` 怎么办？

刚付完 Claude Pro 没几天就弹出 **`Your account has been disabled`**？换了个邮箱重新注册，结果不到半天又被封？

这个仓库汇总了目前排查下来最有效的 **止损申诉流程、5 大高危封号雷区自查表**，以及面向 **Claude Code / Cursor / Windsurf / Cline** 开发者的零封号替代方案。

> **免登录快速排查**：[英文报错诊断台 & 省钱算账器](https://www.acyg.cc/tools/?utm_source=github_claude_fix&utm_medium=github) ｜ [Claude API 满血中转专区](https://www.acyg.cc/claude/?utm_source=github_claude_fix&utm_medium=github)

---

## 一、收到 `Your account has been disabled` 后，先做这 3 件事

1. **检查注册邮箱**：Anthropic 通常会发送一封账号禁用通知邮件，里面附带官方申诉入口（也可前往 `support.anthropic.com` 提交工单）。
2. **礼貌申诉一次，别重复轰炸**：简短说明自己是正常开发者/个人学习用途，未使用自动化刷量或违规内容；短时间反复发工单不会加速解封，反而降低通过率。
3. **及时核对扣款账单**：如果刚订阅 Pro 不久即被封禁，留意原支付渠道（Apple App Store 内购或发卡行）是否自动触发退款。相对而言，苹果内购通道在异常封号时更容易申请退费。

---

## 二、为什么换新号重买，大概率还是会再封？

Anthropic 风控并不会只看邮箱，还会综合判断环境关联度：

- **同一条多人共享节点 IP**：风险分高、大量账号共用，极易连坐。
- **同一设备/浏览器指纹**：不清环境直接重注册，系统会秒关联旧号。
- **同一高风险虚拟卡段**：公共虚拟卡 BIN 一旦被标记，新号绑卡即触发二次封禁。

---

## 三、5 大高危封号雷区自查表

| 自查项 | 高危操作（容易封） | 推荐做法 |
| :--- | :--- | :--- |
| **网络节点** | 万人共享低价机房 IP、一天切多个国家 | 固定低共享单一地区节点 |
| **支付方式** | 已被拉黑的公共虚拟卡 BIN、账单地址乱填 | 避开高危卡段，或开发场景改用按量 API |
| **账号注册** | 刚封号就在同浏览器/同指纹下马上开新号 | 止损排查后再操作，别重复硬送 |
| **使用习惯** | 多人共享网页号、脚本高频并发刷量 | 个人独立环境或走官方/合规 API 接口 |
| **客户端场景** | 只需要写代码却硬扛网页端订阅风控 | 直接在开发工具接满血 API 中转额度 |

---

## 四、开发者路线对比：官方网页订阅 vs 满血 API 中转

| 对比维度 | 官方网页订阅（Pro / Max） | 满血 API 中转（$100 额度参考价 ¥120） |
| :--- | :--- | :--- |
| **封号风险** | 对节点与支付卡风控敏感 | 无需维护 Anthropic 官方网页号 |
| **计费方式** | 固定月费，用不完也到期作废 | 按量扣费，灵活控制成本 |
| **适配工具** | 官方网页 / 桌面端 | Claude Code、Cursor、Windsurf、Cline、Cherry Studio 等支持自定义 Base URL 的客户端 |
| **门槛** | 需海外信用卡 / 稳定原生环境 | 免自备外币卡，配置 Base URL + Key 即用 |

---

## 五、Claude Code / Cursor / Windsurf 配置前检查清单

- [ ] 确认客户端支持自定义 API Base URL 与 API Key（切勿将 Key 写入公开仓库）。
- [ ] 配置环境变量或编辑器设置前，备份原配置以便随时回滚。
- [ ] 使用按量 API 后，关注单次任务上下文长度，避免无意义读取超大二进制/构建产物目录浪费额度。
- [ ] 如仍需官方客户端下载入口，请从正版官网进入，避免误下广告仿冒安装包。

---

## 六、延伸阅读与实用工具

- [提示 Your account has been disabled 怎么办？完整申诉与平替攻略](https://www.acyg.cc/guide/claude-account-disabled-fix/?utm_source=github_claude_fix&utm_medium=github)
- [Claude Code 国内怎么用不封号？官方订阅与满血 API 中转对比](https://www.acyg.cc/guide/claude-code-api-relay-guide/?utm_source=github_claude_fix&utm_medium=github)
- [Claude 为什么频繁封号？高危雷区排查与零封号替代方案](https://www.acyg.cc/guide/claude-ban-check-prevent/?utm_source=github_claude_fix&utm_medium=github)
- [AI 省钱算账器 & 英文报错诊断台（免登录）](https://www.acyg.cc/tools/?utm_source=github_claude_fix&utm_medium=github)
- [Claude API 满血中转专区](https://www.acyg.cc/claude/?utm_source=github_claude_fix&utm_medium=github)

> 说明：本仓库仅整理公开排查经验与配置建议，不代表 Anthropic 官方；所有 API Key 请妥善保管，勿提交至 Git。
