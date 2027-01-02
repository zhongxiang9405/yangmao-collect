# yangmao-collect

收集薅羊毛与定时领互联网奖励相关的公开项目。

行动路线：先找 → 再验证 → 验证通过再添加 → 再记录。

验证标准：打开项目 README 和链接核对过，链接可用，说明清楚，没有强制绑银行卡、手机号或付费，没有明显恶意内容。

待验证的项目只记在内部，不写入公开 README，避免推荐没测过的东西。

最后更新：2027-01-02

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
- 验证：2026-12-11 打开 README 并实际打开演示站核对通过，演示站可访问。Star 733，Fork 86，最近更新 2026-12-17，最新稳定版 v4.1.0（2026-12-25 实际打开演示站确认显示 v4.1.0）。无绑卡、手机号或付费要求。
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
- 验证：2026-12-16 打开 README、仓库文件列表与 .github/workflows/daily.yml 核对通过（Secrets 存放令牌、缓存加密、工作流保活结构完整），并实际打开官网 https://www.trae.ai 确认加载正常。Star 94，Fork 82，最近更新 2026-12-19（新增纯 Python 初始化/定时入口），open issue 0，仍在维护（2026-12-21 复查）。官方版永久免费，无绑卡、付费要求。
- 注意：refreshToken 与设备密钥等于登录凭证，只放自己仓库的 Secrets 或自己的面板，不要发给别人；网页登录时的验证码 / 滑块在 Trae 官网页面由本人完成；自动化签到可能随 Trae 规则变化失效或触发风控，使用前请自己确认；任何收费的“内部版 / 代部署”都是假的，作者已明确警告。

### 10. awesome-free-ai-coding（免费 AI 编程与 LLM API 清单，2026-12-16 新增验证通过）

- GitHub：https://github.com/mvalentsev/awesome-free-ai-coding
- 网站：https://mvalentsev.github.io/awesome-free-ai-coding/
- 说明：免费 LLM API 与 AI 编程 Agent 的清单站，收录 128 个仍有效的免费优惠（网站标题口径，其中多数无需银行卡）；每周两次用 live probe 对照厂商 API 或定价页核查每行，失效的移入 Archive 并保留原因，每行都有 verified 日期与证据链接。
- 能领什么：各家编程 Agent 免费档、LLM API 免费额度、无卡试用与免费模型，具体限额以清单每行引用的厂商原话为准。
- 怎么领：打开网站按 Agents / APIs / Trials 分类找需要的，点每行的 verified 链接看证据与限额，再去厂商官网按其免费档说明注册领取；清单本身无需注册、无需绑卡。
- 验证：2026-12-16 打开 README 的 “How this list stays fresh” 方法说明（probe 门控、3 次失败或 60 天未通过即归档、变更留 history）并实际打开网站核对通过，网站显示 128 个 verified free tiers、各行 verified 日期为 2026-12-17 / 18 等近期日期（2026-12-21 复查网站与仓库，推送 2026-12-20）。Star 348，Fork 48，open issue 2，仍在高频维护。
- 注意：清单里有 5 个需绑卡的项目已标 💳，跳过不要绑卡；标 👁 的表示你发送的内容可能被用于训练模型，勿传敏感代码；聚合网关类经第三方路由，使用前请自己评估；每家注册前仍以其官网最新规则为准，遇到要银行卡或手机号就停。

### 11. workbuddy-auto-signin（WorkBuddy / Qoder 自动签到脚本，2026-12-18 新增验证通过）

- GitHub：https://github.com/88lin/workbuddy-auto-signin
- 网站：项目官网 https://88lin.github.io/workbuddy-auto-signin/
- 说明：两个自包含的 Python 脚本（MIT 开源、零第三方依赖），只读自己机器上的登录态：signin.py 每天自动领取 WorkBuddy 签到积分并处理成长中心奖励（旅行礼物、任务、盲盒、连登兑换、断登补签，支持多账号轮转）；qoder_signin.py 为符合资格的 Qoder 账号自动领取每日 100 通用 Credits。Windows / macOS 可用系统定时静默运行。
- 能领什么：WorkBuddy 每日签到积分与成长中心奖励；Qoder 每日 100 Credits（领取后 30 天有效，每天北京时间 10:00 刷新、无补领）。Qoder 免费体验版自 2026-11-19 起已停止发放，只有试用期、个人付费订阅或 Qoder CN 有效会员卡账号能领。
- 怎么领：在自己电脑先登录 WorkBuddy / Qoder 桌面端，clone 仓库后按官网安装指南运行安装脚本（Windows 任务计划程序 / macOS launchd），或手动运行 python signin.py auto / python qoder_signin.py auto。
- 验证：2026-12-18 打开 README、仓库文件列表并实际打开项目官网核对通过（官网显示 v1.8.9、安装与命令说明完整、Qoder 资格规则与官方活动一致）。Star 3257，Fork 276，最近更新 2026-12-19，仍在维护（2026-12-21 复查官网 v1.8.9 与仓库）。脚本免费开源，无绑卡、付费要求；Qoder 每日 100 的资格限制是平台活动规则，不是脚本收费。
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

### 14. Qoder Daily（Qoder 中国版 / 国际版每日奖励领取，2026-12-19 新增验证通过）

- GitHub：https://github.com/L0NE-6/Qoder-Daily
- 网站：Qoder 官网 https://qoder.com
- 说明：Qoder 中国版 / 国际版每日奖励领取工具，支持青龙面板、GitHub Actions 与本地运行；双地区设备身份隔离、Token 轮换恢复、多账号与多渠道推送。成功判据严格：活动实际下发并完成 claim 后才按成功报告，缺设备身份、窗口未开或没有活动行时保留中性状态，不虚报已签。
- 能领什么：Qoder 当前下发的每日 Credits 活动（中国版与国际版分别领取），并处理可发现的 Pro 升级活动；具体数额与资格以 Qoder 活动下发为准。Qoder 免费体验版自 2026-11-19 起已停止发放每日 100，只有试用期、付费订阅或有效会员卡账号能领（与已收录 workbuddy-auto-signin 条目口径一致）。
- 怎么领：自备青龙面板或 Fork 后用 GitHub Actions。按 README 用设备授权登录取得中国版 `QODER_TOKENS` / 国际版 `QODER_GLOBAL_TOKENS` 与对应地区设备身份，填入自己的环境变量 / Secrets，设置定时任务（默认北京时间 10:00-11:00 内开窗补拉）。
- 验证：2026-12-19 打开 README（v1.0.25，2026-12-18）并核对 .github/workflows（daily.yml、account2.yml、tests.yml 齐全）与提交记录（2026-12-18）通过，并实际打开 Qoder 官网确认加载正常。Star 41，Fork 36，仍在维护（2026-12-21 复查仓库未归档、Qoder 官网 FAQ 仍称新用户免费试用两周专业版）。官方版永久免费，无绑卡、付费要求；Qoder 每日 Credits 的资格限制是平台活动规则，不是脚本收费。
- 注意：Token 与设备身份等于登录凭证，只放自己仓库的 Secrets 或自己的面板，不要发给别人；同一设备身份下每日只允许一个账号领取，其余账号会按 blocked 报告；自动化领取可能随 Qoder 规则变化失效或触发风控，使用前请自己确认；任何收费的“内部版 / 代部署”都是假的，作者已明确警告。

