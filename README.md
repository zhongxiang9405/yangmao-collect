# yangmao-collect

收集薅羊毛与定时领互联网奖励相关的公开项目。

行动路线：先找 → 再验证 → 验证通过再添加 → 再记录。

验证标准：打开项目 README 和链接核对过，链接可用，说明清楚，没有强制绑银行卡、手机号或付费，没有明显恶意内容。

待验证的项目只记在内部，不写入公开 README，避免推荐没测过的东西。

最后更新：2026-12-18

---

## 已验证

### 1. free-for-dev（免费开发者服务清单）

- GitHub：https://github.com/ripienaar/free-for-dev
- 网站：https://free-for.dev
- 说明：收录有免费套餐的 SaaS / PaaS / IaaS 服务清单，面向开发者和运维，1600 多人参与维护。
- 能领什么：各家云服务、API、数据库、CDN、CI/CD、邮箱、域名等服务的免费额度，不是试用 7 天那种，要求免费套餐至少可用一年（按时间计费的除外）。
- 怎么领：打开清单，按分类找你需要的服务，点进去按该服务的免费套餐说明注册使用。
- 验证：2026-12-10 打开 README 核对通过。Star 145251，Fork 15763，最近更新 2026-12-10，仍在维护。
- 注意：免费额度以各服务官网最新说明为准，注册时仍可能需要邮箱验证，部分服务可能要求绑卡，请以官网为准。

### 2. daidai-panel（呆呆面板，定时任务管理）

- GitHub：https://github.com/linzixuanzz/daidai-panel
- 网站：演示站 https://linzixuanzz.github.io/daidai-panel/
- 说明：轻量定时任务管理面板，类似青龙，Docker 部署，自托管免费。
- 能领什么：本身是定时任务管理工具，用来定时跑签到、领券等脚本，间接领各平台的签到奖励。
- 怎么领：用 Docker 在自己的服务器或电脑上部署，按 README 说明配置定时任务和脚本。
- 验证：2026-12-11 打开 README 并实际打开演示站核对通过，演示站可访问、显示 v4.0.7。Star 720，Fork 85，最近更新 2026-12-10，最新稳定版 v4.0.7。无绑卡、手机号或付费要求。
- 注意：不要在演示站填真实 Cookie 或密码，敏感信息只填自己的面板。

### 3. DailyCheckIn（多平台每日签到）

- GitHub：https://github.com/Sitoi/dailycheckin
- 网站：教程站 https://sitoi.github.io/dailycheckin/
- 说明：基于 Docker / 青龙面板 / 群晖 / 本地的每日签到脚本，支持多账号、多平台通知和定时任务，README 里有每个任务的运行状态表。
- 能领什么：全民 K 歌鲜花、有道云笔记存储空间、百度贴吧签到、Bilibili 经验和银瓜子、V2EX 铜币、AcFun 香蕉、爱奇艺抽奖、阿里云盘签到会员和空间、什么值得买签到抽奖等，各平台自身的签到奖励。
- 怎么领：按教程站说明用 Docker、青龙面板、群晖或本地部署，填入各平台自己的 Cookie，设置定时任务。
- 验证：2026-12-12 打开 README 并实际打开教程站核对通过。Star 8787，Fork 1347，最近更新 2026-12-11，仍在维护。无绑卡、手机号或付费要求。
- 注意：需要各平台自己的 Cookie，不要发给别人、不要填到不可信的地方；部分任务状态以 README 状态表为准，脚本可能随平台规则变化失效。

### 4. smzdm_script（什么值得买签到脚本）

- GitHub：https://github.com/hex-ci/smzdm_script
- 网站：无独立官网，项目页即官网
- 说明：什么值得买（smzdm）青龙面板自用脚本，支持 App 端每日签到、每日任务和抽奖，环境变量说明写得很细。
- 能领什么：什么值得买签到奖励、每日任务和抽奖的碎银子等。
- 怎么领：自备青龙面板，按 README 拉库命令订阅脚本，抓包取得自己的 SMZDM_COOKIE 填入青龙环境变量，设置执行时间。
- 验证：2026-12-12 打开 README 核对通过。Star 1650，Fork 207，最近更新 2026-12-11，仍在维护。无绑卡、手机号或付费要求。
- 注意：需要抓包获取自己的 Cookie，不要发给别人；作者明确提示使用脚本可能导致账号临时或永久封禁，请自行评估；README 里的第三方推广链接与脚本本身无关，不要轻信。

