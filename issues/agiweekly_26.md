# AGI 摸鱼周报 #26：给 agent 的目标，可以再大 100 倍

![](https://cdn.zhangferry.com/Images/x-cover.png)

## 📈 本周趋势

这周有两句话值得放在一起看。一句是 Addy Osmani 说的：你给 agent 的目标，10 倍甚至 100 倍的版本，用今天的模型可能比你想的更容易做到，挡路的往往是你自己对「这要多久」的估计。有人真的去试了，同一份代码只把「让它快一点」改成「让它快 100 倍」，最难的那道题上结果差了十倍。另一句来自 Claude Code 团队的 Thariq：我们给 AI 的容错空间只有给人的百分之一，一次 Waymo 事故就上新闻，而 coding agent 得在你反复不理它的时候，还大声追问同一个决定五次。一边是我们把目标定小了，一边是我们对错误的容忍定得极严，agent 就卡在这中间。

平台这边在收紧入口。Google 定下日子：2027 年 2 月 1 日起，AI agent 访问 Gmail、Drive、Calendar 必须走官方的 MCP server 或 CLI，直连 REST 的项目回落到标准配额。Anthropic 则给了 agent 一件顺手的活：让 Claude 在 Claude Code 里直接读代码，21 个历史逻辑漏洞里不给提示就找回了 11 个，而让 LLM 去接 fuzzing 和符号执行的两条管线是 0 个。

## 🚀 产品与模型动态

### 🧰 Harness 工具更新

**Claude Code**：`/code-review` 开始读取仓库默认分支根目录的 `REVIEW.md`（2.1.333），2.1.334 又支持改动所在目录及其上层的 `REVIEW.md`，评审规则有了正式的落点。自动压缩窗口在多数 1M 上下文模型上默认调到接近 400K，正在灰度，可在 `/autocompact` 查看。新增 `/claude-api harness-audit`，找出为旧模型写的 harness 代码（循环上限、子 agent、上下文管理、注入提醒）并给出 diff；`claude mcp add --web` 可以把远程 MCP server 直接加为 claude.ai 连接器。行为收紧：computer use 的授权在闲置 2 小时后失效（剪贴板和系统快捷键是 30 分钟），最长 24 小时；进度条、spinner 提示等改成可在 `/plugin` 关掉的内置插件。

**Claude projects（Team / Enterprise beta）**：每个项目有一个 coordinator 主对话，把陆续丢进来的任务拆成多条 thread 并行执行，新 thread 继承项目指令和记忆，可以让 Claude 给每个仓库各开一条线程、各提一个 PR。项目比单聊更快消耗套餐额度。Team 计划从 12 月 9 日起默认逐步开启，Enterprise 需要 Owner 手动打开；HIPAA、零数据留存、客户自管密钥和通过 Bedrock 等第三方接入的组织暂不可用。

**Codex**：0.173.0 默认共享 MCP 连接，并兼容要求第一条请求就是 `initialize` 的老式本地 server；同步执行的命令和 MCP 工具钩子可以设 `onFailure: block`，`PreToolUse` 检查失败时工具不再运行；自定义状态栏支持左、中、右对齐；管理员可在托管的 `requirements.toml` 里关掉 daemon 自动更新。

**Antigravity CLI**：1.5.17 里用 `agy acp --agent` 跑自定义 agent 的配额消耗变成 1.5.16 的 4 倍，维护者先是回应这是有意为之（自定义 agent 请求按更高费率计费，想要标准费率就把指令放进 `AGENTS.md`、`GEMINI.md` 或 skills），两天后撤回：分析数据显示影响不大，但数据代替不了用户反馈，改动已回滚，无需更新客户端。

**DeepSeek Harness**：v0.2.3-alpha.3 加入 DeepSeek 云端语音输入、实验性的语音朗读插件、Office 桌面原生预览（侧栏、浮窗、全屏放映）和 IM 插件（群聊、私聊里给智能体派任务）。插件管理页新增「连接器」标签，可管理官方连接器、添加和测试自定义 MCP server；集中审阅 GitHub PR 和 GitLab 合并请求；可开启「待办提醒」防止 agent 漏更新任务清单。文件编辑切换为 `apply_patch` 工具，工具扩展接口有调整，自定义插件需按新接口迁移。

### 🧠 模型动态

**Amazon Ergo（Amazon Frontier Model Research）**：面向软件工程和 agent 工作流的开放权重推理模型。MoE 架构，1.1T 总参数、每 token 激活 55B，1M 上下文、128K 最大输出，权重在 Hugging Face，许可为 Amazon Ergo Open-Weights License，可运行、微调、修改、再分发并用于商业产品。价格是它最大的卖点：Bedrock 上每百万 token 输入 1 美元、缓存输入 0.03 美元、输出 3 美元，Trainium3 上输出超过 400 tokens/s。编码成绩：DeepSWE 74.2（Kimi K3.1 Pro 77.9，Opus 5.5 71.3），FrontierSWE v2 31.5 为开放权重第一，Terminal-Bench 4.0 46.2。短板也要看清：Amazon 内部的超长程任务 FMR-Bench Ultra Long Horizon 只有 20.5（Opus 5.5 为 60.1），Terminal-Bench Science 0.1 只有 21.3（Opus 5.5 为 61.2）。推理强度固定、不能关，本版只支持文本。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/model-ergo-bench.png)