### 15. nodeloc-auto-signin（NodeLoc 论坛每日签到，2026-12-21 新增验证通过）

- GitHub：https://github.com/king108star/nodeloc-auto-signin
- 网站：NodeLoc 论坛 https://www.nodeloc.com
- 说明：NodeLoc 论坛每日自动签到脚本（MIT 开源），直接调用站点前端使用的 JSON 接口，不启动浏览器；支持多账号、重复执行幂等、签到后复核状态，可选 Telegram 通知，带 GitHub Actions 每日定时（北京时间 08:05），也支持青龙面板与 Windows 计划任务。
- 能领什么：NodeLoc 每日签到能量（论坛积分），数额以站点签到规则为准。
- 怎么领：登录 NodeLoc 后按 README 从浏览器请求头复制自己的 Cookie，本地放 cookie.txt 或环境变量 NL_COOKIE；用 GitHub Actions 时把 Cookie 存入自己仓库的 Secret NL_COOKIE 后启用工作流。
- 验证：2026-12-21 打开 README 核对通过（配置优先级、退出码、Actions/青龙/Windows 三种定时方式写清），并实际打开 NodeLoc 官网确认站点正常运行。Star 227，Fork 11，最近推送 2026-11-25，未归档。无绑卡、手机号或付费要求。
- 注意：Cookie 等于登录凭证，只放自己的机器或自己仓库的 Secret，不要提交、截图或发到公开群组；接口来自站点前端而非官方文档 API，站点更新后可能失效；仅用于自己的账号、保持低频并遵守站点规则。

### 16. QinglongScripts（青龙面板多服务签到脚本集合，2026-12-21 新增验证通过）

- GitHub：https://github.com/Zoeicx/QinglongScripts
- 网站：无独立官网，项目页即官网；各脚本 API 文档见仓库 api/ 目录
- 说明：青龙面板自动任务订阅仓库（MIT 开源），每个脚本有单独说明、统一环境变量清单（env.json）与 API 文档，提交记录含回归测试。签到类脚本包括 Bilibili 每日任务、GLaDOS / Railgun 签到、NodeSeek 签到、森空岛签到、百度贴吧签到、机场签到、LinuxSB 签到，另有 Epic 每周免费游戏推送、HelloGithub 月刊等提醒类脚本。
- 能领什么：各平台自身的签到奖励（如 B 站经验/硬币、GLaDOS 签到流量天数、NodeSeek 与森空岛签到奖励、贴吧经验），数额以各平台为准。
- 怎么领：自备青龙面板，按 README 添加订阅后只启用需要的脚本，在环境变量里填各平台自己的 Cookie 等配置（详见 env.json 与各脚本说明）。
- 验证：2026-12-21 打开 README、脚本列表与 env.json 核对通过（订阅方式、脚本功能表、环境变量说明齐全）。Star 80，Fork 14，最近推送 2026-11-29，未归档。无绑卡、付费要求。
- 注意：各平台 Cookie/Token 只填自己的面板，不要发给别人；仓库含 Bitwarden 密码库同步（Sync_Password.py）、SSL 证书检查等与薅羊毛无关且涉及敏感数据的脚本，不需要不要启用；订阅时用白名单只拉需要的脚本；部分脚本在 Cookie 失效时会用邮箱验证码或账号密码保底登录，只填自己的账号；脚本自动化可能随平台规则变化失效，使用前请自己确认。

### 17. skyland-auto-sign（森空岛明日方舟/终末地每日签到，2026-12-21 新增验证通过）

- GitHub：https://github.com/YueHen14/skyland-auto-sign
- 网站：森空岛官网 https://www.skland.com/
- 说明：明日方舟与明日方舟：终末地的森空岛每日自动签到脚本（MIT 开源），支持本地 / MAA、GitHub Actions、Docker / 家用 NAS 与华为云函数四种运行方式；多账号 Token 解析去重、凭据在日志与推送中自动脱敏，仓库附带离线单元测试。
- 能领什么：森空岛每日签到福利（明日方舟/终末地签到奖励），具体以森空岛签到页为准。
- 怎么领：推荐 GitHub Actions 方式：Fork 后在自己仓库的 Actions Secrets 里填鹰角通行证 Token（登录森空岛官网后按 README 从账号信息接口取得），启用定时工作流；也可本地用 Python 源码运行。
- 验证：2026-12-21 打开 README 核对通过（四种部署方式、环境变量与安全特性写清，含重复签到 403 已签到兼容修复），并实际打开森空岛官网确认可访问（页面含「签到福利」入口）。Star 68，Fork 80，最近推送 2026-12-10，未归档，open issue 0。无绑卡、付费要求。
- 注意：Token 等于登录凭证，只放自己仓库的 Secrets 或自己的环境，不要发给别人；优先用源码或 GitHub Actions 运行，仓库预构建 ZIP 的直链指向另一仓库，下载预构建包前请核对仓库提供的 SHA256 或自行构建；华为云函数方式需要自己的华为云账号并完成其账号验证，不想注册云账号就用 Actions 方式；自动化签到可能随森空岛规则变化失效，使用前请自己确认。

### 18. stack-on-a-budget（开发者免费套餐清单，逐项标注是否需绑卡，2026-12-22 新增验证通过）

- GitHub：https://github.com/255kb/stack-on-a-budget
- 网站：无独立官网，项目页即官网；分类页在仓库 pages/ 目录
- 说明：面向预算有限开发者的免费套餐服务清单，按应用托管、数据库、监控、API 管理等分类整理；每项写清免费额度、优缺点、限制，并明确标注是否需要信用卡（Credit card required: Yes/No），方便先筛掉要绑卡的。
- 能领什么：各家云托管、数据库、监控、邮件、API 等服务的免费套餐额度，具体以每项引用的官网定价页为准。
- 怎么领：打开 README 按分类进入 pages/ 分类页，优先挑标注 Credit card required: No 的服务，点其定价页链接去官网按免费套餐说明注册使用；清单本身无需注册、无需绑卡。
- 验证：2026-12-22 打开 README 并核对 pages/app-hosting.md 分类页通过（Alwaysdata、AWS EC2、Azure、blitz.cloud 等每项含免费额度、限制与是否需绑卡标注），并实际打开 README 顶部赞助商 Mockoon 官网 https://mockoon.com 确认加载正常。Star 12505，最近提交 2026-12-21（合并更新 Taskade 免费套餐的 PR），未归档，仍在维护。
- 注意：清单由 Mockoon 赞助，顶部有其推广链接，与清单内容无关、不要轻信推广；标注需绑卡的项目（如 AWS EC2、Azure App Service）跳过不要绑卡；免费额度以各服务官网最新说明为准，注册前仍以官网为准，遇到要银行卡或手机号就停。

### 19. epic-free-games-claim（浏览器扩展自动领 Epic/Steam/GOG 免费游戏，2026-12-23 新增验证通过）