### 5. QL Script Hub（青龙面板签到脚本集合）

- GitHub：https://github.com/agluo/ql-script-hub
- 网站：无独立官网，项目页即官网
- 说明：青龙面板自动化签到脚本集合，涵盖多个平台签到和监控，每个脚本有单独说明，统一配置格式。
- 能领什么：顺丰速运、什么值得买、阿里云盘、恩山论坛、NodeSeek、夸克网盘、百度贴吧、NGA 论坛、天翼云盘、塔斯汀汉堡等签到奖励。
- 怎么领：自备青龙面板 2.10+，在订阅管理里添加仓库地址拉取脚本，按 README 配置各平台自己的 Cookie 等环境变量。
- 验证：2026-12-12 打开 README 核对通过。Star 644，Fork 108，最近更新 2026-12-11，仍在维护。无绑卡、手机号或付费要求。
- 注意：需要各平台自己的 Cookie，不要发给别人、不要填到不可信的地方；通知用的机器人 Token 同样不要外泄。

### 6. ZaiZaiCat-Checkin（多平台每日签到，2026-12-13 新增验证通过）

- GitHub：https://github.com/Cat-zaizai/ZaiZaiCat-Checkin
- 网站：在线文档 https://cat-zaizai.github.io/ZaiZaiCat-Checkin-Docs/
- 说明：自用每日签到脚本集合，适配青龙与本地运行，支持多账号、统一推送和随机延迟，README 有各平台可用性状态表。
- 能领什么：顺丰速运签到积分、恩山/看雪论坛签到、上海杨浦积分、华润通签到积分、鸿星尔克签到积分、WPS 任务/天天领福利、什么值得买签到等，各平台自身奖励。
- 怎么领：自备青龙面板或本地环境，按在线文档 clone 项目到青龙 scripts 目录，在 config/token.json 填各平台自己的账号/Cookie，设置定时任务。
- 验证：2026-12-13 打开 README 并实际打开在线文档核对通过，文档站可访问、内容与 README 一致。Star 544，Fork 84，最近更新 2026-12-12，仍在维护。无绑卡、手机号或付费要求。
- 注意：需填各平台自己的 Cookie/Token，不要发给别人、不要填到不可信的地方；作者说明大量代码由 AI 辅助编写，使用前请自己确认；状态表里标记不可用的脚本不要用。

### 7. WorkBuddy Daily（WorkBuddy 成长中心签到脚本，2026-12-14 新增验证通过）

- GitHub：https://github.com/L0NE-6/WorkBuddy-Daily
- 网站：WorkBuddy 官网 https://www.workbuddy.ai/
- 说明：WorkBuddy 成长中心全能签到脚本，单文件 Python 自包含，支持青龙面板、GitHub Actions 和本地运行；自动完成国内版签到、成长任务与奖励回读，国际版完成每日活跃链并只读核对任务状态，输出中文报告并多渠道推送。
- 能领什么：WorkBuddy 成长中心签到与成长任务的积分/奖励、自动补领待领奖励；国际版每日活跃奖励以官网任务为准。
- 怎么领：自备青龙面板或 GitHub Actions，按 README 部署脚本，用官方登录工具以自己的账号登录取得刷新令牌，填入环境变量后设置定时任务。
- 验证：2026-12-14 打开 README 核对通过，并实际打开官网 https://www.workbuddy.ai/ 确认加载正常（标题 WorkBuddy - AI Agent for Everyday Office Work）。Star 831，Fork 336，最近更新 2026-12-13，仍在维护，open issue 0。脚本官方版永久免费，无绑卡、付费要求。
- 注意：登录工具需用自己手机号接收验证码登录自己的 WorkBuddy 账号取令牌，令牌不要发给别人、不要填到不可信的地方；只从官方仓库或 Releases 下载（附 SHA256 校验），任何收费的"内部版/代部署"都是假的，作者已明确警告；脚本自动化可能随平台规则变化失效，使用前请自己确认。

### 8. TiebaSignIn-1（贴吧签到助手，2026-12-15 新增验证通过）