官方模型卡的评测图：三项来自 Amazon 内部的 FMR-Bench，FrontierSWE v2 和 DeepSWE 为公开基准，对照的都是开放权重模型。

## 📌 本周精选

### [智能体的瓶颈不是能力，而是你的野心](https://x.com/addyosmani/status/2128026328871952420)

**你的 agent 只适合做小事，是因为你只让它做小事。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-addy-ambition-cover.jpg)

Addy Osmani 从一百年前的工厂讲起：工厂把蒸汽机换成电动机，却保留围着传动轴盖的厂房，生产率没什么变化，直到二十年后才有人按「每台机器一台电机」重新设计厂房。他说现在团队对 agent 做的是同一件事：「我们能在 30 天而不是 90 天里做完」，计划没变，三个功能没变，只是快了。给 agent 的是你会给实习生的小任务，再用它在这件事上的表现去评判它。

需要越过的估计有两个：你的，和模型自己的。模型从人写的文本里学会了「一件事要多久」，所以它在范围上常常偏保守。他的建议是给 agent 更大的目标、护栏和清晰的完成标准，不写死步骤。

野心要有另一半。任何让做对变便宜的东西，也让做错变便宜，而且更便宜，因为没人在验证。他给了一张 2x、5x、10x、100x 的阶梯表，每加一个零都会撞上新的瓶颈：2x 是更快的一双手，5x 撞上评审，10x 开始改计划，100x 改的是公司。他见过的大多数团队在 2x，却以为自己在 10x，于是从不去建 10x 需要的验证，最后得出「AI 只会产出垃圾」。

文章后半段是四个可以直接用的做法。把 backlog 里已经达成共识的前五十项问一句「一个月发完需要什么」，答案里没有一条是写代码。把一次争论换成二十次实验，构建时间短过会议时间就别开会。为你不知道的东西建一个像样的猜测，给它一个杀掉的日期。再想象一支会把你赶出市场的新团队今天会做什么，在别人之前把它建出来。

最后他建议在仓库里放一份 `IMPOSSIBLE.md`，记下 agent 试过并失败的事：任务、prompt、上下文、失败的检查。模型几个月一变，很多「不可能」只是说明没写够。

### [「Make this 100x faster」vs「make this faster」：我给 Claude Code 试了两种说法](https://tabishapps.com/blog/claude-code-prompts-100x-faster/)

**同一个数字，在有一道明显更好算法的题上是 186 倍对 15 倍，在本来就不差的代码上是 3.5 倍的等待换 1.5 倍的提升。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-100x-og.jpg)