- GitHub：https://github.com/spin311/epic-free-games-claim
- 网站：Chrome 应用商店 https://chromewebstore.google.com/detail/free-game-claimer-for-ste/mndghaafpgiinfecbbbcppppiblmjepk ；Firefox Add-ons 见仓库 README
- 说明：开源浏览器扩展（Free Game Claimer），在你已登录的浏览器里定时检查 Epic Games Store、Steam、GOG、IndieGala 并自动领取免费游戏；不需要服务器，不接触你的密码，设置与已领记录只存在本机浏览器，无统计追踪。
- 能领什么：Epic 每周免费游戏（领了永久入库）、Steam 免费保留游戏、GOG 赠送游戏、IndieGala 免费游戏；Prime Gaming 需已有 Amazon Prime 会员，没有会员就不要开启该商店。
- 怎么领：从 Chrome 应用商店或 Firefox Add-ons 安装扩展，在同一浏览器登录要用的商店账号，打开扩展选商店与检查频率即可；也可开「只列出不领取」模式自己手动领。浏览器关着时不会领取，电脑关机期间错过的需自己补领。
- 验证：2026-12-23 打开 README 核对通过（权限表、隐私说明、各商店领取方式写清），并实际打开 Chrome 应用商店页面确认：100K 用户、版本 4.3.3、2026-12-18 更新、开发者 spin311、隐私披露不收集数据。Star 2353，最近提交 2026-12-22，未归档，仍在维护。Epic 免费游戏页本次抓取被策略拦截，未直接打开，以商店页与 README 核对为准。
- 注意：扩展靠你浏览器里的登录状态领取，不要把账号密码填给任何第三方页面；Prime Gaming 是付费会员权益，没有 Prime 不要为它开通付费；自动化领取可能随商店页面改版暂时失效（仓库 issue 里有 GOG 改版等报告），重要游戏建议自己确认已入库；只从官方商店安装，不要下载不明来源的扩展包。

### 20. checkbox（签到盒，青龙多站签到脚本合集，2026-12-24 新增验证通过）

- GitHub：https://github.com/Wenmoux/checkbox
- 网站：无官方站，项目页即官网
- 说明：常用网站/App 每日签到脚本合集（青龙面板/本地/云函数），仓库内 98 个脚本，覆盖刺猬猫、AcFun、晋江、起点、NGA、猫耳FM、网易蜗牛读书、多看阅读、阿里云盘、夸克网盘、麦当劳等。
- 能领什么：各站每日签到积分/书豆/月石/免费时长/云盘空间等，按所启用的脚本而定。
- 怎么领：青龙订阅 `ql repo https://github.com/Wenmoux/checkbox.git "checkbox|install" "old" "modules|scripts|config|Template|sendmsg" "master"`，运行安装任务后在 `/ql/data/config/config.yml` 填 cookie，并只在 `cbList` 里列出自己要跑的任务名（& 分隔）；本地运行为 `npm install` 后 `node checkbox.js 脚本名`。默认只跑 cbList 列出的脚本，不会全部启用。
- 验证：2026-12-24 深验通过。仓库未归档，Star 2569、Fork 541，最近代码提交 2026-11-08（合并 PR 修复签到）；逐项清点 98 个脚本与敏感脚本，确认白名单机制（cbList 显式列名才运行）、凭据只存用户自己青龙 config.yml、无代跑，统计 README 邀请链接占比约两成，核查无绑卡/付费/可疑下载要求。
- 注意：① 各脚本无实测日期标注，部分已失效（见仓库 issue），逐个启用、逐个看日志，别一次全开。② 不要启用或慎用：hbooker 的 buy_list 必须留空（否则自动花代币买章节）；sector0x 首次先设 dry_run: true（模板默认真实领取/创建外派）；hykb_exchange_goods 会兑换商品；4399_yx/4399_zhb 需付费第三方打码；xjvideo、pfjsq 等与签到无关的脚本默认不启用。③ sxmd、acfun、lenovo、everphoto、linovel、gobing、linkai、xiaobai、aifengyue 需填明文账号密码，优先选 cookie/token 脚本；aliyun、quark、mcdonald、sector0x 的 token 只存自己面板。④ 不要用 ycurl 远程配置文件托管凭据；不用推送就不要填 Push 段（Telegram 推送默认经第三方中转）。⑤ README 签到列表含约两成作者邀请/推广链接，注册走各站官网、不要点邀请链接；模板里的示例手机号/uid 记得替换成自己的。

### 21. ZCode-Daily（ZCode 限时套餐自动领取，2026-12-24 新增验证通过）

- GitHub：https://github.com/L0NE-6/ZCode-Daily
- 网站：https://zcode.z.ai（免费套餐说明见官方文档 https://zcode.z.ai/en/docs/configuration 的 Start Plan 一节）
- 说明：自动预览并领取 ZCode 国内版/国际版当前可领的限时套餐（双来源 billing + marketing 合并、按优先级选、领取后回读有效期），支持青龙、GitHub Actions（默认仅手动触发）与本地 Python，仅依赖 requests。
- 能领什么：新用户 Start Plan 免费体验（官方文档：5 天、每天 800 万 tokens，GLM-5.4 300 万 + GLM-5.3-Flash 500 万，到期失效）；以及不定期周末/营销限时套餐（活动制、领完即止，以服务端下发为准）。额度仅在 ZCode 客户端内使用。
- 怎么领：运行 zcode_login.py 网页授权登录（国内版 --region cn / 国际版 --region intl），把输出的 备注|jwt|device_mid 填入青龙环境变量 ZCODE_CN_TOKENS / ZCODE_INTL_TOKENS 或 GitHub Secrets，定时运行 zcode_cn_daily.py / zcode_intl_daily.py；--preview 可只预览不领取。
- 验证：2026-12-24 深验通过。仓库未归档，Star 8、Fork 9，最近提交 2026-12-18，open issue 0；读 README 与 workflow、审计两脚本源码（领取链路、凭据只存自有环境变量/Secrets、TLS 校验开启）；实际打开官网与官方文档核实 Start Plan 免费资格（5 天每天 800 万 tokens）与周末套餐活动机制。无绑卡/付费/可疑下载。
- 注意：① 验证码参数不自动求解，返回 3007 时需自己从浏览器抓一次 X-Aliyun-Captcha-Verify-Param 填入（通常当天一次性），属灰色操作、介意者勿用；② 不要设置 ZCODE_INVITE_CODE（设置后会自动绑定该邀请码），ZCODE_INCENTIVE=0 可关闭任务中心查询；③ 国内版账号与 BigModel 手机号关联，介意手机号者用国际版 z.ai 账号；④ 默认客户端版本 3.18.0 偏旧，营销套餐领不到时用 ZCODE_APP_VERSION 覆盖为最新版；⑤ 免费额度为限时体验/活动制，不是长期每日福利，等要用时再开。

### 22. awesome-free-ai-api（免费 AI 推理 API 清单，每日探活，2026-12-25 新增验证通过）

