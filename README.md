# yangmao-collect

收集薅羊毛与定时领互联网奖励相关的公开项目。

行动路线：先找 → 再验证 → 验证通过再添加 → 再记录。

验证标准：打开项目 README 和链接核对过，链接可用，说明清楚，没有强制绑银行卡、手机号或付费，没有明显恶意内容。

待验证的项目只记在内部，不写入公开 README，避免推荐没测过的东西。

最后更新：2026-12-16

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

### 4. zyqinglong（青龙面板薅羊毛脚本库）

- GitHub：https://github.com/linbailo/zyqinglong
- 网站：无独立官网，项目页即官网
- 说明：青龙面板薅羊毛脚本库，收录多个 APP 的签到、领券脚本，订阅配置和各脚本用途在 README 里写清楚了。
- 能领什么：塔斯汀、T3 出行、霸王茶姬、顺丰、得物、美团、饿了么、滴滴、mt 论坛等签到/领券奖励，各 APP 自身的积分和优惠券。
- 怎么领：自备青龙面板，按 README 的订阅配置拉取脚本，再填入各 APP 自己的 Cookie，按脚本说明设置定时任务。
- 验证：2026-12-11 打开 README 核对通过。Star 1920，Fork 220，最近更新 2026-12-10，仍在维护。无绑卡、手机号或付费要求。
- 注意：需自备青龙面板和各 APP 自己的 Cookie，Cookie 不要发给别人、不要填到不可信的地方；部分脚本引用其他作者仓库；README 含一个第三方网盘链接（抓包工具下载），不要从不明网盘下载工具。

### 5. daidai-panel（呆呆面板，定时任务管理）

- GitHub：https://github.com/linzixuanzz/daidai-panel
- 网站：演示站 https://linzixuanzz.github.io/daidai-panel/
- 说明：轻量定时任务管理面板，类似青龙，Docker 部署，自托管免费。
- 能领什么：本身是定时任务管理工具，用来定时跑签到、领券等脚本，间接领各平台的签到奖励。
- 怎么领：用 Docker 在自己的服务器或电脑上部署，按 README 说明配置定时任务和脚本。
- 验证：2026-12-11 打开 README 并实际打开演示站核对通过，演示站可访问、显示 v4.0.7。Star 720，Fork 85，最近更新 2026-12-10，最新稳定版 v4.0.7。无绑卡、手机号或付费要求。
- 注意：不要在演示站填真实 Cookie 或密码，敏感信息只填自己的面板。

### 6. DailyCheckIn（多平台每日签到）

- GitHub：https://github.com/Sitoi/dailycheckin
- 网站：教程站 https://sitoi.github.io/dailycheckin/
- 说明：基于 Docker / 青龙面板 / 群晖 / 本地的每日签到脚本，支持多账号、多平台通知和定时任务，README 里有每个任务的运行状态表。
- 能领什么：全民 K 歌鲜花、有道云笔记存储空间、百度贴吧签到、Bilibili 经验和银瓜子、V2EX 铜币、AcFun 香蕉、爱奇艺抽奖、阿里云盘签到会员和空间、什么值得买签到抽奖等，各平台自身的签到奖励。
- 怎么领：按教程站说明用 Docker、青龙面板、群晖或本地部署，填入各平台自己的 Cookie，设置定时任务。
- 验证：2026-12-12 打开 README 并实际打开教程站核对通过。Star 8787，Fork 1347，最近更新 2026-12-11，仍在维护。无绑卡、手机号或付费要求。
- 注意：需要各平台自己的 Cookie，不要发给别人、不要填到不可信的地方；部分任务状态以 README 状态表为准，脚本可能随平台规则变化失效。

### 7. smzdm_script（什么值得买签到脚本）

- GitHub：https://github.com/hex-ci/smzdm_script
- 网站：无独立官网，项目页即官网
- 说明：什么值得买（smzdm）青龙面板自用脚本，支持 App 端每日签到、每日任务和抽奖，环境变量说明写得很细。
- 能领什么：什么值得买签到奖励、每日任务和抽奖的碎银子等。
- 怎么领：自备青龙面板，按 README 拉库命令订阅脚本，抓包取得自己的 SMZDM_COOKIE 填入青龙环境变量，设置执行时间。
- 验证：2026-12-12 打开 README 核对通过。Star 1650，Fork 207，最近更新 2026-12-11，仍在维护。无绑卡、手机号或付费要求。
- 注意：需要抓包获取自己的 Cookie，不要发给别人；作者明确提示使用脚本可能导致账号临时或永久封禁，请自行评估；README 里的第三方推广链接与脚本本身无关，不要轻信。

### 8. QL Script Hub（青龙面板签到脚本集合）