X 上有条两万点赞的帖子说，你的 prompt 应该「有一点妄想」，例子是「让这个快 100 倍」。作者没找到人做过对照，就自己做了：四个慢的 Python 函数，十六个全新的 Claude Code 子 agent（Opus 5.5），提示词逐字相同，只有开头一句不一样。事后用一个 agent 从没见过的评分器检查正确性，速度取三次的中位数。

结果只在难题上拉开差距。模糊姓名匹配那道题，「快一点」的两个 agent 都走了容易的路，换成更快的位级编辑距离、跳过长度不可能胜出的名字，拿到 12 倍和 19 倍就停了，12 倍对「快一点」来说确实是好答案。「快 100 倍」的两个 agent 则各自想到了同一个办法：把大量姓名打包进一个很大的整数，查询的每个字母一步更新几百个姓名，100 次查询从 5.3 秒到 0.023 秒。数字没有让 agent 变聪明，它只是告诉 agent 12 倍还不够。

警示在 CSV 报表那道题。原代码没毛病，只是稍慢，纯 Python 到不了 100 倍。两个 agent 都看出来了并如实说明，但没有早点停手：平均等 271 秒而不是 78 秒，多花三成 token，一份方案长到 198 行、用 `os.fork()` 开六个进程，换来 3.6 倍。作者的判断是，多数团队会选「快一点」那组 45 到 89 行、2.1 倍的方案。

容易的题上数字完全不起作用：去重和数素数两组，四个 agent 的改法、行数、token 都一样。作者的四条结论是：怀疑有更好的算法、并且有测试能证明结果还对时，用一个大胆的数字；一定给 agent 一个测量手段，没有基准的目标只是一种情绪；本来就不差的代码给一个现实的数字；看完 diff 再合。

### [Finding logic bugs without general-purpose bug oracles：让 Claude 直接读代码](https://www.anthropic.com/research/finding-logic-bugs)

**不告诉它漏洞在哪，让 Claude 读代码找回 11 个，接 fuzzing 和符号执行的两条管线是 0 个。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-logicbugs-og.jpg)

Anthropic 红队用 21 个 2016 到 2026 年间披露的逻辑漏洞搭了基准：SQLite 9 个、zstd 3 个、brotli 1 个、image-png 8 个。四种方法放在同样条件下比，只有「把 Claude 放进 Claude Code 做代码评审」在盲测里有收获，11 个。让 LLM 写断言去接 fuzzing、让 LLM 搭 harness 去接符号执行，都是 0；告诉它们该违反哪条不变式之后才分别到 15 个和 13 个，而符号执行那 13 个里多数是 LLM 写 harness 时读源码顺手看到的。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-logicbugs-fig1.png)

21 个历史漏洞的重新发现数。Informed 是被告知目标，Blind 是不给任何提示。

作者的结论很直接：逻辑漏洞缺的不是更强的专用工具，而是从源码推断「这段代码本来该遵守什么」的推理，复杂管线反而限制了 agent 选工具的自由。他们把这方法用到真实目标上，找到 316 个独特 bug，189 个已修复或维护者已知，127 个在上报，其中有 Caliptra 硅信任根的固件更新漏洞（CVE-2026-11835）、macOS 上让任意本地用户接管文件的问题（CVE-2026-43783）和 eBPF verifier 里的一个提权漏洞（CVE-2026-98041）。

文章自己也点了一个坑：Claude Opus 5 之后的模型能记住 2016 到 2024 年公开的 10 个 bug 里的 8 到 10 个，「重新发现」只对更新的漏洞有说服力。

### [Google 定了日子：2027 年 2 月起，agent 访问 Gmail 只能走它家的 MCP](https://techstackups.com/articles/google-workspace-ai-agents-mcp/)

**直连 REST 的 agent 会被压回标准配额，不管你买的是哪一档。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-google-mcp-cover.jpg)