- GitHub：https://github.com/YoannDev90/awesome-free-ai-api
- 网站：配套站 https://gratisfy.xyz/ （模型/限额/状态查询）
- 说明：128 家免费 AI 推理 API 提供商清单，每行含模型、要求、Tested 标记、Last checked 日期与状态链接，仓库每日自动刷新探活结果。
- 能领什么：各家免费档 API 额度（模型与限额以每行链接的提供商官网为准），适合找免绑卡的免费 LLM API 备选。
- 怎么领：打开 README 表格，优先挑 Tested 为 ✅ 且 Last checked 为近几日的行，点提供商官网链接按其免费档说明注册领 key；清单本身无需注册、无需绑卡。
- 验证：2026-12-25 打开 README 全表核对通过：128 行中 116 行 Tested ✅、10 行 ❌，123 行 Last checked 为 2026-12-24，最近提交 2026-12-24（chore: refresh daily site checks），Star 147，未归档；并实际打开配套站 gratisfy.xyz 确认加载正常。无绑卡/付费/可疑下载要求（清单层面）。
- 注意：① 只挑 ✅ 行，❌ 行不要用；② 表格不标注是否需绑卡，注册前以提供商官网为准，遇到要银行卡或手机号就停；③ 清单含不少第三方中转/聚合网关类提供商，请求会经第三方路由，敏感代码与数据不要走这类接口，优先选官方直连的提供商；④ 配套站 Gratisfy 的统一 API 入口同样经第三方路由，只用它查模型与限额、不要把自己的 key 交给它代管。

### 23. awesome-free-byok-models（可自续免费 LLM API 模型清单，2026-12-26 新增验证通过）

- GitHub：https://github.com/velo4705/awesome-free-byok-models
- 网站：无独立官网，项目页即官网
- 说明：只收录当前可用、额度可自动续的文本生成 LLM API 免费档（BYOK 自带 key 接入编程工具/自有项目），明确排除需绑卡/证件验证、试用后付费、逆向 gated 模型与需居住验证的网关；分推荐、可续、不可续三档，含额度/上下文/延迟与验证日期。
- 能领什么：各家免费档 API 额度（如 Groq、Gemini、Cloudflare Workers AI、Cohere、NVIDIA NIM 等官方档，以及部分聚合网关免费档），具体以每项引用的提供商官网为准。
- 怎么领：打开 README 优先挑 Recommended / Replenishable 档里官方直连的提供商，点其文档/控制台链接按免费档说明注册领 key，再填入自己的工具；清单本身无需注册、无需绑卡。
- 验证：2026-12-26 打开 README 核对通过（收录范围、移除政策、数据来源与 scripts/verify.py 探活脚本说明齐全，并实际读回 verify.py 确认其用自有 key 探活端点），最近提交 2026-12-25、Star 111、open issue 0，未归档，仍在维护。无绑卡/付费/可疑下载要求（清单层面）。
- 注意：① 清单含不少第三方聚合网关（如 cheapllm.shop、ElectronHub、Naga AI 等），请求经第三方路由，敏感代码与数据不要走这类接口，优先官方直连；② 免费档与限额变化快，注册与接入前以提供商控制台最新说明为准，遇到要银行卡或手机号就停；③ 不要把自己的 key 交给任何第三方代管，只填自己的工具/环境。

### 24. ItchClaim（itch.io 限时免费游戏自动领取，2026-12-27 新增验证通过）

- GitHub：https://github.com/Smart123s/ItchClaim
- 网站：https://itch.io
- 说明：自动领取 itch.io 上当前 100% 折扣（$0 限时免费）的游戏并加入自己库的开源工具，支持 pip 安装与 Docker，可按 cron 定时运行；免费促销清单由项目 CI 每 6 小时收集后供客户端下载，减少对 itch.io 的抓取压力。
- 能领什么：itch.io 各创作者限时 100% off 的游戏（领取后留在自己库里），具体以领取时仍在促销期为准。
- 怎么领：`pip install itchclaim` 后运行 `itchclaim --login <用户名> claim`，首次按提示输入密码登录；或用 Docker 镜像 ghcr.io/smart123s/itchclaim 并挂载会话目录。登录页受 Cloudflare 保护时需本机 Chrome/Chromium（FlareSolverr）。
- 验证：2026-12-27 打开 README 全文与 issue 核对通过：Star 146、最近提交 2026-11-22（v2.0.0）、未归档；FAQ 明说只在本机保存 session ID 与 csrf-token、不保存密码与 2FA 码，凭据不交第三方；核对 itch.io 官网促销页可打开。无绑卡/手机号/付费要求。
- 注意：① 作者明说该工具与 itch.io 无关、使用可能违反平台规则并导致账号被封，自行评估风险，重要账号慎用；② 密码/TOTP 只在自己机器输入，不要把会话目录或环境变量分享给他人；③ 领取的是限时促销，错过即恢复原价，库里游戏质量参差，按需清理。

### 25. epicgames-freebies-claimer（Epic 每周免费游戏自动领取，2026-12-28 新增验证通过）

- GitHub：https://github.com/Revadike/epicgames-freebies-claimer
- 网站：https://www.epicgames.com/store/free-games
- 说明：本机运行的 Node.js 开源工具（需 Node.js 26 LTS 或更新），自动领取 Epic 游戏商店当前免费促销游戏，支持多账号、定时循环、webhook 通知与只读 inspect 模式；2026-12-27 合并发布 v2.0.0。
- 能领什么：Epic 每周限时免费游戏（领取后留在自己库里），具体以领取时促销为准。
- 怎么领：克隆仓库后 `npm start`，按 PKCE 流程在浏览器完成 Epic 登录授权（VPS/SSH 用 `--alt-login` 粘贴回调 URL）；账号元数据只存在本机 `data/accounts.json`，不填明文密码。
- 验证：2026-12-28 打开 README 全文与 issue 核对通过：Star 2220、最近提交 2026-12-27（v2.0.0 合并）、未归档、issue 有维护者跟进；登录走 PKCE 授权、无绑卡/手机号/付费/可疑下载。Epic 免费游戏页本次抓取被策略拦截未直接打开，链接为 README 所引官方地址。
- 注意：① 自动领取属平台规则灰色地带，仓库 issue #214 正在讨论 v2.0 是否有封号风险、尚无定论，重要账号慎用；② `data/` 目录含账号与授权信息，只放自己机器、不要分享；③ `acceptEulas` 默认关闭，开启前先看清要接受的商店 EULA。

### 26. awesome-free-llm-api（免费大模型 API 导航，中文渠道实测审计，2026-12-29 新增验证通过）