- GitHub：https://github.com/agluo/ql-script-hub
- 网站：无独立官网，项目页即官网
- 说明：青龙面板自动化签到脚本集合，涵盖多个平台签到和监控，每个脚本有单独说明，统一配置格式。
- 能领什么：顺丰速运、什么值得买、阿里云盘、恩山论坛、NodeSeek、夸克网盘、百度贴吧、NGA 论坛、天翼云盘、塔斯汀汉堡等签到奖励。
- 怎么领：自备青龙面板 2.10+，在订阅管理里添加仓库地址拉取脚本，按 README 配置各平台自己的 Cookie 等环境变量。
- 验证：2026-12-12 打开 README 核对通过。Star 644，Fork 108，最近更新 2026-12-11，仍在维护。无绑卡、手机号或付费要求。
- 注意：需要各平台自己的 Cookie，不要发给别人、不要填到不可信的地方；通知用的机器人 Token 同样不要外泄。

### 9. ZaiZaiCat-Checkin（多平台每日签到，2026-12-13 新增验证通过）

- GitHub：https://github.com/Cat-zaizai/ZaiZaiCat-Checkin
- 网站：在线文档 https://cat-zaizai.github.io/ZaiZaiCat-Checkin-Docs/
- 说明：自用每日签到脚本集合，适配青龙与本地运行，支持多账号、统一推送和随机延迟，README 有各平台可用性状态表。
- 能领什么：顺丰速运签到积分、恩山/看雪论坛签到、上海杨浦积分、华润通签到积分、鸿星尔克签到积分、WPS 任务/天天领福利、什么值得买签到等，各平台自身奖励。
- 怎么领：自备青龙面板或本地环境，按在线文档 clone 项目到青龙 scripts 目录，在 config/token.json 填各平台自己的账号/Cookie，设置定时任务。
- 验证：2026-12-13 打开 README 并实际打开在线文档核对通过，文档站可访问、内容与 README 一致。Star 544，Fork 84，最近更新 2026-12-12，仍在维护。无绑卡、手机号或付费要求。
- 注意：需填各平台自己的 Cookie/Token，不要发给别人、不要填到不可信的地方；作者说明大量代码由 AI 辅助编写，使用前请自己确认；状态表里标记不可用的脚本不要用。

### 10. WorkBuddy Daily（WorkBuddy 成长中心签到脚本，2026-12-14 新增验证通过）

- GitHub：https://github.com/L0NE-6/WorkBuddy-Daily
- 网站：WorkBuddy 官网 https://www.workbuddy.ai/
- 说明：WorkBuddy 成长中心全能签到脚本，单文件 Python 自包含，支持青龙面板、GitHub Actions 和本地运行；自动完成国内版签到、成长任务与奖励回读，国际版完成每日活跃链并只读核对任务状态，输出中文报告并多渠道推送。
- 能领什么：WorkBuddy 成长中心签到与成长任务的积分/奖励、自动补领待领奖励；国际版每日活跃奖励以官网任务为准。
- 怎么领：自备青龙面板或 GitHub Actions，按 README 部署脚本，用官方登录工具以自己的账号登录取得刷新令牌，填入环境变量后设置定时任务。
- 验证：2026-12-14 打开 README 核对通过，并实际打开官网 https://www.workbuddy.ai/ 确认加载正常（标题 WorkBuddy - AI Agent for Everyday Office Work）。Star 831，Fork 336，最近更新 2026-12-13，仍在维护，open issue 0。脚本官方版永久免费，无绑卡、付费要求。
- 注意：登录工具需用自己手机号接收验证码登录自己的 WorkBuddy 账号取令牌，令牌不要发给别人、不要填到不可信的地方；只从官方仓库或 Releases 下载（附 SHA256 校验），任何收费的"内部版/代部署"都是假的，作者已明确警告；脚本自动化可能随平台规则变化失效，使用前请自己确认。

### 11. checkinpanel（定时面板签到盒，2026-12-15 新增验证通过）

- GitHub：https://github.com/OreosLab/checkinpanel
- 网站：无独立官网，项目页即官网
- 说明：运行在 elecV2P / 青龙等定时面板的签到脚本合集，也支持系统环境运行，用 check.toml 统一配置各平台账号，支持多渠道通知推送。
- 能领什么：AcFun、Bilibili、天翼云盘、什么值得买、百度贴吧、V2EX、微博、WPS、有道云笔记、网易云音乐、小米运动、海底捞、恩山论坛、NGA 等各平台自身的签到奖励，平台清单以 check.sample.toml 为准。
- 怎么领：自备青龙或 elecV2P 面板，按 README 拉取仓库，下载 check.sample.toml 改名为 check.toml，抓包填入各平台自己的 Cookie 后放入指定目录，设置定时任务。
- 验证：2026-12-15 打开 README 并打开 check.sample.toml 核对平台清单与配置方式通过。Star 1392，Fork 327，最近更新 2026-12-15，仍在维护。无绑卡、付费要求。
- 注意：需填各平台自己的 Cookie，个别平台配置里有账号密码字段，只填自己的面板、不要发给别人；配置里含"机场签到"等条目，不需要的不要填；脚本可能随平台规则变化失效，使用前请自己确认。

### 12. TiebaSignIn-1（贴吧签到助手，2026-12-15 新增验证通过）

