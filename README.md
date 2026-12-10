# yangmao-collect

收集薅羊毛与定时领互联网奖励相关的公开项目。

行动路线：先找 → 再验证 → 验证通过再添加 → 再记录。

验证标准：打开项目 README 和链接核对过，链接可用，说明清楚，没有强制绑银行卡、手机号或付费，没有明显恶意内容。

待验证的项目只记在内部，不写入公开 README，避免推荐没测过的东西。

最后更新：2026-12-10

---

## 已验证

### 1. Unify-Sign（聚合签到）

- GitHub：https://github.com/TonyJiangWJ/Unify-Sign
- 网站：无独立官网，项目页即官网
- 说明：聚合多个 APP 签到任务的 Auto.js 脚本，一次配置，自动执行多个 APP 的签到。
- 能领什么：京东京豆、支付宝蚂蚁积分、米哈游原神签到、淘宝淘金币、叮咚买菜积分、饿了么吃货豆、阿里云盘签到等，各 APP 自身的积分/签到奖励。
- 怎么领：安卓手机安装特定版 Auto.js（项目 README 推荐的困鱼版），把脚本放到 /sdcard/脚本/，授予无障碍、悬浮窗、后台运行权限，按 README 的可视化配置设置任务和时间。
- 验证：2026-12-10 打开 README 核对通过。Star 733，Fork 156，最近更新 2026-12-07，仍在维护。
- 注意：仅限安卓，需要 Auto.js 和无障碍权限；各 APP 的签到规则会变，脚本可能失效，使用前请自己确认。

### 2. GithubActionSample（GitHub Actions 免费任务样例）

- GitHub：https://github.com/tech-shrimp/GithubActionSample
- 网站：无独立官网，项目页即官网；视频教程：https://www.bilibili.com/video/BV11e411i7Xx/
- 说明：用 GitHub Actions 免费跑 Python 程序，实现无服务器的免费任务，比如天气推送、薅羊毛、签到。
- 能领什么：以京东签到薅羊毛为例，领京东签到奖励；天气推送是通知类功能。
- 怎么领：Fork 项目，在自己仓库 Settings → Secrets and variables → Actions 里配置 JD_COOKIE 等 Secret，再到 Actions 里修改 cron 执行时间并运行 daily_sign 工作流。
- 验证：2026-12-10 打开 README 核对通过。Star 307，Fork 915，最近更新 2026-12-09，仍在维护。
- 注意：JD_COOKIE 是你自己的京东登录 Cookie，不要发给别人，不要填到不可信的地方；Cookie 会过期，需要定期更新。

### 3. free-for-dev（免费开发者服务清单）

- GitHub：https://github.com/ripienaar/free-for-dev
- 网站：https://free-for.dev
- 说明：收录有免费套餐的 SaaS / PaaS / IaaS 服务清单，面向开发者和运维，1600 多人参与维护。
- 能领什么：各家云服务、API、数据库、CDN、CI/CD、邮箱、域名等服务的免费额度，不是试用 7 天那种，要求免费套餐至少可用一年（按时间计费的除外）。
- 怎么领：打开清单，按分类找你需要的服务，点进去按该服务的免费套餐说明注册使用。
- 验证：2026-12-10 打开 README 核对通过。Star 145251，Fork 15763，最近更新 2026-12-10，仍在维护。
- 注意：免费额度以各服务官网最新说明为准，注册时仍可能需要邮箱验证，部分服务可能要求绑卡，请以官网为准。

---

## 待验证

暂无公开收录的待验证项目。待验证的候选只记在内部，验证通过后才会移到上面的已验证列表。