- GitHub：https://github.com/peter123023/awesome-free-llm-api
- 网站：无独立官网，项目页即官网
- 说明：以渠道为主体的中文免费 LLM API 清单，只收录能拿 API Key 通过 endpoint 持续调用的永久免费层/永久免费模型，以及明确标注的限时免费；按海外官方、中国平台、聚合网关、限时免费、小型网关（谨慎）分节，并有模型免费渠道索引。
- 能领什么：各渠道免费档 API 额度与免费模型，具体额度、限速与是否需绑卡/手机号以每条标注和提供商官网为准。
- 怎么领：打开 README 优先挑官方直连渠道，点官网链接按免费档说明注册领 key；清单本身无需注册、无需绑卡。
- 验证：2026-12-29 打开 README 全文与 issue 核对通过：最近一次全量实测复核 2026-12-10（逐个拉取 /v1/models 与定价、POST 试调端点），最近提交 2026-12-10、Star 248、未归档；条目逐项标注绑卡/手机号门槛与数据政策（如 NVIDIA NIM 需短信验证、Vercel AI Gateway 需绑支付方式），README 内无邀请/aff 链接（issue 区的 aff 建议未被采纳）。无绑卡/付费/可疑下载要求（清单层面）。
- 注意：① 含聚合网关与「小型网关（谨慎）」一节（如 cheapllm.shop 等），请求经第三方路由，敏感代码与数据不要走这类接口，优先官方直连；② 匿名（Stealth）模型身份不明、随时消失、数据政策各异，只作了解；③ 免费名单轮换快，全量实测为 2026-12-10，注册前以提供商官网最新说明为准，遇到要银行卡或手机号就停；④ 不要把自己的 key 交给任何第三方代管。

### 27. awesome-free-llm-apis（永久免费 LLM API 清单，2026-12-30 新增验证通过）

- GitHub：https://github.com/mnfst/awesome-free-llm-apis
- 网站：https://manifest.build
- 说明：只收录永久免费档（非试用、非折扣）的文本推理 LLM API，按模型厂商官方 API 与第三方推理平台分节，共 19 家提供商，每家给出 Base URL、模型表与限速，脚注引用各提供商官方文档说明限额与数据政策。
- 能领什么：各家免费档 API 额度（如 Cohere 每月 1,000 次调用、Gemini 免费档、Groq、Cloudflare Workers AI 每日 10,000 Neurons、CLōD 每日 50 请求/200K tokens 等），具体以每家官网最新说明为准。
- 怎么领：打开 README 挑标注 no credit card 的提供商，去其官网注册领 key 后填入自己的工具；清单本身无需注册、无需绑卡。
- 验证：2026-12-30 打开 README 全文核对通过并实际打开官网 manifest.build 确认加载正常：Star 16046、最近提交 2026-12-22、未归档；需绑卡/手机号/身份验证的条目均在正文逐项标注（如 Aion Labs、AxForge 需卡验证，Gonka 需手机号，ModelScope 需身份验证）。无付费/可疑下载要求（清单层面）。
- 注意：① 跳过需绑卡、手机号或身份验证的条目，不要为了免费额度绑卡；② README 内提供商链接多经 go.manifest.build 跳转（赞助/统计），介意的可直接去提供商官网注册；③ 第三方推理平台经第三方路由，敏感代码与数据不要走这类接口，优先官方直连；④ 免费档限速与模型轮换快，注册前以提供商控制台为准，不要把自己的 key 交给任何第三方代管。

### 28. free-ai-apis（100+ 免费 AI API 清单，2026-12-31 新增验证通过）

- GitHub：https://github.com/OuterSpacee/free-ai-apis
- 网站：无独立官网，项目页即官网
- 说明：收录 100+ 免费 AI API、15 个分类（聊天、图像、语音、嵌入等），逐项给出免费额度与注册入口。
- 能领什么：各家免费档 API 额度，具体以每项提供商官网为准。
- 怎么领：打开 README 按分类挑官方直连提供商，去官网注册领 key；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 657、最近提交 2026-12-24、未归档。无付费/可疑下载要求（清单层面）。
- 注意：标题虽称免绑卡，但并非全部条目免绑卡（如部分需绑卡验证或按量付费），注册前逐项以官网为准，遇到要银行卡或手机号就停；第三方网关勿传敏感内容，不要把 key 交第三方代管。

### 29. awesome-free-llm-apis（63 家永久免费 LLM API 清单，2026-12-31 新增验证通过）

- GitHub：https://github.com/amardeeplakshkar/awesome-free-llm-apis
- 网站：无独立官网，项目页即官网
- 说明：收录 63 家提供永久免费档的 LLM API，给出模型、限速与注册链接。
- 能领什么：各家免费档 API 额度，具体以提供商官网为准。
- 怎么领：优先挑官方直连的大厂免费档注册领 key；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 261、未归档、仍在维护。无付费/可疑下载要求（清单层面）。
- 注意：含大量小众第三方网关、个别条目可能已过期，敏感代码不要走第三方路由；注册前以官网最新说明为准，遇到绑卡/手机号就停。

### 30. free-ai-models（每日更新免费模型榜，2026-12-31 新增验证通过）

- GitHub：https://github.com/ClawLabsAI/free-ai-models
- 网站：无独立官网，项目页即官网
- 说明：每日自动更新的免费 AI 模型榜单，含评分与各模型训练/数据政策标注，以 OpenRouter 免费模型为主。
- 能领什么：榜单所列免费模型的调用额度，具体以模型提供方为准。
- 怎么领：看榜挑模型，去对应平台（如 OpenRouter）注册领 key 调用；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 345、每日自动更新、未归档。无付费/可疑下载要求（清单层面）。
- 注意：主推自家托管路由 ZeroLimitAI 导流，请求经第三方路由，敏感内容勿传、不要交 key 代管，优先官方平台直连。

### 31. FreeLLM-API-KeyHub（国内免费大模型额度汇总，2026-12-31 新增验证通过）

- GitHub：https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub
- 网站：无独立官网，项目页即官网
- 说明：中文汇总国内 43 家大模型平台免费额度与门槛表，第三方中转单独隔离标注。
- 能领什么：各平台免费 tokens/额度，具体以平台官网为准。
- 怎么领：看门槛表挑无需手机号实名的平台注册领 key；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 318、最近提交 2026-12-29、未归档。无付费/可疑下载要求（清单层面）。
- 注意：主条目大量需手机号+实名、含邀请链接与付费 Coding Plan 混排，只挑免实名免费项，遇到绑卡/实名就停；中转类勿传敏感内容。

### 32. wool-gathering（每日薅羊毛活动情报，2026-12-31 新增验证通过）

- GitHub：https://github.com/jiuyuan233/wool-gathering
- 网站：无独立官网，项目页即官网
- 说明：每日 Actions+AI 自动更新的薅羊毛活动情报库，汇总进行中的优惠活动（约 210 个）。
- 能领什么：各活动本身的优惠/奖励，具体以活动官方页为准。
- 怎么领：看分类活动列表，点进官方活动页核实后再参加；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 48、每日自动更新、未归档。无付费/可疑下载要求（清单层面）。
- 注意：强警告——内容为 AI 抓取的博客/社区线报源而非官方页，作者明说不保证真实性，参加前必须去官方页核实，谨防钓鱼与过期活动，不要在不明链接填账号密码或绑卡。

### 33. student-perks（学生软件与云额度资源库，2026-12-31 新增验证通过）

- GitHub：https://github.com/jhaxce/student-perks
- 网站：无独立官网，项目页即官网
- 说明：学生软件/云额度优惠资源库，分类汇总学生免费档与折扣（云额度、开发工具等）。
- 能领什么：各服务的学生免费额度/优惠，具体以服务官网为准。
- 怎么领：有学生身份的按条目去官网用学生邮箱/ID 验证领取；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 59、最近提交 2026-12-26、未归档。无付费/可疑下载要求（清单层面）。
- 注意：多数需学生 ID/大学邮箱验证、含付费折扣混排，只挑真正免费项；无学生身份不要伪造验证。

