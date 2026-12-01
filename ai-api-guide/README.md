# AI API 接入速查（OpenAI 兼容）

接第三方 AI 接口时，最容易踩的坑集中在三个字段：`base_url`、`API Key`、`模型 ID`。
这个仓库把常见的接入问题、错误码对照和客户端配置整理成一份速查表，配合站内文章使用。

- 站点：<https://tcpojia.top>
- 适用：任何 OpenAI 兼容接口（自建网关、第三方中转、官方 API）

---

## 三个字段怎么填

| 字段 | 填什么 | 易错点 |
|---|---|---|
| `base_url` | 填到 `/v1`（如 `https://example.com/v1`） | 客户端会不会自己追加 `/v1`，决定了你该不该带 |
| `API Key` | `sk-` 开头那串 | 别把网页登录凭据当 Key；`Bearer` 后要有一个空格 |
| `模型 ID` | 从 `/v1/models` 复制 | 带日期后缀和不带后缀常是两个不同模型 |

先用一条命令验证，再动客户端：

```bash
curl -sS https://example.com/v1/models -H "Authorization: Bearer $KEY"
```

- 返回列表 → 地址和 Key 都对
- 401 → Key 的问题
- 404 → 地址的问题

---

## 错误码分层速查

| 码 | 层 | 先做什么 |
|---|---|---|
| 401 | 认证 | 检查 Authorization 头、Bearer 空格、Key 是否有效 |
| 403 | 权限 | 看返回 message：模型未开通 / IP 限制 / Key 被禁 |
| 404 | 路由 | 看报错里的实际路径，注意重复的 `/v1` 和末尾斜杠 |
| 429 | 限流 | 指数退避 + 抖动，读 `Retry-After` |
| 402 | 额度 | 查余额，别在代码里找 bug |
| 500 / 502 / 503 / 504 | 上游 | 重试、换模型、看公告；先换模型验证是否渠道故障 |

---

## 文章目录


### API 中转与接入