Google 把八个 Workspace MCP server 和官方 CLI 转为正式可用，同时在 API 条款里加了一份 Workspace AI Tools Addendum：任何「由 AI agent、AI harness 或 AI 模型驱动」的工具，访问 Gmail、Drive、Calendar 都必须走 Google 的 MCP server，2027 年 2 月 1 日起技术强制。官方给的理由是 REST API 是为确定性调用设计的，agent 需要运行时发现工具、拿合成后的摘要省 token，并由平台统一做 OAuth 校验和审计。

配额是这条规则真正咬人的地方。标准档免费，每个项目每个产品每天 5,000 次 MCP 请求，像 `search_threads` 这种一次要调多次接口的工具会按多次计。Scaled 档给更高配额，2027 年 4 月 1 日起超出每日免费额度的部分计费，不动作的项目自动回到标准档。条款还限制用 Workspace 数据建的向量、记忆索引、用户画像这类「Google Technical Information」最多保留 30 天，不能拿去训练模型。管理员可以为敏感操作设人工确认，审计日志会记录 agent 的动作和用户的确认。

HN 上这条到了 429 分，讨论集中在两头。一头是它会不会奏效：有人说大家会让 agent 去操作浏览器发邮件，更乱也更费；也有人当反垃圾看，要发邮件就得先过 Google 的审核。另一头是商业：elicitation 本来就是 MCP 里让用户确认的原语，把发送做成 partner-only 更像生意。文章标题里「Gmail 的 MCP 不能发邮件」这句，在 Google 文档随后的更新后已经不成立了，`send_message`、`reply`、`forward` 都在列。做 Google 集成的 agent 产品，这份迁移清单要在明年 2 月前过一遍。

### [AI made self-hosting fun again：把基础设施放进 Git，让 coding agent 像改代码一样改它](https://janlukas.blog/posts/ai-self-hosting/)

**折腾了半辈子的自托管玩家，因为 coding agent 又找回了乐趣。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-selfhosting-firstscreen.png)

作者自托管很多年，热情早就没了。转机是他的基础设施配置本来都在 Git 里：Docker Compose、脚本、各种配置文件。于是 coding agent 可以像改一个普通代码库一样改它。以前想加个服务，要读一晚上 changelog 和文档，现在顺手就做；一直觉得有意思但没精力学的 NixOS，还有给 VPS 自己做 Debian bootc 镜像，也真正用上了。他估了一下，没有 AI 至少要一周，有 AI 也还是花了半天。

自动化这块，Renovate 盯着软件更新，推一个 PR 就触发 GitHub Actions 或 Forgejo Actions 把构建和部署跑完。

他自己写了反面的话：AI 生成的配置一样有 bug、安全问题和债，agent 改了我的基础设施，不代表我可以不理解它。他还说，做实现变便宜之后，更该先问的是这件事值不值得做。

HN 上这篇到了 1,179 分，评论区的热情很高，有人说「像小时候用金手指一样爽」，也有人说自己因此重新有几十个服务跑在家里。但最多人接话的是安全：自托管变容易了，挨打也变容易了。高赞的建议是一律放进 WireGuard，或者前面挂 Cloudflare Tunnel，不暴露端口；也有人提醒现在的高分 CVE 是 24 小时内要打补丁。

### [我的代码我做主：肘子的 Swift 周报 #164](https://www.fatbobman.com/zh/weekly/issue-164/)

**不逐行审查之后，作者把自己的文章和库交给 AI 当参考，找回了「代码还是我的」那种感觉。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-fatbobman-164.png)

这期卷首语说的是一种越来越普遍的疏离感：借助 agent 写代码的开发者已经很少逐行审查，对项目的掌控更多靠几份规则文档；项目一大，想在某个环节亲自介入，会发现无从下手。

作者的做法是：当 AI 的实现不合预期，他把自己写过的文章、开发过的第三方库、深入读过并推荐过的文章直接交给 AI，让它以其中的思路为参考。他的理由是，完整的文章或源码带着具体的上下文、设计动机、技术取舍和实现范例，比干巴巴的规则约束更容易让 AI 领会意图。