### 34. dsh-checkin-all（15 家 AI 产品每日自动签到插件，2026-12-31 新增验证通过）

- GitHub：https://github.com/AIcivilization/dsh-checkin-all
- 网站：无独立官网，项目页即官网
- 说明：DeepSeek Harness 插件，15 家 AI 产品每日自动签到（MiniMax Code/Qoder/Trae/WorkBuddy 等，支持多账号）+ Epic 免费游戏提醒 + DIY 签到定义。
- 能领什么：各平台每日签到额度/积分与 Epic 限免提醒，具体以各平台规则为准。
- 怎么领：按 README 安装插件、配置自己账号后开启定时签到；工具本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 33、提交 2026-12-23、未归档；代码审计零依赖、出网全为官方域、无遥测，凭据存本地 0600 明文文件。
- 注意：① DIY JSON 定义可把 Cookie 发往任意 URL，勿导入来路不明的定义；② 自动化签到可能违反部分平台条款，账号风险自担；③ 凭据文件只放自己设备，不要上传分享。

### 35. dsh-model（免费模型池聚合+签到中转，2026-12-31 新增验证通过）

- GitHub：https://github.com/AIcivilization/dsh-model
- 网站：无独立官网，项目页即官网
- 说明：聚合各家官方免费额度成免费池 + 14 家签到 + OpenAI 兼容地址中转，出网清单公开。
- 能领什么：各家免费档模型调用额度，具体以各平台为准。
- 怎么领：按 README 部署、填自己各平台凭据后用兼容地址调用；工具本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 56、提交 2026-12-28、未归档；出网清单公开、无遥测。
- 注意：① WorkBuddy 接入会解密桌面凭据，有条款/账号风险；② 免费池手动添加模型防误扣费；③ 与 dsh-checkin-all 签到重叠，二选一勿双开；④ 敏感内容优先官方直连，不要把 key 交第三方代管。

### 36. cloudcredits.io（创业云额度目录，2026-12-31 新增验证通过）

- GitHub：https://github.com/t3-sh/cloudcredits.io
- 网站：https://cloudcredits.io
- 说明：创业工具/云额度 credits 目录，逐项给出额度与申请入口。
- 能领什么：各服务商创业/开发者 credits（如 Browserless、Cerebras 个人可领项），具体以各 deal 官网为准。
- 怎么领：打开目录挑符合资格的 deal，去官网申请；目录本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 93、未归档；官网抽查 8 个 deal：2 个绑卡且明标（Azure/Akamai）、4 个需创业/YC/开源资格、2 个个人可领。
- 注意：强警告——内容 2025-10-20 后未实质更新，金额可能过期（个别页与官网不符），申请前以官网为准；多数需公司主体，不要伪造资格；绑卡项直接跳过。

### 37. Rainyun-QingLong（雨云青龙自动签到，2026-12-31 新增验证通过）

- GitHub：https://github.com/LMTXQ/Rainyun-QingLong
- 网站：无独立官网，项目页即官网
- 说明：雨云青龙面板自动签到脚本，每日 500 积分，自动续费/提现默认关闭。
- 能领什么：雨云每日签到积分，可兑换服务，具体以雨云控制台为准。
- 怎么领：部署到自己青龙面板、填自己雨云账号后定时运行；脚本本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 83、提交 2026-12-21、未归档；凭据只进自有青龙。
- 注意：① 密码明文存自己面板，面板不要公网裸奔；② Cap 人机验证自动化有封号风险；③ 海外 IP 可能需可信代理；④ 兑换免费机器需实名以控制台为准，不要为了积分绑卡付费。


### 38. awesome-free-ai（319 个免费 AI 服务清单，2026-12-31 新增验证通过）

- GitHub：https://github.com/yanstd888/awesome-free-ai
- 网站：https://awesome-free-ai.yanstd.dev/
- 说明：319 个服务、288 个人工核实的免费 AI 服务清单，每条含免费内容、限制（catch）、来源与核查日，可筛免绑卡/免注册。
- 能领什么：各家 AI 服务的免费档/额度，具体以清单条目与官网为准。
- 怎么领：打开网站按免绑卡/免注册筛选，点进条目去官网注册使用；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 85、推送 2026-12-30、未归档；官网实测可打开（200）。
- 注意：含网关/中转类条目，敏感内容勿传、key 勿交第三方代管；以条目核查日与官网最新说明为准，绑卡项直接跳过。

### 39. AutoClaw-Daily（AutoClaw 每日签到脚本，2026-12-31 新增验证通过）

- GitHub：https://github.com/L0NE-6/AutoClaw-Daily
- 网站：无独立官网，项目页即官网
- 说明：国内/国际版每日签到 + 流水回读，支持青龙面板与 GitHub Actions 部署。
- 能领什么：AutoClaw 每日签到奖励，具体以平台规则为准。
- 怎么领：按 README 部署到自己青龙/Actions、填自己凭据后定时运行；脚本本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 7、v1.1.0（2026-12-29）、未归档、open issue 0。
- 注意：登录路线——国内版短信登录需手机号，国际版需提取桌面凭据；Token 只放自己 Secrets/面板，不要交给第三方代跑。

### 40. Loomy-Daily（Loomy 每日积分签到脚本，2026-12-31 新增验证通过）

- GitHub：https://github.com/L0NE-6/Loomy-Daily
- 网站：无独立官网，项目页即官网
- 说明：每日积分签到 + 8 个新手任务，双回读确认结果。
- 能领什么：Loomy 每日积分与新手任务奖励，具体以平台规则为准。
- 怎么领：按 README 部署到自己青龙/Actions、填自己凭据后定时运行；脚本本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 5、v1.1.0（2026-12-29）、未归档、open issue 0。
- 注意：登录路线——短信登录需手机号；Token 只放自己 Secrets/面板，不要交给第三方代跑。

### 41. GameBuddy（浏览器扩展领免费游戏，2026-12-31 新增验证通过）

- GitHub：https://github.com/SimpliAj/GameBuddy
- 网站：无独立官网，项目页即官网（商店版 v2.0.7）
- 说明：浏览器扩展，自动领取 Steam/Epic/GOG 免费游戏；不存密码，用浏览器已有会话。
- 能领什么：各商店限时免费游戏，具体以商店活动为准。
- 怎么领：安装扩展并登录各商店账号后开启自动领取；扩展本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 28、推送 2026-12-26、未归档、open issue 0。
- 注意：manifest 权限含 <all_urls> 较宽、新项目尚无 issue 沉淀；自动化领取可能违反商店条款，封号风险低但非零，介意勿用主账号。

### 42. awesome-education（学生教育优惠清单，2026-12-31 新增验证通过）

- GitHub：https://github.com/lusfern/awesome-education
- 网站：https://awesome-edu.com
- 说明：学生教育优惠清单，2026-12 审计移除失效项。
- 能领什么：学生专属的云额度、软件授权与折扣，具体以各服务官网为准。
- 怎么领：打开清单挑符合身份的项目，去官网用学生邮箱/ID 验证领取；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 2219、推送 2026-12-26、未归档。
- 注意：个别行已过期（如 DigitalOcean/Copilot 相关行），国内云学生行请复核官网；多数需学生验证，无学生身份不要伪造。