- [OpenAI 兼容接口接入指南:base_url 到底带不带 /v1](https://tcpojia.top/posts/openai-compatible-api-guide) — 第三方 API 中转最常见的失败原因就是把 base_url 拼错。本文用回显对照讲清楚 /v1 该由谁补、403 与 404 分别代表什么、以及在客户端里该填哪个字段。
- [base_url 完全指南:带不带 /v1、各家客户端怎么填、404 怎么查](https://tcpojia.top/posts/base-url-guide) — base_url 是接入第三方 AI 接口时最容易填错的一个字段。这篇讲清它到底是“域名”还是“前缀”、为什么有的客户端要带你有的不能带、以及 404 时的三步定位法。
- [Token 数量怎么估:中文、英文、代码三套经验值](https://tcpojia.top/posts/token-count-basics) — 不需要精确到个位也能估出量级:中英文、代码、混排的粗估系数,多轮对话输入累加的算法,以及哪种场景必须上真分词器。

### 自建与部署

- [New API 用 Docker 部署:数据卷、时区、反代三个必须改的地方](https://tcpojia.top/posts/new-api-docker-deploy) — docker run 一条命令能让 New API 起来,但起来和能用是两件事。这篇把数据卷丢失、日志时间错乱、反代拿不到真实 IP 三个坑一次讲完,附可直接用的 compose 片段。
- [nginx 反代 AI 接口:一份能直接用的 server 块](https://tcpojia.top/posts/reverse-proxy-sse-config) — 流式输出被缓冲、真实 IP 丢失、首字延迟高,三个问题一份配置解决。附 HTTPS、gzip、安全头的完整写法。

### 计费与成本

- [AI API 成本怎么算:为什么输出比输入贵,缓存命中省了多少](https://tcpojia.top/posts/api-cost-calculation) — 同一段对话,输入和输出单价常差三到五倍。这篇把 token 计费、缓存命中、批量折扣三件事拆开算,给一张能对着填的成本表。

### 商务与合作

- [天赐 AI 商务合作与渠道招募:三种合作形态怎么选](https://tcpojia.top/posts/biz-partnership) — 把合作拆成三种:个人批量采购、工作室代理、企业定制对接。每种给出适用场景、需要准备的材料、结算方式和最容易卡住的环节,看完能直接判断自己该走哪条。

### 客户端与工具

- [AI 中转接入大全:Cherry Studio、Open WebUI、Cursor、Claude Code、Codex 怎么填](https://tcpojia.top/posts/client-setup-hub) — 不管用哪个客户端,接第三方中转都只有三个字段:base_url、API Key、模型 ID。这篇按客户端逐个给出填法、易错点和验证命令,配完直接能用。
- [AI 中转接入资源合集:Cherry Studio、Open WebUI、Cursor、Claude Code、New API、LiteLLM 全清单](https://tcpojia.top/posts/ai-toolkit-resources) — 把接第三方 AI 接口会用到的工具按类列全:桌面客户端、IDE 插件、官方 SDK、自建网关、调试工具、计费监控。每条给出用途和官方地址,并链到站内对应的配置教程。
- [DeepSeek 模型在客户端里怎么“激活”:从模型 ID 到第一次成功回包](https://tcpojia.top/posts/deepseek-model-activate) — 所谓“激活模型”,本质是把 base_url、Key、模型 ID 三个字段填对,再确认账号有额度。这篇用 Cherry Studio 和 Open WebUI 各走一遍,并给出拉不到模型列表时的排查顺序。
- [GLM 模型接入:模型名怎么填、上下文怎么算、和 OpenAI 协议差在哪](https://tcpojia.top/posts/glm-model-activate) — GLM 系列在 OpenAI 兼容层上基本可以直接用,但模型命名、上下文长度和推理参数有三处细节容易踩。这篇把差异点和验证方法一次讲清。
- [Cherry Studio 接第三方中转:模型列表拉不到时的手工添加法](https://tcpojia.top/posts/cherry-studio-setup) — 客户端自动拉模型列表失败,不等于接口不能用。这篇讲清楚 Cherry Studio 里 API 地址、Key、模型 ID 三个字段怎么填,以及拉不到列表时怎么手工加。
- [Open WebUI 接第三方中转:OPENAI_API_BASE_URL 与环境变量的坑](https://tcpojia.top/posts/open-webui-third-party) — Open WebUI 用环境变量接第三方接口,容器里访问宿主机和访问外网是两套地址。这篇把变量名、末尾斜杠、host.docker.internal 三件事讲透。
- [Telegram 频道内容不能转发、截不了图?先搞清这是哪一层限制](https://tcpojia.top/posts/telegram-export-limits) — 频道开启“限制保存内容”后,转发、截图、复制都会受限。这篇讲清这个开关的作用范围、三种合规解法,以及为什么不要用第三方解锁工具。

### 模型与能力

- [提示词工程入门:角色、约束、示例、验收四件套](https://tcpojia.top/posts/prompt-engineering-guide) — 提示词写不好,九成不是“模型不行”,而是缺了四件东西:角色、约束、示例、验收。这篇把四件套拆开讲,并给一个可以直接套用的模板结构。
- [让模型稳定输出 JSON:四种做法与各自的失败模式](https://tcpojia.top/posts/structured-output-json) — 模型偶尔漏字段、多写解释、把 JSON 包在代码块里——这些都是可解的。这篇对比四种做法:强约束提示词、JSON mode、工具调用、后处理校验,并给出各自的失败模式与兜底策略。
- [长文与代码任务的提示词模板:大纲、分段、验收三步法](https://tcpojia.top/posts/longform-code-prompts) — 让模型写 3000 字文章或改一个几百行的文件,结果常常是越写越散、越改越乱。这篇给一套可复用的三步法:先定大纲、再分段生成、最后按清单验收。
- [AI 破甲是什么:越狱、破限的原理、边界与风险](https://tcpojia.top/posts/ai-jailbreak-explained) — “破甲”“越狱”“破限”这三个词被混着用,其实指的都是绕过模型的安全约束。这篇讲清它们的区别、模型为什么会拒答、绕过为什么越来越难,以及哪些做法会带来账号与合规风险。
- [模型怎么选:三个问题把候选压到一两个](https://tcpojia.top/posts/model-selection-guide) — 模型按任务筛,不按榜单:长上下文、推理强度、输出单价与首字延迟四条线各有取舍,给出降级档位和切换判据,选完还能按账单回调。

### 运维与排错

- [AI API 错误码大全:401、403、404、429、500、502、503 分别该动哪一层](https://tcpojia.top/posts/api-error-codes) — 把 AI API 常见错误码按“层”归类:认证层、路由层、限流层、上游层。每个码给出先查什么、能不能重试、以及各客户端里的实际报错文案对照,照表定位不用猜。
- [401 / 429 / 502 三张脸:每种错误该动哪一层](https://tcpojia.top/posts/401-429-502-handbook) — 把 401、429、502 当成同一类“接口报错”来调,是排障时间最长的一条路。这篇给每个状态码一个明确的责任层和一个动作。
- [流式输出中途断掉:从客户端到上游的五层排查法](https://tcpojia.top/posts/stream-cut-troubleshoot) — 流式回答说到一半停住,可能出在客户端、浏览器、nginx、网关、上游任意一层。这篇按层给判据,每层一个可执行的验证动作。


---

## 说明

本仓库仅作为资料索引与速查，不提供任何代理、账号或密钥。
遇到文中没覆盖的问题，可以在站点上按错误码查，或到 TG 频道反馈。