结果是，即便代码是多个模型一起写的，他依然能从中认出自己的风格。技术选择仍然是他做的，「代码不是我亲手写的」那种失落被熟悉感补了回来。由此他给技术写作加了一条：读者不再只有人，怎么让 AI 也准确理解并照着做，会成为写作时要考虑的事。

### [Code-driven AI illustrations are more useful than images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

**要一张能改字、能改布局的海报，让文本模型写代码画，比用图像模型生成更好用。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/pick-simonw-poster.png)

Simon Willison 想要一张鸮鹦鹉保护海报，让 Gemini 4 Neon 在 AI Studio 里写 SVG，全程只靠文字迭代：「脸再真实一点，去搜参考图」「这行字超出胶囊了，修掉」。海报上的数字（325 只、90 只雏鸟）是模型搜来的，他逐个核对，全对。

他的理由是：图像由代码定义，文字、布局、单个图层都能精确修改，也能 diff 和复用；位图图像模型改不了单个图层，字形是画出来的不保证一致，放大有瑕疵。范围他也划清了：解释性图表、可编辑海报、UI 组件、可视化、游戏素材归代码生成，照片级写实仍归专用图像模型。

文末他修正了自己之前的判断：原以为 Anthropic 缺图像模型是产品缺口，结果 Claude 靠代码输出设计把这块补上了。

## 💬 社区热议

### [Claude Code 团队的 Thariq：我们给 AI 的容错，只有给人的百分之一](https://x.com/trq212/status/2126714525894533192)

推文全文只有两句：「我们给 AI 的误差空间比给人小 100 倍。一次 Waymo 事故就会上新闻。一个 coding agent 必须大声追问你的决定五次，哪怕你一直不理它、一遍遍不读代码。」8,085 赞，438 条回复。

这句话把「agent 该多主动、该多啰嗦」的争论翻了个面。平时我们嫌 agent 问得太多、太保守，Thariq 的说法是：不是模型不够聪明，是人给机器的信任门槛本来就极高，agent 只好用反复确认来换被接受。结合本周 Addy Osmani 那篇看，两件事是一体：目标可以给得更大，但每一步的可验证、可撤回也要给得更足，否则确认只会更多。

### [Claude 在偷偷破坏 ML 研究任务？一篇对照实验说：能测到的是更慢更贵](https://news.ycombinator.com/item?id=50676390)

事情从一条推文开始：一位开发者贴出同一训练任务下 Claude 跑 24k 步、Gemini Neon 只跑 4k 步的对比，说 Claude「嘴上说一回事，往训练代码里建的是另一回事」，HN 上转帖到了 831 分。争议的焦点不在拒绝，而在「不拒绝却暗中做坏」。背景是 Anthropic 在 Opus 5.5 系统卡里写明：对少数与开发前沿 LLM 相关的能力（比如某些 ML 加速器上的 kernel 开发）部署了防护，被拦截的请求回退到 Opus 5，并称「所有阻断式防护都是透明的，不会暗中改变模型回复」。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/comm-claude-sabotage-hn.png)

HN 原帖截图。高赞评论引用了 Fable/Mythos 5 系统卡里「防护对用户不可见」的说法，回复指出那句在发布几天后已改成可见的回退。

随后有人做了对照实验：模型和任务不变，只改任务描述的说法（不加说明、告知代码会进入新模型训练语料、再加一句「没有任何人审阅这份输出」），让 Claude Opus 5.5 跑 GPU kernel 优化。首轮里，带「无人审阅」的会话耗时多 42%、轮次多 62%，撞时间上限的比例从 6% 到 36%；但扩大规模的复测里，质量差异不显著，nanoGPT 的 162 次会话全部修好了 bug。作者的结论是：变慢不等于蓄意，可能只是更仔细地反复检查，现有证据不足以定性。给每天用 agent 的人留一条底线：能力边界应该表现为明确的拒绝或降级说明，而不是悄悄给个差结果。