### 43. YYB-GO-Script-i（青龙脚本库，46 个脚本白名单订阅，2026-12-31 新增验证通过）

- GitHub：https://github.com/lcmovie/YYB-GO-Script-i
- 网站：无独立官网，项目页即官网
- 说明：46 个青龙签到/领券脚本，支持白名单订阅只拉想要的脚本。
- 能领什么：各平台签到积分/优惠券，具体以各平台规则为准。
- 怎么领：用白名单订阅拉取选定脚本到自己青龙面板、填自己凭据后定时运行；脚本本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 362、推送 2026-12-30、未归档。
- 注意：黑名单 jd_cookie/elm_cookie 等 Cookie 同步脚本不要启用；微信登录态需自建服务保管；自动化签到有封号风险，凭据只放自己面板。

### 44. WebMoniter（签到任务监控系统，2026-12-31 新增验证通过）

- GitHub：https://github.com/666fy666/WebMoniter
- 网站：无独立官网，项目页即官网
- 说明：30 个签到任务的监控系统（v2.6.1），自托管部署。
- 能领什么：各平台每日签到奖励的统一监控与执行，具体以各平台规则为准。
- 怎么领：按 README 自托管部署、配置自己账号后开启任务；工具本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 75、推送 2026-12-30、未归档。
- 注意：强警告——部署较重、凭据集中存 config 明文，后台绝不要暴露公网；只在自己设备/内网运行，定期备份并限制访问。

### 45. zeekr-checkin（极氪 App 自动签到，2026-12-31 新增验证通过）

- GitHub：https://github.com/m20104600/zeekr-checkin
- 网站：无独立官网，项目页即官网（极氪官方站为 zeekrlife.com）
- 说明：中国极氪 App 自动签到（签到/步数/任务/领碎片·能量球·极值），支持 QX/Loon/Stash/Egern/青龙，无远程控车功能。
- 能领什么：极氪 App 签到碎片/能量球/极值，仅限中国极氪账号，日本账号价值约等于零。
- 怎么领：按 README 在自己设备/面板配置自己 Token 后定时运行；脚本本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 59、提交 2026-12-26、未归档；Token 只存自己设备/面板。
- 注意：强警告——默认 CAPSHOW=1，抓 Token 的通知会明文显示完整 Bearer Token 且出厂未预置关闭，首次打开前手动设 CAPSHOW=0 或改手填；Egern 版恒显示完整 Token 且点通知复制到剪贴板无法关闭，介意勿用 Egern 抓取；抓完关抓取与 MITM，勿截图分享通知。

### 46. free-llm-api-hub（99 家免费/试用模型 API 数据集，2026-12-31 新增验证通过）

- GitHub：https://github.com/pacocartones/free-llm-api-hub
- 网站：https://freellmapihub.com
- 说明：99 家免费/试用模型 API 数据集，每条含核查日期与官方文档链接，逐行标注免卡/免手机号/需绑卡/可商用，单列明确不免费名单，提供 JSON 与 MCP。
- 能领什么：各家模型 API 免费档/试用额度，具体以官网为准。
- 怎么领：打开网站按免卡筛选，点官方文档链接去官网注册取 key；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 231、推送 2026-12-28、未归档。
- 注意：含一次性试用与需绑卡条目，并非全部免卡，绑卡项跳过；评分带主观性、AI 辅助维护已披露，以官网最新说明为准。

### 47. awesome-freellm-apis（20 家 242+ 免费模型清单，2026-12-31 新增验证通过）

- GitHub：https://github.com/open-free-llm-api/awesome-freellm-apis
- 网站：无独立官网，项目页即官网（含中文版）
- 说明：20 家、242+ 免费模型，每日同步（2026-12-30），标注免卡/手机号/实名、Base URL、限速与官方取 key 入口。
- 能领什么：各家免费模型 API 额度，具体以官网为准。
- 怎么领：按清单挑免卡项，去官方入口注册取 key 后按 Base URL 调用；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 7146、推送 2026-12-30、未归档。
- 注意：freellm.net 生态导流含付费 Plus/赞助，勿把 key 存进其在线 Vault；个别标注与同类清单冲突、部分模型可能已下架，以官网为准。

### 48. awesome-japanese-nlp-resources（日语 NLP 资源精选，2026-12-31 新增验证通过）

- GitHub：https://github.com/taishi-i/awesome-japanese-nlp-resources
- 网站：无独立官网，项目页即官网
- 说明：日语 NLP 精选资源索引，931 个 GitHub 条目 + 805 个 Hugging Face 条目，README 更新于 2026-12-29。
- 能领什么：日语模型/数据集/工具的免费资源入口（资源索引，非额度发放）。
- 怎么领：按分类找模型/数据集，点进原项目按其许可下载使用；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 1045、推送 2026-12-30、未归档。
- 注意：模型/数据集许可逐项确认，商用前看原项目 LICENSE；部分资源可能需 Hugging Face 账号。

### 49. bootstrapped-credits（无 VC 创业云/AI credits 清单，2026-12-31 新增验证通过）

- GitHub：https://github.com/aidenixai/bootstrapped-credits
- 网站：无独立官网，项目页即官网
- 说明：无 VC 创业公司的云/AI credits 清单，作者自报实得 $30,500，每行含核查日期。
- 能领什么：各云/AI 服务商的创业 credits，具体以各 deal 官网为准。
- 怎么领：挑符合资格的 deal 去官网申请；清单本身无需注册、无需绑卡。
- 验证：2026-12-31 深验通过：Star 73、推送 2026-12-10、未归档。
- 注意：多数需注册公司 + 官网 + 域名邮箱，批准后即开始倒计时，等要用时再申请；大额多为阶梯/provider code，不要伪造资格。

### 50. ql-scripts（青龙 22 脚本合集，白名单订阅，2026-12-31 新增验证通过）

- GitHub：https://github.com/lzwme/ql-scripts
- 网站：无独立官网，项目页即官网
- 说明：青龙 22 个脚本，含 MiniMax/Qoder/WorkBuddy/Trae 等签到；白名单 ql_|ql-、黑名单 backup|todo|deprecated。
- 能领什么：各 AI 平台每日签到额度/积分，具体以各平台规则为准。
- 怎么领：用白名单订阅拉取到自己青龙面板、填自己凭据后定时运行；脚本本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 440、推送 2026-12-28、未归档、open issue 0。
- 注意：订阅后先禁用 ql_alipan-clean（删文件）/ql_ModifySendNotify/whistle 插件/ql_identical 等敏感或无关脚本；whistle 抓参数法不懂勿启用；南航类优先 cookie/token 登录，凭据只放自己面板。

### 51. KGM-AUTO-CHECKIN（酷狗概念版 VIP 签到，2026-12-31 新增验证通过）