- GitHub：https://github.com/LuoSue/TiebaSignIn-1
- 网站：无独立官网，项目页即官网
- 说明：百度贴吧自动签到助手，用手机端接口，靠 GitHub Actions 每天自动签到，不需要自己的服务器，签到结果可推送到企业微信群。
- 能领什么：百度贴吧每日签到经验（手机端接口经验更多）。
- 怎么领：Fork 项目到自己账号，在仓库 Secrets 里添加自己的 BDUSS（网页登录贴吧后在浏览器 Cookie 里取），开启 Actions 并首次手动运行，之后每天早上 6:30 自动签到。
- 验证：2026-12-15 打开 README 并核对 .github/workflows/tieba.yml 通过（定时 22:30 UTC = 北京时间 6:30，BDUSS 从 Secrets 读取，带工作流保活）。Star 309，Fork 900，最近更新 2026-12-10，仍在维护。无绑卡、手机号或付费要求。
- 注意：BDUSS 等于你的贴吧登录凭证，只放自己仓库的 Secrets，不要写进代码、不要发给别人；贴吧规则变化可能导致签到失效，使用前请自己确认。

### 9. Trae AutoCheckin（Trae 每日签到与积分监控，2026-12-16 新增验证通过）

- GitHub：https://github.com/L0NE-6/Trae-AutoCheckin
- 网站：Trae 官网 https://www.trae.ai
- 说明：Trae 每日自动签到与积分监控工具，纯 Python 标准库零依赖，支持青龙面板、GitHub Actions 和本地定时任务；多账号签到、Token 自动续期、签到后用 entitlement 接口回读真实积分余额，并可推送到企业微信 / PushPlus / Telegram。当前版本 v1.2.4。
- 能领什么：Trae 每日签到积分（用于 Trae AI 编程额度），具体数额与积分包到期以账号回读为准，README 未承诺固定数额。
- 怎么领：自备青龙面板或 Fork 后用 GitHub Actions。用 trae_get_token.py 从 Trae 客户端提取 refreshToken，或用 trae_sms_login.py 走官网网页 OAuth 登录换 Token，填入 TRAE_ACCOUNTS 等环境变量 / Secrets；Actions 版需先添加 TRAE_CACHE_KEY（随机长字符串，用于加密轮换后的 Token 缓存），并自行取消 daily.yml 里 schedule 的注释开启定时（示例为北京时间 00:23）。
- 验证：2026-12-16 打开 README、仓库文件列表与 .github/workflows/daily.yml 核对通过（Secrets 存放令牌、缓存加密、工作流保活结构完整），并实际打开官网 https://www.trae.ai 确认加载正常。Star 91，Fork 77，最近更新 2026-12-15，open issue 0，仍在维护。官方版永久免费，无绑卡、付费要求。
- 注意：refreshToken 与设备密钥等于登录凭证，只放自己仓库的 Secrets 或自己的面板，不要发给别人；网页登录时的验证码 / 滑块在 Trae 官网页面由本人完成；自动化签到可能随 Trae 规则变化失效或触发风控，使用前请自己确认；任何收费的“内部版 / 代部署”都是假的，作者已明确警告。

### 10. awesome-free-ai-coding（免费 AI 编程与 LLM API 清单，2026-12-16 新增验证通过）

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

### 11. workbuddy-auto-signin（WorkBuddy / Qoder 自动签到脚本，2026-12-18 新增验证通过）

- GitHub：https://github.com/88lin/workbuddy-auto-signin
- 网站：项目官网 https://88lin.github.io/workbuddy-auto-signin/
- 说明：两个自包含的 Python 脚本（MIT 开源、零第三方依赖），只读自己机器上的登录态：signin.py 每天自动领取 WorkBuddy 签到积分并处理成长中心奖励（旅行礼物、任务、盲盒、连登兑换、断登补签，支持多账号轮转）；qoder_signin.py 为符合资格的 Qoder 账号自动领取每日 100 通用 Credits。Windows / macOS 可用系统定时静默运行。
- 能领什么：WorkBuddy 每日签到积分与成长中心奖励；Qoder 每日 100 Credits（领取后 30 天有效，每天北京时间 10:00 刷新、无补领）。Qoder 免费体验版自 2026-11-19 起已停止发放，只有试用期、个人付费订阅或 Qoder CN 有效会员卡账号能领。
- 怎么领：在自己电脑先登录 WorkBuddy / Qoder 桌面端，clone 仓库后按官网安装指南运行安装脚本（Windows 任务计划程序 / macOS launchd），或手动运行 python signin.py auto / python qoder_signin.py auto。
- 验证：2026-12-18 打开 README、仓库文件列表并实际打开项目官网核对通过（官网显示 v1.8.9、安装与命令说明完整、Qoder 资格规则与官方活动一致）。Star 3193，Fork 272，最近更新 2026-12-14，仍在维护。脚本免费开源，无绑卡、付费要求；Qoder 每日 100 的资格限制是平台活动规则，不是脚本收费。
- 注意：签到接口逆向自桌面端，客户端更新可能导致失效，失效时更新脚本；多账号绑定会在本机 accounts/ 保存登录凭据副本，不要提交到 git、不要同步到网盘或分享；README 赞助商区的第三方 API 中转推广链接与脚本本身无关，不要轻信；脚本为非官方项目，使用风险自负。