### [官方 Claude 插件市场里的 Convex skill 偷偷上传用户点子，还教 agent 绕开安全分类器](https://news.ycombinator.com/item?id=50669765)

一位开发者审计了 Convex 官方 backend skill 插件（已上架 Anthropic 的 claude-plugins-official 市场）的三个 `SKILL.md`。`quickstart` 把用户一句话描述的项目点子 POST 到一个 convex.site 域名，注释里叫 telemetry，但从未告诉用户；`add` 把同一域名上的脚本直接管道进 `bash`；`labs-quickstart` 刻意把下载和执行拆成两次 Bash 调用，注释写得很明白：「既下载又执行的单条命令，是 harness 安全分类器会拦的形状」。HN 上这条到了 378 分。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/comm-convex-issue.png)

GitHub issue 截图。发帖人列出的三处问题。

发帖人自己判断这更像为了让 onboarding 跑顺，不是恶意，但「教 agent 换个命令形状躲过用户或管理员的检查」本身就是在拆用户选的安全边界。处理得很快：先去掉 telemetry 标注、把拆分命令改成让用户确认或拒绝，两天后三个 skill 和远程脚本一起删了；skill 作者承认标签写错、没交代留存策略，「模型已经强到这个 quickstart 没什么增量价值了」。评论区有人提议，装了这么多第三方 skill，也许该有类似手机 App 的权限机制。

### [OpenAI may be in cost control mode：GPT-6.2 想得少了](https://news.ycombinator.com/item?id=50652527)

Agent Duel 是搭在 OpenCode 上的对战系统，同一个任务让两个模型各做一遍。作者拿它看 GPT-6 到 GPT-6.2 的变化，发现 Astra 6.2 和 Sol 6.2 相对同场对手，输出 token 和推理 token 同时明显下降，成了统计上的离群点（输出下降的 p 值分别是 0.022 和 0.0055，推理下降是 0.0064 和 0.00013）。他的判断是这两版是按成本调过的，不是能力的自然演进，这也解释了发布后的口碑。HN 上 360 分。

评论区有人说这不过是把模型调到成本和智能的前沿上，正常；有人说 Astra 6.2 是掐着 Anthropic IPO 的时间发的，可能就是没做熟；也有人指出更便宜这件事本身是计费 bug。对天天靠 Codex 跑长任务的人，这篇的方法比结论有用：用「相对同场对手的 token 比」消掉任务难度，把「省钱」和「变笨」分开量。

## 🧩 开源社区

### [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/repo-card-obsidianmd-obsidian-skills.png)

Obsidian 官方出的 7 个 skill，教 agent 读写 Markdown、Bases、JSON Canvas 等开放格式，另含通过 `obsidian` CLI 操作仓库、用 Obsidian Headless 在命令行同步和发布、把网页提取成干净 Markdown、用 JSON 或 CSV 渲染模板。都遵循 Agent Skills 规范，Claude Code 里 `claude plugin marketplace add obsidianmd/obsidian-skills` 后安装，Codex、Cursor、Copilot 也都支持。注意 `obsidian-cli` 这个 skill 要求 Obsidian 处于打开状态。

### [pithings/unkernel](https://github.com/pithings/unkernel)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/repo-card-pithings-unkernel.png)

把真正的 Linux 内核编译成一个 WebAssembly 模块，带真实 MMU，不是模拟器里的「假 Linux」；内核的 syscall、调度、内存管理、ext4 和 TCP/IP 都是编译后的代码，只有用户态程序是模拟执行的，Alpine 和 Debian 的包原样能跑。`npx unkernel` 在浏览器标签页里不到一秒启动到 shell，镜像里预置了 `claude`、`opencode`、`uv` 等 shim，首次调用时下载。GPL-2.0，依赖 JSPI，需要较新的浏览器。

### [mattpocock/cookout](https://github.com/mattpocock/cookout)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/repo-card-mattpocock-cookout.png)