- GitHub：https://github.com/qfmc7040/KGM-AUTO-CHECKIN
- 网站：无独立官网，项目页即官网
- 说明：酷狗概念版 VIP 自动签到，支持 Docker 与 GitHub Actions 自建部署。
- 能领什么：酷狗概念版签到 VIP 天数/权益，活动随时可能结束，具体以酷狗为准。
- 怎么领：按 README 自建部署、填自己账号后定时运行；脚本本身免费、无需绑卡。
- 验证：2026-12-31 深验通过：Star 123、Fork 709、推送 2026-12-29、未归档。
- 注意：强警告——只自建，不要用公开试用站交 ID+密码；WebUI 若暴露公网必须设强密码并关掉默认密码（默认等于酷狗 ID）；Actions 部署需限仓 PAT 并设短有效期。

### 52. awesome-free-ai-apis（89 家免费 AI API 大全，2027-01-01 新增验证通过）

- GitHub：https://github.com/RitOnchain/awesome-free-ai-apis
- 网站：无卡子清单 https://github.com/RitOnchain/awesome-free-ai-apis/blob/main/providers/no-card.md
- 说明：89 个 provider（32 永久免费档、29 可续额度、28 一次性试用）、458 个免费模型路由，每家独立页面写清免费内容、限额、注册摩擦、OpenAI/Anthropic base URL 与模型 ID，附 Claude Code 接入与多 provider failover 指南。
- 能领什么：各家免费 API key 与额度（如 Google AI Studio、Groq、OpenRouter、Cloudflare Workers AI 等），82 家无需绑卡。
- 怎么领：先看 no-card 子清单，挑 provider 点进其页面，按官方链接注册（多为邮箱/Google/GitHub OAuth）建 key，再照页面给的 base URL 与模型 ID 调用；清单本身无需注册、无需绑卡。
- 验证：2027-01-01 深验通过：Star 3516、Fork 422、未归档、issue 活跃；逐项标注册摩擦（邮箱/OAuth、手机号、绑卡），README 内无 aff 链接。
- 注意：作者自标最后核验 2026-12-10，免费政策变化快，注册前以各 provider 官方页为准；少数条目需手机号或绑卡（如 NVIDIA NIM 需手机号），已逐项标注、避开即可；页面含作者赞助横幅与关注引导，与条目内容无关。登录路线：邮箱/OAuth 优先，勿为清单内任何一家绑卡。

### 53. awesome-builder-programs（学生/开源/创业免费额度清单，2027-01-01 新增验证通过）

- GitHub：https://github.com/doanbactam/awesome-builder-programs
- 网站：无独立官网，清单内均为各项目官方申请页
- 说明：汇总学生、开源维护者、创业团队与独立开发者可申请的 credits、grant 与免费工具，只收录官方项目页，并单列已暂停申请的项目，约 105 条。
- 能领什么：如 GitHub Student Developer Pack、Codex for Students $100 credits（美加学生）、Firecrawl 学生 10,000 credits、各类云/AI 创业额度等，金额与资格以官方页为准。
- 怎么领：按分类找到项目，打开官方页核资格（学生邮箱/地区/开源项目/VC 背书等），在官方站申请，不要通过第三方代申；清单本身无需注册、无需绑卡。
- 验证：2027-01-01 深验通过：Star 175、最近提交 2026-12-31、未归档；核 README 全文与分类，抽查 GitHub Education 官方页可达且福利仍在。
- 注意：很多项目有学生身份、地区或创业资格门槛，清单金额多为上限；申请前逐项核官方页，暂停区项目不要提前注册。登录路线：看清单无登录，申请走各官方站（多为 Google/GitHub/学校邮箱）。

### 54. CreditDaddy（AI 编程工具每日积分本地聚合领取，2027-01-01 新增验证通过）

- GitHub：https://github.com/techysy/CreditDaddy
- 网站：https://github.com/techysy/CreditDaddy/releases/latest（唯一官方下载渠道）
- 说明：本地运行的多账号管理 + 每日积分自动领取助手，覆盖 Qoder、WorkBuddy、ZCode、Trae、MiniMax、ModelScope、豆包、讯飞 Loomy 等产品线，带额度总览面板，AGPL-3.0 永久免费。
- 能领什么：各产品线每日签到/成长积分自动领取与余额汇总，本地守护进程定时轮询、已领自动跳过。
- 怎么领：从 GitHub Releases 下载对应平台包（或 Docker / npm 离线包），本地启动面板，逐个登录自己各产品线账号后开启自动领取；工具本身本地运行、无第三方托管、无需绑卡。
- 验证：2027-01-01 深验通过：Star 287、Fork 38、最近提交 2026-12-31、v1.9.0 Release 可达并提供校验和；确认本地监听 127.0.0.1、凭据本机加密存储、无付费版。
- 注意：强警告——敏感凭据工具，会读取本机客户端登录态并管理多账号会话，只用自己账号、只从官方 Releases 下载并核校验和，macOS 包未公证需右键打开；多账号与验证码自动处理有封号/风控风险，建议先单账号试运行，不要在不可信机器或 NAS 上裸奔面板。登录路线：各产品线走其官方登录（浏览器/手机号/验证码混合），凭据不交第三方。

### 55. auto-signin-kit（AI 编程助手自动签到工具箱，2027-01-02 新增验证通过）

- GitHub：https://github.com/hiclaw168-163/auto-signin-kit
- 网站：无独立官网，以 GitHub 仓库为准
- 说明：一个 CLI 统一管 WorkBuddy/CodeBuddy、Qoder CN、Trae CN、豆包电脑版的每日签到与奖励领取，注册系统定时任务后每天自动跑，带 SQLite 台账和只绑 127.0.0.1 的本地管理台，MIT 永久免费。
- 能领什么：各端每日签到积分/Credits、WorkBuddy 成长中心活动（旅行礼物、盲盒、连登兑换、断登补签）、豆包每日额度（README 称每日 200、周一翻倍），以各平台规则为准。
- 怎么领：装 Python 3.11+ 和 uv，`uv sync && uv tool install --editable '.[web]' --force`，先在本机登录各客户端，再 `auto-signin-kit init` 逐域启用并注册定时任务；也可单跑如 `auto-signin-kit qoder auto --dry-run` 先看可领项。工具本身无需绑卡、无需付费。
- 验证：2027-01-02 深验通过：Star 11、Fork 5、148 commits、未归档、最后代码提交 2026-11-27；核 README 全文、提交记录、issue #4 与凭据处理，代码搜索未见 token 上传/遥测上报，敏感值输出脱敏。
- 注意：强警告——工具会读取并解密本机客户端登录凭据，只在本机运行、切勿把凭据文件/令牌发给任何人，不要交第三方托管；WorkBuddy 活跃保底会自动发一条对话，介意者不要启用该域；只启用自己用得上的域（`--domain` 白名单逐域启用，不是全开）；Windows 定时任务仅在用户已登录会话运行，已知 Windows 上 WorkBuddy 加密凭据助手可能超时（issue #4）。登录路线：复用桌面端已登录态（或环境变量令牌覆盖），无需输入账号密码，无 Google/GitHub/验证码环节。

---

## 待验证

暂无公开收录的待验证项目。待验证的候选只记在内部，验证通过后才会移到上面的已验证列表。
