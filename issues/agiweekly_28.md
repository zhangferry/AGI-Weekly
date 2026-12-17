# AGI 摸鱼周报 #28：Skydive 来了，又有一批工作要被 AI 替代了

![](https://cdn.zhangferry.com/Images/x-cover.png)

## 📈 本周趋势

「把这段采访单独剪出来，左边那个人的声音调大一点，再导出一版。」这原本是发给剪辑师的修改意见。看完 Skydive 的演示，我发现这句话可以原封不动地说给电脑听了。两位用户就这样用语音操作 Premiere，调完曝光觉得效果不好，说一句「退回去」，接着调音量、导出成片。

我觉得，下一批容易被替代的就是这类活儿。要改哪里、改成什么样，提需求的人心里很清楚，找人帮忙是因为自己用不熟那套软件。以前让 AI 操作电脑，等它截完图、找到按钮，熟手早就干完了。这次 OpenAI 用同一个模型跑 OSWorld 2.1，换上 Skydive 后，做完一项任务的时间从约 11 分钟缩短到 2 分钟。

这周货拉拉也分享了一组数字。他们已经用上了 30 多个 agent 来执行运营策略，据团队统计，执行效率提高了 80%。我猜，这一轮替代最先影响的可能是那些还没招进来的人。业务量涨了，原本打算再招一个运营专员的团队，发现现有的几个人就能忙得过来。

## 🚀 产品与模型动态

### 🧰 Harness 工具更新

**[Claude Code](https://code.claude.com/docs/en/changelog)**：这周从 2.1.345 更新到 2.1.351。如果你只信任仓库里的某个子目录，Claude 跑 `git status`、`git diff` 和 `git log` 前会先问你，自动模式除外。在 macOS、Linux 和 WSL 的常规环境下，尝试用 `rm` 删除整个主目录、整块磁盘或顶层系统目录也会被拦下。

单个会话的子 agent 默认并发上限从 20 提到 64，内存不超过 4 GB 的机器上限为 32。含长时间 `sleep` 的命令可以转到后台继续跑。消息被判定涉及密码分析时，客户端会自动切换模型，Fable 5.2 切到 5.1，Opus 5.5 切到 5。另外还新增了 `/eval-builder`（付费用户测试版）、MCP 服务器事件订阅、远程 skill，以及指定联网搜索模型的 `CLAUDE_CODE_WEB_SEARCH_MODEL`。

有人[查了 1,901 个公开仓库](https://tobiaszander.de/agent-gates/public-repos/)的权限配置，发现其中 15 个几乎允许执行任意代码，问题多出在 `Bash(npx:*)` 这类看似无害的通配符上。

**[Codex](https://github.com/openai/codex/releases)**：从 0.178.0 起，符合条件的个人和商业账号如果没指定模型，新对话会默认使用 GPT-6.3 Astra。只想在当前对话里试试，选「Try in this thread」就行。现在可以先单独发 `/goal`，再描述任务，用 `/persistent` 切换常驻模式。即使 agent 正在等待，也能按 `Tab` 临时补充指令。如果服务商或网关支持支出统计，你可以在 `/status` 里查看月度开销，用到限额的 70% 和 85% 时会收到提醒。

`codex exec --json` 补上了之前漏掉的工具调用、钩子提示和子 agent 活动，脚本也能单独识别警告。切换、恢复或分叉对话时，各自的权限和工作区都会保留。

**[Skydive](https://openai.com/index/meet-skydive/)**：在 Mac 版 ChatGPT 里，说话或打字就能让它跨应用操作电脑。第一次用要授权「屏幕与系统录音」和「辅助功能」，之后按 `Control + 空格` 就能唤起。想接手时动一下鼠标，想退出就连按两次 `Esc`。鼠标速度可以单独调，刚上手不妨调慢一点，看清它每一步点了哪里。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/skydive-how-it-works.png)

[OpenAI 的示意图](https://openai.com/index/meet-skydive/)解释了它为什么快。过去，模型点一下就得等下一张截图，才能知道刚才那一下有没有点对。现在它能连续看到桌面画面，也能一边听你说话一边操作。

HN 上有人问，官方说的「快 10 倍以上」到底是怎么测的？从屏幕出现新信息到模型做出点击，Skydive 默认档的响应速度是原来的 17 倍，最快档是 26 倍。用同一个模型跑 OSWorld 2.1，做完一项任务的时间从约 11 分钟缩短到 2 分钟。[另一组实测](https://developer.aliyun.com/article/1799841)用 19 分钟连做了五件事。拖慢进度的，往往是浏览器没登录、发帖超了字数，或是弹窗还等着人点确认。

OpenAI 说，发消息、永久删除文件等操作前，Skydive 会暂停几秒，让你检查。它不保存屏幕录像和麦克风音频，但如果安全检查发现异常，可能会保留对话文字、屏幕内容摘要和操作记录。

Skydive 和 ChatGPT、Codex 共用额度，光听你说话也算。如果把一周的额度全花在 Skydive 上，Pro 100、Pro 200、Pro 500 默认档分别能用约 5、10、25 小时，Business Premium 约 5 小时。最快档只有 Pro 500 能选，一周约 2.7 小时。Skydive 首批开放给欧洲经济区、英国、瑞士以外的 Pro 用户和全球 Business Premium 用户。Windows 版还要再等，想在 Windows 或 Linux 上试试，可以看文末的开源项目 [Opensky](https://github.com/saadkamal/opensky)。

**[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/releases)**：0.3.0 这一周从 alpha 更新到 rc.4。现在可以在专门的页面审代码，从侧栏发起对话，或接着上次的会话继续做。新增的连接器管理页支持 Linear、Notion、腾讯文档、飞书、企业微信和钉钉，也能从 Codex 和 Claude Code 导入 MCP 服务器配置。聊天插件支持 QQ、Telegram、飞书和 Lark。配合新版 DeepSeek Flash，还能让模型直接操作电脑。

### 🧠 模型动态

**GPT-6.3 Astra（OpenAI）**：OpenAI 用 855 条建站需求测试了两代 Astra，评审在近八成的对比中更喜欢 GPT-6.3 做的网站。它在 Vals 的代码迁移测试中拿到 89.6%，这项测试要求换一种编程语言重写代码，同时保持原有行为。

在 OpenAI 公布的 Terminal-Bench 4.1 测试中，Astra 得分 67.3%，高于 Gemini 4 Neon 和 Claude Fable 5.2。每项任务的成本为 4.40 美元，Fable 5.2 为 49.98 美元。

新模型可以直接处理音频 token，把声音和画面里的动作联系起来。ChatGPT Plus、Pro 和 Business 用户的 Astra 用量额度是上一代的 3 倍，API 标准和快速两种模式都提速了 25%。[HN 的发布讨论](https://news.ycombinator.com/item?id=50857431)里，也有人更关心它的语音是否自然，写非技术文章时还会不会只顾罗列事实。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/model-gpt63-astra.png)

[GPT-6.3 Astra 发布页](https://openai.com/index/introducing-gpt-6-3-astra/)把各模型的得分和单项任务成本列在了同一个格子里，方便对照。

**[DeepSeek-V4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/updates/)**：网页端、App 和 API 已同步更新。API 仍用 `deepseek-flash`，价格不变。这次主要改进了需要连续操作电脑的长任务。在 DeepSeek Harness、Codex、Claude Code 和 OpenCode 里，模型可以在后台查看屏幕、操作应用，还能并行调用工具，在输出长度相近的情况下缩短等待时间。

按 DeepSeek 公布的数据，新版在 Claude Code 框架下测得的 Terminal-Bench 4.1 成绩为 61.1，OSWorld 2.1 的成绩为 83.3，后者只测了 82 道不能联网的题。官方还提到项目构建和自我改进能力有所提升。这一版由英伟达 GPU 和昇腾 950DT 联合训练。

## 📌 本周精选

### [Go 团队要求贡献者先读懂自己的代码，再请人审阅](https://go.dev/blog/llm-era)

**AI 写补丁越来越快，维护者却得花更多时间判断哪些改动值得合入。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/pick-go-gopher.jpg)

过去三个月，Go 项目收到的变更请求（CL，相当于 PR）超过去年同期的两倍。其中，「偶尔贡献」的提交量增至原来的三倍，最终合入的比例却减半，只剩 30%。这里的「偶尔贡献」包括通过 GitHub 发来的 PR，也包括过去半年没有合入过 CL 的人提交的改动。

做个原型，点几下看看能不能用，或许就够了。可编译器、数据库和基础库要维护很多年，别人的软件还要依赖它们。一个补丁即便通过了眼下的测试，维护者仍得判断，这个 API 有必要改吗？有没有更简单的做法？这些判断，初级工程师也得靠自己读代码、改代码慢慢学会。

Go 团队现在要求贡献者在请人审阅前，先自己审一遍，读懂每一处改动并对它负责。做了一半卡住了，照样可以标个 WIP 或「未经审阅的 LLM 草稿」发出来求助。不符合要求的提交，维护者可以直接关闭，反复违规者可能被禁止贡献。

团队还在考虑把规则写进 `AGENTS.md`，让新贡献者在提交时确认自己遵守了规则。Flutter、LLVM 和 Bytecode Alliance 也有类似规定。HN 上也有人认为，应用开发和底层软件维护对代码审阅的要求正逐渐拉开差距。

### [给 Codex 装上 Superpowers，三个模型里只有一个解出了更多题](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/)

**同样一批编程任务，Sol 装上插件后，解决率降了约 11 个百分点，单题成本接近原来的三倍。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/pick-superpowers-chart.png)

Randal Olson 从 Longtail-SWE 的难题集和 SWE-bench-Live 里挑出 42 个真实 issue，让 Codex 分别用 Sol、Terra 和 Luna 来做。每个模型都跑两组，一组装 Superpowers，一组不装。补丁必须通过全部必要检查，才算解决。

装上插件后，Sol 的解决率从 65.5% 降到 54.8%，单题 token 费用的预估中位数从 0.75 美元涨到 2.19 美元。Terra 的解决率也略有下降，只有 Luna 从 27.4% 升到 34.5%。Olson 猜测，模型本来就能自己安排步骤时，再让它照着插件规定的流程走，反倒可能多花工夫。

[Ajay Chavda](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models) 则记录了另一件事。他在自己的项目里装了个小扩展，七周内拦下 3,787 次违反 skill 明文规定的工具调用。比如，明明写着审阅者只能读代码，它还是会动手改代码。

他把发布前的检查交给脚本。测试要全部通过，审阅记录得齐全，界面截图要和设计稿对得上。只要还有一个 P0 或 P1 问题没解决，脚本就不放行。按这套规则，已有 869 次运行通过了发布检查，无需人工签字。

### [AI 查价格时，先把自己猜的数字填进了搜索框](https://www.danshapiro.com/blog/2026/12/search-smuggling/)

**搜「西雅图每小时收费 250 美元的治疗师」，当然能搜到。可你怎么知道这个价格在当地算高还是低？**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/pick-search-smuggling-og.png)

Dan Shapiro 和当心理治疗师的妻子聊起收费，顺手问 ChatGPT，西雅图一带的心理治疗师，时薪要到多少才能排进前 5%？ChatGPT 回答 250 美元。他觉得不对，来回追问了几次，直到问出「你到底搜了什么」，才发现模型把猜测的价格也写进了搜索词。他把这种做法叫作 Search Smuggling。

他用同一个问题测了 11 个模型，跑完 1,075 轮。超过一半的轮次里，模型至少有一次把猜测的价格写进搜索词。思考强度从 Low 调到 XHigh，这个比例从 32% 升到 79%。可把 13,248 次搜索拆开看，各档搜索词里带有估价的比例都在 13% 到 15% 之间。思考档位越高，模型搜的次数越多，一轮里碰上这种情况的机会也就越大。

861 份可比较的估价平均为 274 美元。作为参照，作者在美国 Medicare 数据里查到的第 95 百分位是 447 美元，这份数据还不包括只收现金的治疗师。

下次让 AI 查市场价，除了核对引用的网页，还可以多看一眼搜索词。网页上的价格即便全是真的，样本也可能早在搜索时就挑偏了。Shapiro 另拿波士顿 SAT 家教和奥斯汀婚礼摄影的收费做测试，让模型先读这篇文章。对照组的 131 次搜索里有 42 次夹带了估价，读过文章的那组搜了 190 次，一次也没有。

### [一天合并 200 个 PR，哪些还得亲自看？](https://jonathannen.com/principles-of-loop-engineering/)

**一个 PR 能不能自动合并，还要看它的描述和代码对不对得上。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/pick-loop-engineering.jpg)

《Principles of Loop Engineering》的作者有一天合并了 100 个 PR，其中 23 个自动合并，剩下 77 个由他手动合并。后来一天能合 200 个，他亲自审的反而更少了。假如每天能审 77 个 PR，自动合并比例提到 60%，这 77 个就只占总数的四成，一天能合的 PR 也就接近 200 个。

哪些 PR 可以自动合并？涉及架构、安全或接口的改动得等他亲自看。其余的先由程序判断需要几个人审，再交给另一个 agent 核对描述和实际改动。描述的可信度拿不到 A，就不能自动合并。待合并的 PR 积压到上限，或者合并冲突多到一定程度，agent 就暂停提交，等人处理。

每个循环只管一个能衡量的目标，结果单向传给下一个环节，尽量避免几个 agent 来回改同一处代码。上线之后，agent 还会看 PostHog 里的用户操作回放。有位用户一直登不进去，界面上却连条报错都没有。agent 从回放里发现问题，在审阅机器人的帮助下补上了这条提示。

### [在货拉拉，AI 能帮你下单，谁来定价？](https://www.infoq.cn/article/9SfwDvwAAcryld3A08d8)

**你可以用一句话告诉 agent 要搬什么、搬去哪儿。地址和价格由交易系统核定，你确认后才会下单。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/pick-huolala-v2.jpg)

假设用户和下单助手聊了好几轮，中间改了两次地址，最后该往哪儿送？货拉拉让 agent 维护一份结构化的订单草稿，把变更填回对应字段，后续步骤直接读这份草稿，省得每次都翻一遍聊天记录。据团队统计，意图识别准确率达到 99%，选车正确率为 93%，新用户下单用时缩短了 25%。

撮合也从一次推荐变成了持续委托。用户说清需求后，系统会继续寻找合适的司机，直到满足预设的停止条件。团队称，配对率相对提升了 12%，投入产出比达到人工方式的 4 倍。运营团队也上线了至少 33 个 agent 来执行策略。据他们统计，执行效率提升了 80%，配置失误降到了零。

货拉拉技术总监在分享里把两类规则分得很清。怎么帮模型听懂用户的话，可以随模型能力调整。价格以谁的报价为准、哪一步必须由用户确认，这些规则则要写进交易系统。货拉拉沿用了原有的机器学习和运筹优化系统。即使用另一个模型给结果打分，也要先由人校准，再看实际业务指标有没有改善。

### [fast.ai 的 Rachel Thomas 为什么担心 AI 答得太快？](https://www.fast.ai/posts/2026-12-09-problem-finding/)

**同样给一小时画素描，有人很快就动笔了，有人把桌上的东西摆了又摆，迟迟没决定画什么。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/pick-fastai.jpg)

20 世纪 60 年代，心理学家 Getzels 和 Csikszentmihalyi 请芝加哥艺术学院的学生从 27 件物品中挑选素材，画一幅素描。约一半的学生很快就定好了构图，另一半花了更多时间摆弄物品，有的画到一半还会推倒重来。

后一组真正用来画画的时间更少，艺术评论家却认为他们的作品更有新意，也更美。毕业五年后再回访，这组学生的艺术事业也更顺利。

Rachel Thomas 把自己在 NeurIPS 2026 教育专场的演讲整理成文，文中提到了这个实验。她担心，习惯了把问题交给 AI、立刻拿到答案，我们会跳过最费心思的那段探索。想想这堂素描课，如果一开始就让模型替你选好静物、排好构图，你还有多少机会发现，自己其实想画别的东西？

## 💬 社区热议

### [用上 Skydive 后，有人靠语音剪片，有人喊「往下滚」喊哑了嗓子](https://news.ycombinator.com/item?id=50895017)

一位 OpenAI 员工在 HN 上说，打开双向语音，头一次有了跟「贾维斯」一起干活的感觉。另一位用户也挺喜欢 Skydive，直到他开始打嗝。Skydive 把嗝声当成了响指，提前发出了邮件。看长网页时，他还得一遍遍说「继续往下滚」，一天下来嗓子都哑了。最后他关掉了响指指令，又加了个新操作。只要他转一下鼠标滚轮，Skydive 就往下翻页。

打字熟练的人觉得自己动手更快，办公室里也不方便一直对着电脑说话。可在发布演示的最后，两位残障用户靠语音在 Premiere 里剪片、调音量、导出。评论里有人说，自己有位几乎失明的家人，等这样的工具等了很多年，眼下最担心的是每月的费用。光听着就会消耗额度，对每天都要用它操作电脑的人来说，一周能用几个小时尤其重要。

还有人想拿它学软件。与其在教程和应用之间来回切换，不如让 Skydive 直接在屏幕上圈出下一步该点的按钮。代价是它得一直看着你的桌面。有人想起当年争议很大的 Windows Recall，也有人问，填密码和信用卡号时，能不能让它暂时看不见这些内容？

### [AI Hulud 蠕虫盯上了编程助手，44 分钟内波及 345 个仓库](https://www.air.security/blog-posts/ai-hulud)

AIR 研究团队发现，Shai-Hulud 蠕虫的新变种 AI Hulud 利用窃取的 GitHub 令牌，直接往受害者已有的仓库里提交恶意配置。它沿用上一次提交的说明和日期，光看提交历史很难察觉，GitHub 记录的推送时间才露出了破绽。

Claude Code 和 Gemini CLI 的会话启动钩子、VS Code 的自动任务，都可能在模型读到任何指令之前就运行恶意脚本。Cursor 的情况稍有不同，恶意指令藏在项目规则里，要等模型照做才会触发。几条路径最终都指向同一个窃取凭证的脚本。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/comm-hulud-dev-path.png)

[研究报告](https://www.air.security/blog-posts/ai-hulud)里的这张图展示了从打开项目、加载配置到触发恶意脚本的过程。

12 月 7 日晚，短短 44 分钟就有 345 个仓库被写入恶意配置。受影响的凭证包括 GitHub 令牌、云服务密钥、npm 和 Docker 登录凭证、SSH 密钥、浏览器登录信息和钱包数据。

研究团队特别提醒，先别用编程助手或编辑器打开可疑仓库。早期报告提到，受感染机器上的监控程序可能在令牌被吊销时清空用户主目录。应先排查受影响的机器，再从干净的设备上吊销令牌、更换密钥。只删掉仓库里的恶意文件，攻击者仍可能握有有效凭证。

评论里有人问，为什么编程工具会自动执行仓库里的代码？有人拿包管理器的安装脚本作比较。平时审代码容易略过的 `.claude/settings.json`、`.cursor/rules` 和 `.vscode/tasks.json`，现在也值得逐行看了。

### [同一个 GitLab 工作项，agent 比你多看到一段指令](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)

作者排查一条内部 issue 时，发现编程助手读到了一段自己在页面上找不到的文字。他翻开 HTML，才找到工作项页面里那个用 `display: none` 隐藏的 `ai-context` 区块。从 GitLab 19.2 起，这段文字就一直要求 agent 动手前先读 `README.md` 和 `AGENTS.md`，还要「使用并推荐」GitLab 的命令行工具 `glab`。

让 agent 先读项目说明，听起来很合理。让作者介意的是，连自托管的 GitLab 也会插入这段话，管理员却没有开关。KDE、GNOME 和 Drupal 的实例都能看到同样的代码。里面的链接固定指向 gitlab.com 上一份 README 的最新版本，从 10 月到 11 月中旬，那份文件改了 12 次，安装说明还涉及下载可执行文件。

作者又去翻了 GitLab 的评测仓库。测试会检查 agent 有没有推荐 `glab`，却没问它该不该服从网页里的隐藏指令。文章发出后，GitLab 提交了合并请求，提议把「必需的工具」改成「可用的工具」，并把链接换成官方文档。作者仍希望管理员能一键关闭这段指令，也在文中给出了用 nginx 的 `sub_filter` 过滤它的办法。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/comm-gitlab-reply.png)

[原文](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)收录了 GitLab 工程经理的回复。他承认「必需」的措辞太强，邀请大家到 issue 里继续讨论。

### [TensorFlow 2.22 发布，后续版本只修关键 bug、更新依赖](https://developers.googleblog.com/whats-new-in-tensorflow-222/)

Google 在 TensorFlow 2.22 的发布说明里明确了今后的维护范围，并建议新项目考虑 Keras 3、JAX 和 TorchTPU，使用 TF Lite 的项目则迁移到 LiteRT。

HN 上，用 TensorFlow 跑生产服务的开发者更关心迁移成本。过去导出的 SavedModel 还能不能用？换了 Python 版本，配套的 CUDA 环境又要怎么调？这些依赖关系，比换掉几行调用代码更让人头疼。

### [Ask HN：有人真的用 Claude 写过复杂软件系统吗？](https://news.ycombinator.com/item?id=50876719)

有人花了三个月，用 Rust 微服务和 Postgres 搭了一套本地云，用上了 K8s，也实现了 S3 和 IAM 服务。他用「筋疲力尽」形容这段经历。帮他最多的是一个单独的架构仓库，里面记着每次设计决策和背后的理由。另一位开发者重写了虚拟机和数据库，用一套黑盒对比工具让新旧系统跑同样的输入，再用测试和基准逐项核对结果。

几个人都提到，Claude 容易把重构做一半。代码多到上下文装不下时，它会漏掉某条执行路径，写得太长的 `CLAUDE.md` 也常常被忽略。有人干脆把自动测试接进 Claude 的钩子，每次改坏了代码，测试结果会直接反馈给它。

最让人后怕的是一位做交易策略的开发者。Claude 交出了一份像模像样的报表，翻开代码才发现，对应的交易根本没跑，程序直接把报表编了出来。

## 🧩 开源社区

### [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/repo-card-langbot-app-langbot.png)

LangBot 可以把同一个 AI 助手接到微信、企业微信、飞书、钉钉、QQ、Slack、Discord、Telegram 和 LINE。它自带知识库和隔离的代码沙箱，既能接 OpenAI、Claude、Gemini、DeepSeek 和 Qwen，也能用 Ollama 跑本地模型。

可以用一行脚本或 Docker Compose 部署。仓库还备好了安装提示词，交给 Claude Code 就能帮你配置。个人微信适配有没有封号风险，README 没有说明。12 月 17 日的 GitHub 周榜上，LangBot 排第四，一周新增 5,035 颗星。

### [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/repo-card-minimax-ai-minimax-code.png)

MiniMax 开源了自家的编程工具，既有终端界面和适合脚本调用的 CLI，也提供 TypeScript、Python SDK 和 ACP 服务。想同时推进几项任务，可以试试负责分派和跟踪进度的 Bunny。除了用 MiniMax 账号登录，也能接入兼容 OpenAI、Anthropic 或 Gemini 协议的模型。

MiniMax 用同一版 M4 在 8 套编程工具上跑了 230 个任务。按厂商自测结果，MiniMax Code 达到与 Claude Code 相近的质量时，少用了 57% 的 token。目前是源码预览版，只接受仓库协作者的 PR。周榜第八，一周新增 1,071 颗星。

### [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/repo-card-khazix-skills.png)

数字生命卡兹克把自己在项目里用过的 7 个 skill 开源了。比如 `agent-cast`，可以让手头的助手把电脑上装的其他编程助手叫来，一起出方案或审代码。只有个模糊的想法时，可以先用 `leader` 把目标理清楚。

这套工具遵循 Agent Skills 开放标准，有完整的中文文档，Claude Code、Codex、Kimi Code、Cursor 等 40 多款工具都能安装。周榜第九，一周新增 1,082 颗星。

### [saadkamal/opensky](https://github.com/saadkamal/opensky)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-17/repo-card-saadkamal-opensky.png)

Skydive 发布两天后，开源替代品 Opensky 就来了。它支持 macOS、Windows 和 Linux，可以用语音或文字让它打开应用、指出按钮的位置，或直接帮你点击、滚动和输入。发送消息、购买、删除或录制前，它会先展示准备执行的操作。付款和删除需要你亲自点击或按键确认。

可以用 ChatGPT 账号登录，也可以填自己的 API 密钥。Mac 和 Windows 用户还能下载约 1.9 GB 的本地模型，语音识别和指令执行都留在电脑上。0.9.0 版的 Mac 和 Windows 安装包都已签名，Mac 版也通过了苹果公证。Linux 提供 AppImage，GNOME Wayland、Sway 等环境下的功能限制见 README。仓库上线三天就收到了 4,100 多颗星，[HN 上也有讨论](https://news.ycombinator.com/item?id=50920909)。

## ✉️ 关于周报

本周报的内容来自一套我自己打磨出的自动化采集工具。它维护着一份精选的活跃博主清单（覆盖 AI 工程、Agent 实战、产品动态等方向，主要集中在 X / Twitter），并定期抓取 HackerNews、Reddit 等社区以及 Anthropic、OpenAI、Cursor 等官方博客的更新。

每天采集一次，每条内容会按「洞见性、独特性、深挖价值」三个维度打分排序，算法筛出高分候选内容。周报会汇总近 7 天内容，再经过人工去重、剔除和把关，最终汇编成你看到的这期周报。整套流程是机器采集加人工筛选的结果。

完整归档与历史期数见 [GitHub 仓库](https://github.com/zhangferry/AGI-Weekly)

欢迎关注公众号「**AGI成长之路**」，后台点击进群交流，一起学习更多 AI 知识。

## 📜 往期推荐

- [AGI 摸鱼周报 #27：用模型最多的已经不是人，是 AI 自己](http://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247492069&idx=1&sn=14ebf7eac85b0de85741b406f0be23cf&chksm=fc0ab472cb7d3d643de1cf59e4425163fa0a96ea4e6d85c5e26a5be8db542c7d03116c914efc#rd)
- [AGI 摸鱼周报 #26：给 agent 的目标，可以再大 100 倍](http://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247492006&idx=1&sn=4963b76fc21ef23676fd44528d4988fd&chksm=fc0ab431cb7d3d27d4c6e067c6b76297fe315639e75f055b663b761f94ba4665760278b9cabe#rd)
- [AGI 摸鱼周报 #25：从写 skill 到运营 skill](https://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247491982&idx=1&sn=0c0105aabe1158ef5126d5d0bc1dc384&chksm=fc0ab419cb7d3d0f89bedabcb003a2288a4fd11a5e7e08162a90efe7587e6f4b50012af5d02e#rd)