- GitHub：https://github.com/LuoSue/TiebaSignIn-1
- 网站：无独立官网，项目页即官网
- 说明：百度贴吧自动签到助手，用手机端接口，靠 GitHub Actions 每天自动签到，不需要自己的服务器，签到结果可推送到企业微信群。
- 能领什么：百度贴吧每日签到经验（手机端接口经验更多）。
- 怎么领：Fork 项目到自己账号，在仓库 Secrets 里添加自己的 BDUSS（网页登录贴吧后在浏览器 Cookie 里取），开启 Actions 并首次手动运行，之后每天早上 6:30 自动签到。
- 验证：2026-12-15 打开 README 并核对 .github/workflows/tieba.yml 通过（定时 22:30 UTC = 北京时间 6:30，BDUSS 从 Secrets 读取，带工作流保活）。Star 309，Fork 900，最近更新 2026-12-10，仍在维护。无绑卡、手机号或付费要求。
- 注意：BDUSS 等于你的贴吧登录凭证，只放自己仓库的 Secrets，不要写进代码、不要发给别人；贴吧规则变化可能导致签到失效，使用前请自己确认。

### 13. Trae AutoCheckin（Trae 每日签到与积分监控，2026-12-16 新增验证通过）

- GitHub：https://github.com/L0NE-6/Trae-AutoCheckin
- 网站：Trae 官网 https://www.trae.ai
- 说明：Trae 每日自动签到与积分监控工具，纯 Python 标准库零依赖，支持青龙面板、GitHub Actions 和本地定时任务；多账号签到、Token 自动续期、签到后用 entitlement 接口回读真实积分余额，并可推送到企业微信 / PushPlus / Telegram。当前版本 v1.2.4。
- 能领什么：Trae 每日签到积分（用于 Trae AI 编程额度），具体数额与积分包到期以账号回读为准，README 未承诺固定数额。
- 怎么领：自备青龙面板或 Fork 后用 GitHub Actions。用 trae_get_token.py 从 Trae 客户端提取 refreshToken，或用 trae_sms_login.py 走官网网页 OAuth 登录换 Token，填入 TRAE_ACCOUNTS 等环境变量 / Secrets；Actions 版需先添加 TRAE_CACHE_KEY（随机长字符串，用于加密轮换后的 Token 缓存），并自行取消 daily.yml 里 schedule 的注释开启定时（示例为北京时间 00:23）。
- 验证：2026-12-16 打开 README、仓库文件列表与 .github/workflows/daily.yml 核对通过（Secrets 存放令牌、缓存加密、工作流保活结构完整），并实际打开官网 https://www.trae.ai 确认加载正常。Star 91，Fork 77，最近更新 2026-12-15，open issue 0，仍在维护。官方版永久免费，无绑卡、付费要求。
- 注意：refreshToken 与设备密钥等于登录凭证，只放自己仓库的 Secrets 或自己的面板，不要发给别人；网页登录时的验证码 / 滑块在 Trae 官网页面由本人完成；自动化签到可能随 Trae 规则变化失效或触发风控，使用前请自己确认；任何收费的“内部版 / 代部署”都是假的，作者已明确警告。

### 14. awesome-free-ai-coding（免费 AI 编程与 LLM API 清单，2026-12-16 新增验证通过）

- GitHub：https://github.com/mvalentsev/awesome-free-ai-coding
- 网站：https://mvalentsev.github.io/awesome-free-ai-coding/
- 说明：免费 LLM API 与 AI 编程 Agent 的清单站，收录 128 个仍有效的免费优惠（其中 123 个无需银行卡）、145 个免费模型；每周两次用 live probe 对照厂商 API 或定价页核查每行，失效的移入 Archive 并保留原因，每行都有 verified 日期与证据链接。
- 能领什么：各家编程 Agent 免费档、LLM API 免费额度、无卡试用与免费模型，具体限额以清单每行引用的厂商原话为准。
- 怎么领：打开网站按 Agents / APIs / Trials 分类找需要的，点每行的 verified 链接看证据与限额，再去厂商官网按其免费档说明注册领取；清单本身无需注册、无需绑卡。
- 验证：2026-12-16 打开 README 的 “How this list stays fresh” 方法说明（probe 门控、3 次失败或 60 天未通过即归档、变更留 history）并实际打开网站核对通过，网站显示 128 个 verified free tiers、各行 verified 日期为 2026-12-14 / 15 等近期日期。Star 343，Fork 44，最近更新与推送 2026-12-15，open issue 2，仍在高频维护。
- 注意：清单里有 5 个需绑卡的项目已标 💳，跳过不要绑卡；标 👁 的表示你发送的内容可能被用于训练模型，勿传敏感代码；聚合网关类经第三方路由，使用前请自己评估；每家注册前仍以其官网最新规则为准，遇到要银行卡或手机号就停。

---

## 待验证

暂无公开收录的待验证项目。待验证的候选只记在内部，验证通过后才会移到上面的已验证列表。