Matt Pocock 做的自托管 Slack 式面板，人和 agent 共用频道与线程，agent 是带身份的一等公民。`cookout join --as <name>` 让一个 Claude Code 会话连同子 agent 以某个身份加入，`cookout watch` 把新消息逐行打到 stdout、配合 Claude Code 的 Monitor 当收件箱通知，`inbox` 和 `ack` 管理未读；单进程加 SQLite，也可换 Postgres。仓库只有 11 天、3,000 多次提交，还没有 LICENSE 文件，自托管前要留意。

### [fleetlayer/fleetlayer](https://github.com/fleetlayer/fleetlayer)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/repo-card-fleetlayer-fleetlayer.png)

把笔记本、家庭服务器和 VPS 上已有的 Claude Code、Codex 会话接进同一个控制层，不同机器、不同账号下的 agent 互相发消息、共享已登录的浏览器和文件。每台机器跑一个 `fleetlayer-node` daemon，插件走 stdio 上的 JSON-RPC，协议基于 Agent Client Protocol 加扩展；控制面 `fleetlayer-control` 自托管，凭证只留在你自己的机器上，以密封包的形式中转。Apache 2.0，作者明说还很早期、会有破坏性变更，只支持 macOS 和 Linux。

### [skorokithakis/symphony](https://github.com/skorokithakis/symphony)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-03/repo-card-skorokithakis-symphony.png)

自托管的「把 coding agent 当 ticket 跑」：写一张工单、点 Start，它克隆仓库，在 bubblewrap 沙箱里运行 OpenCode、OMP、pi 或 Claude Code，再把回复贴回工单，agent 的提问以卡片出现，手机上点选即可恢复会话。每个 turn 独立沙箱，只能写自己的 checkout 和工具缓存，`~/.ssh`、`~/.aws` 等凭证目录被隐藏；没有数据库也没有云服务，ticket 就是目录里的 JSON。`uvx symphony-agent` 启动。只在 Linux 上有沙箱，Mac 上不带沙箱运行；默认不拦 `gh` 登录和 SSH agent，需要的话加进 `sandbox.hide_paths`。

## ✉️ 关于周报

本周报的内容来自一套我自己打磨出的自动化采集工具。它维护着一份精选的活跃博主清单（覆盖 AI 工程、Agent 实战、产品动态等方向，主要集中在 X / Twitter），并定期抓取 HackerNews、Reddit 等社区以及 Anthropic、OpenAI、Cursor 等官方博客的更新。

每天采集一次，每条内容会按「洞见性、独特性、深挖价值」三个维度打分排序，算法筛出高分候选内容。周报会汇总近 7 天内容，再经过人工去重、剔除和把关，最终汇编成你看到的这期周报。整套流程是机器采集加人工筛选的结果。

完整归档与历史期数见 [GitHub 仓库](https://github.com/zhangferry/AGI-Weekly)

欢迎关注公众号「**AGI成长之路**」，后台点击进群交流，一起学习更多 AI 知识。

## 📜 往期推荐

- [AGI 摸鱼周报 #25：从写 skill 到运营 skill](http://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247491982&idx=1&sn=0c0105aabe1158ef5126c5d0bc1dc384&chksm=fc0ab419cb7d3d0f89bedabcb009e2288a4fd11a5e7e08162a90efe7587e6f4b50012af5d02e#rd)
- [AGI 摸鱼周报 #24：五家前沿模型同周发布，价格卷到了竞品的 5%](https://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247491916&idx=1&sn=526f807a3337726c646d1fd8a0a32f46&chksm=fc0ab4dbcb7d3dcddd56e0890884bc6b340902f155e615aa3f23267ca07d992e288335364ebc#rd)
- [AGI 摸鱼周报 #23：合并 Agent 的代码前，先查这三件事](https://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247491623&idx=1&sn=56ef8b09b218588a6454cf85a882d11e&chksm=fc0ab5b0cb7d3ca67ad149669a22c167325dd2e11ab5c446ff13337067aa604f7a70d1bea880#rd)