### 12. Daily-Auto（GitHub Actions 多平台自动签到，2026-12-18 新增验证通过）

- GitHub：https://github.com/gdemoni/Daily-Auto
- 网站：无独立官网，项目页即官网；各平台活动规则链接见 README
- 说明：把每日签到部署在 GitHub Actions 云端运行的多平台自动签到工具：用模板创建自己的私有仓库，配置各平台凭证与定时工作流后由 GitHub 自动执行，支持多账号、凭证续期与运行记录，不需要自己的服务器。
- 能领什么：WorkBuddy 每日签到与成长中心任务奖励；Qoder CN 每日 100 Credits（30 天有效，免费体验版自 2026-11-19 起不参与）；TRAE CN 每日签到积分（免费用户每日 100 积分、31 天有效）；华为云码道每日签到积分（活动至 2026-12-31）。数额与资格以各平台最新活动为准，README 规则更新于 2026-12-11 并附官方规则链接。
- 怎么领：在仓库页 Use this template 创建自己的私有仓库，按 README 在本机取得各平台 Token 后填入自己仓库的 Secrets，开启工作流定时运行。
- 验证：2026-12-18 打开 README 并核对仓库文件列表（.github 工作流与 platforms 目录齐全）通过。Star 103，Fork 18，最近更新 2026-12-17，仍在维护，近期 issue 有维护者跟进。无绑卡、付费要求，GitHub Actions 免费额度内运行。
- 注意：真实凭证只放自己私有仓库的 Secrets，不要公开、不要发给别人；取 Token 的命令与 CLI 只在自己电脑运行、只跑确认可信的脚本；各平台自动化可能随平台规则变化失效，使用前请自己确认。

### 13. QinglongMy（青龙脚本库：AI 签到与羊毛线报，2026-12-18 新增验证通过）

- GitHub：https://github.com/mgmg22/QinglongMy
- 网站：无独立官网，项目页即官网；免服务器版见同作者 cloudflare-checkin
- 说明：自用青龙脚本库，与薅羊毛相关的部分包括 WorkBuddy / Trae Work / MiniMax Code 每日积分签到（checkin_all.py 聚合一次跑完、合并推送）、Epic 每周限免信息推送、全网羊毛线报精选（xb.py，用自己的 Gemini API 做内容分析）；结果经 Server酱 / PushMe / 钉钉机器人等推送。脚本默认只读环境变量，token 过期时在本机导出刷新，Trae / MiniMax 脚本带自动续期自愈。
- 能领什么：WorkBuddy 每日签到积分（100 积分/天、连续第 7 天 1000 积分）与成长中心奖励；Trae Work 每日积分；MiniMax Code 每日积分（400 积分/天、第 4/7 天 1000 积分）；另有 Epic 限免与羊毛线报提醒。数额以各平台为准。
- 怎么领：自备青龙面板，按 README 的 ql repo 命令拉取脚本，在青龙环境变量里填入各平台自己的 token 与推送 key，设置一个聚合定时任务。
- 验证：2026-12-18 打开 README 并核对仓库文件列表（workbuddy_checkin.py、trae_checkin.py、minimax_checkin.py、checkin_all.py、epic_free_game.py、xb.py 等齐全，环境变量说明完整）通过。Star 166，Fork 13，最近更新 2026-10-27，仍在维护。无绑卡、付费要求；Server酱每天 5 条免费推送额度。
- 注意：各平台 token 只填自己的面板，不要发给别人；仓库里的股票行情、交易提醒等脚本与薅羊毛无关，不需要不要启用；README 的 Server酱链接带推广参数，与脚本本身无关；脚本自动化可能随平台规则变化失效，使用前请自己确认。
