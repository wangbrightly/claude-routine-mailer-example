# Claude Code Routines 想自动发邮件？我们绕过了三个坑

> 截至 2026-05-25。所有"实测"行为均可能随 Anthropic 平台更新而变化。读到这篇时，建议先重测再依赖。

## 这事儿听上去该是一行配置

需求很普通：每天早上让 Claude Code 的 routine 把简报发到一个邮箱。

凭直觉，三种走法看着都该通：

1. routine 里调用 Gmail / Slack / Zapier / Composio 这类已经在 claude.ai 上连好的 MCP connector。
2. routine 里直接 `curl` 外部服务——Zapier / Make 的 webhook，或者 Resend / SendGrid 的 REST API。
3. 假定第一种走法的可见性问题哪天修好，回头让 Anthropic 官方的 Gmail connector 替我们把邮件发出去。

实测下来——三条都堵死。绕开它们要走五跳：

```
CCR → GitHub Contents API → repo push → Actions → Resend → 收件人邮箱
```

听着像反复横跳，但每多一跳都是为了越过一堵容易被忽略的执行边界——其中有的写在文档里，有的只能实测出来。下面把三堵墙各自说清楚。

---

## 第一堵墙：connector 在聊天里能用，在 routine 里完全不存在

在 claude.ai 设置页里装好的 MCP connector（Zapier / Composio / Gmail / Slack / LinkedIn 这类），聊天里调得通——同样的指令塞进 routine，preamble 阶段就会冒出 `No connected MCP connectors found`，运行时 `/mcp` 直接说 `isn't available in this environment`。

这不是个人配置问题。GitHub 上有一条公开 issue 直接命中这条边界：

- 仓库：[anthropics/claude-code](https://github.com/anthropics/claude-code)
- 编号 / 标题：**#52586  Routines in Claude Code can't use Claude.ai Connectors (e.g., Composio, Gmail, LinkedIn)**
- 状态：Open（截至 2026-05-25 仍 open，无官方回复）
- 提交时间：2026-04-23
- 作者：@drprasad30

原作者在 issue 末尾写了这么一句结论：

> *"Currently there is no known workaround — the user must manually switch to claude.ai chat to execute any action that requires a Connector, defeating the purpose of Routines automation."*

换句话说，"在网页上点几下就能用"的 connector，在 routine 这个执行环境里目前根本不可见。重连、重启、重装都不解决——routine 沙箱看不到 claude.ai 那套 connector 注册表，是当前架构上的事实。

**结论**：方案 1 出局，等待 issue #52586 被处理。

---

## 第二堵墙：routine 沙箱实测可复现出口只有 GitHub

绕过 connector 也行，那直接 `curl` 一个 webhook 总行吧？比如 Zapier 的 catch hook。

实测不行。在 routine 内对几个常见目标做了 HTTP 探针，结果如下：

| 目标 URL                          | 测试日期       | 返回状态     | 备注                     |
| ------------------------------- | ---------- | -------- | ---------------------- |
| `hooks.zapier.com/...`          | 2026-05-23 | HTTP 403 | Zapier 入站 webhook，被拦   |
| `httpbin.org/post`              | 2026-05-23 | HTTP 403 | 通用回声服务，被拦              |
| `ntfy.sh/<topic>`               | 2026-05-23 | HTTP 403 | 推送类服务，被拦               |
| `arxiv.org/...`                 | 2026-05-23 | HTTP 403 | 学术站，被拦                 |
| `raw.githubusercontent.com/...` | 2026-05-23 | HTTP 200 | GitHub raw，正常          |
| `api.github.com/repos/...`      | 2026-05-23 | HTTP 200 | GitHub Contents API，正常 |

测试账号层级：**Pro**（2026-05-23 实测）。出站策略未来可能按 tier 区分，本文结论仅在 Pro 上验证过。

样本不大，结论不能外推成"全网域名都被拦"。能下的、最稳的说法是：**在本次测试里，routine 沙箱默认只放行 GitHub 一侧的出站请求**。这条限制目前不在公开文档里，是跑出来的行为。如果以后 Anthropic 给出明确的出站允许清单，以官方文档为准。

**想自己复现这张表**：在 routine 里把下面这段当任务塞进去，让它逐条跑、回报状态码即可（必须从 routine 内部发起——普通 Claude Code CLI 不是同一套沙箱，结果会全 200，骗自己用）：

```bash
curl -sS -o /dev/null -w 'zapier   %{http_code}\n' -X POST https://hooks.zapier.com/hooks/catch/0/0/
curl -sS -o /dev/null -w 'httpbin  %{http_code}\n' -X POST https://httpbin.org/post -d 'x=1'
curl -sS -o /dev/null -w 'ntfy     %{http_code}\n' -X POST https://ntfy.sh/test     -d 'hi'
curl -sS -o /dev/null -w 'arxiv    %{http_code}\n'       https://arxiv.org/abs/2401.00001
curl -sS -o /dev/null -w 'github   %{http_code}\n'       https://raw.githubusercontent.com/torvalds/linux/master/README
```

读到本文时若前四条仍是 403、第五条仍是 200，说明 Wall #2 还在；若五条全 200，说明出站策略已经松绑，本节论断作废，应以最新实测为准。

**结论**：方案 2 也不通。**在本文测试环境中，GitHub 是目前唯一跑通且可复现的出口**。

---

## 第三堵墙：Gmail 集成本来就不是无人值守发送通道

那回到方案 3——假设有一天 Wall #1 修了，routine 能看到 claude.ai 上装好的 Gmail connector，是不是就能让 connector 替你把邮件发出去？还差一步。Anthropic 官方文档里关于 Gmail 集成有一条能力限制写得很清楚，却很少被教程引用。

Anthropic 官方帮助文章 [Use Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)（访问于 2026-05-25）在描述 Gmail 集成能力时，列了这样一条：

> *"Draft emails with proper formatting and context — Claude creates drafts in your Gmail account, but cannot send emails on your behalf."*

注意这是**能力描述**而不是 bug——它属于设计层面的限制：Claude 可以替你拟稿、塞进 Gmail 的草稿箱，但不会代你点发送。

放进 routine 场景里就更尴尬了：哪怕第一堵墙明天就修了，routine 通过 Gmail 集成"发邮件"的实际效果，也只是每天给你的草稿箱叠一份新草稿，仍要有人手动点。这条通道天生就不是为无人值守设计的。

**结论**：方案 3 走 Gmail 路线不通。要真正"自动发送出去"，得选 Gmail 之外的发件方。

---

## 三堵墙画在一张图上

```
┌─────────────────────────────────────────────┐
│ Routine 沙箱（执行环境）                       │
│                                             │
│  ⛔ Wall #1: claude.ai connector 不可见      │
│  ⛔ Wall #2: 出站可复现出口仅 GitHub（实测） │
│                                             │
│  ✅ 当前可用出口 ↓                            │
│         GitHub Contents API                 │
└─────────────────────────────────────────────┘
          │
          ▼
    GitHub 仓库（事件源）
          │
          ▼
    GitHub Actions（你可控的临时服务器）
          │
          ▼
    Resend API（不受 Wall #3 影响的发件方）
          │
          ▼
        收件人邮箱
```

GitHub Actions 是关键的拐点——它是一台你能完全控制的临时服务器，没有 routine 那层出站策略，调常见公网 API 都行。从那里再发邮件，就只是普通 HTTP 调用。

---

## 为什么主栈选 Resend（而不是 Zapier）

放在 Actions 这一层时，选谁发邮件其实有自由度。比较了一圈，主栈走 Resend，理由有三：

1. **价格曲线适合个人 / 小团队**：免费层每天 100 封、每月 3,000 封、1 个验证域名、30 天数据保留（取自 [resend.com/pricing](https://resend.com/pricing)，访问于 2026-05-25）。日推一两封简报的用例，长期免费。
2. **接入是单次 HTTP**：一次 `curl POST /emails`，参数都在 JSON body 里。Actions 里写起来不需要装额外 SDK。
3. **送达和退信信号清楚**：API 返回 message id，控制台里能看每封邮件的状态。比起 Zapier 那种"Zap 跑成功 ≠ 邮件送达"的间接性，调试时省心。

Zapier 不是不能用，只是更适合"已经被 Zap 生态包住"的人——附录 A 给出 Zapier 路线的替换点。

---

## 五跳链路的完整实现

以下假设你已经：

- 在 Resend 上验证了一个发件域名（比如 `mail.example.com`），拿到了 API key。
- 有一个空的 GitHub 仓库专门收 routine 写入的简报（比如 `<you>/daily-briefings`），**建议设为私有**。
- 在 Anthropic / Claude Code 这边可以创建 routine。

### 1. GitHub 仓库准备

仓库里放一个 workflow 文件：

```yaml
# .github/workflows/send-briefing.yml
name: send-briefing

on:
  push:
    paths:
      - 'briefings/*.md'

jobs:
  send:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Send latest briefing via Resend
        env:
          RESEND_API_KEY: ${{ secrets.RESEND_API_KEY }}
          MAIL_TO: ${{ secrets.MAIL_TO }}
          MAIL_FROM: ${{ secrets.MAIL_FROM }}
        run: |
          set -euo pipefail
          FILE=$(ls -t briefings/*.md | head -n1)
          curl --fail-with-body -sS -X POST https://api.resend.com/emails \
            -H "Authorization: Bearer $RESEND_API_KEY" \
            -H "Content-Type: application/json" \
            -d "$(jq -n \
              --arg from "$MAIL_FROM" \
              --arg to   "$MAIL_TO" \
              --arg subj "Daily briefing $(date -u +%F)" \
              --rawfile text "$FILE" \
              '{from:$from, to:[$to], subject:$subj, text:$text}')"
```

几处工程上的细节值得停一下：

- **避免命令注入**：jq 用 `--rawfile text "$FILE"` 而不是 `--arg text "$BODY"`，让 jq 直接从文件读 briefing 正文，避免把 routine 生成的 Markdown 当作字符串塞进 shell——LLM 输出如果包含反引号、`$(...)`、引号转义，`--arg` 写法存在命令注入风险，`--rawfile` 不会。同样的理由本文把"先 `id: brief` 输出 file，再发送"的两步合并成一步，文件路径用 shell 变量 `$FILE`，全程不走 GitHub `${{ }}` 预展开。
- **不要让 curl 假装成功**：默认的 `curl -sS` 在 401 / 403 / 422 时进程仍然返回 0，整个 step 会假装通过；`--fail-with-body` 让 4xx / 5xx 立刻让 step 失败并打印响应体，自检链路才靠得住。
- **shell 层兜底**：`set -euo pipefail`——任一管道环节失败立刻退出。
- **路径匹配规则**：写 `briefings/*.md` 而不是 `briefings/**.md`——现在 briefings 是平铺一层，单星号够用；以后如果改成按月份分子目录，再换 `briefings/**/*.md`。

仓库 Settings → Secrets 里塞三个值：

- `RESEND_API_KEY`：Resend 控制台拿。
- `MAIL_FROM`：必须在 Resend 上验证过的发件人，例如 `Briefing <bot@mail.example.com>`。
- `MAIL_TO`：收件人地址。

### 2. Routine 配置

Routine 里只做两件事：生成简报内容、把它 push 到上面那个仓库的 `briefings/` 目录。push 走 GitHub Contents API：

```
PUT https://api.github.com/repos/<you>/daily-briefings/contents/briefings/<YYYY-MM-DD>.md
```

需要一个能写这个仓库的 PAT（fine-grained，scope 只给该仓库的 contents:write）。这个 token 放进 routine 的环境变量。

Routine 的 prompt 骨架：

```
你今天的任务：
1. 拉取 <数据源>。
2. 整理成一份不超过 800 字的简报，标题是 YYYY-MM-DD。
3. 用 GitHub Contents API 把它 PUT 到 <repo> 的 briefings/<YYYY-MM-DD>.md：
   - endpoint: https://api.github.com/repos/<you>/daily-briefings/contents/briefings/<YYYY-MM-DD>.md
   - header:   Authorization: Bearer ${GITHUB_PAT}
   - body 字段：message / content(base64) / branch=main
   - 如果先 GET 该 endpoint 拿到了 `sha`（说明文件已存在），把它一并放进 PUT body 才能覆盖。
4. 收到 201（新建）或 200（覆盖）就结束；其它状态输出报错。
```

**关于同一天重跑**：GitHub Contents API 在 PUT 已经存在的文件时要求带 `sha`，否则返回 `422 Invalid request`。routine 第一次写当天日期文件返回 201，同一天再跑就会被拒。两种处理：

- **重跑覆盖**：让 routine 先 `GET .../contents/briefings/<YYYY-MM-DD>.md`，从响应里读 `sha`，再把它带进 PUT body。
- **每次新增**：文件名加时分（如 `<YYYY-MM-DD>-<HHMM>.md`），完全回避覆盖问题。日均一封简报的场景用这种最省心。

### 3. 链路自检

跑通一次后，沿着五跳逐段检查：

| 段                   | 自检方法                               |
| ------------------- | ---------------------------------- |
| Routine → GitHub 写入 | 仓库里看到当天的 `briefings/YYYY-MM-DD.md` |
| GitHub → Actions 触发 | Actions 页面有一次 `send-briefing` 运行   |
| Actions → Resend 调用 | Resend 控制台有一条 outbound 记录          |
| Resend → 收件人邮箱      | 收件箱（含垃圾邮件夹）收到                      |

任何一段断了，从那一段开始查。错误大概率集中在第 3 段：发件域名没验、from 地址不在验证域内、API key 权限不对。

---

## 附录 A：用 Zapier 替换 Resend

如果你已经在 Zapier 生态里，把上面 workflow 里发件那一步换成：

```yaml
- name: Forward latest briefing to Zapier
  env:
    ZAPIER_HOOK_URL: ${{ secrets.ZAPIER_HOOK_URL }}
  run: |
    set -euo pipefail
    FILE=$(ls -t briefings/*.md | head -n1)
    curl --fail-with-body -sS -X POST "$ZAPIER_HOOK_URL" \
      -H "Content-Type: application/json" \
      -d "$(jq -n --rawfile body "$FILE" '{briefing:$body}')"
```

同样用 `--rawfile` + `--fail-with-body`，原因和主栈一致。

`ZAPIER_HOOK_URL` 是 Zapier 的 catch hook trigger 地址。Zap 那边的发送动作随便选——Gmail send、SendGrid、SES 都行。

注意：Zapier 里用 Gmail send，发件发生在 Zapier 自己的服务器上（走的是你授权过的 OAuth），不在 Claude routine 里，所以**不撞**第三堵墙。

代价：Zap 成功不等于邮件送达，调试时多一层。

## 附录 B：当前链路的边界

- **MCP 注册表分裂**（Wall #1）：依据 issue [#52586](https://github.com/anthropics/claude-code/issues/52586)，状态未变就一直得绕。
- **Routine 出站策略**（Wall #2）：是观察结果不是文档，未来可能松绑。读到本文时建议重跑探针表。
- **Gmail 集成不发件**（Wall #3）：写在 Gmail 集成的能力描述里，属于产品设计而非临时限制，能改的可能性最低。
- **GitHub Actions 免费额度**：私有仓库每月 2,000 分钟，每次发件远低于 1 分钟，日推一两封毫无压力。
- **Resend 免费层**：100/天 + 3,000/月。超量需升级或换 SES / SendGrid 等同类发件方。
- **PAT 安全**：写权限的 PAT 一旦泄漏，攻击者可以往你仓库灌任何内容并触发邮件发送。建议 fine-grained scope + 定期轮换。
- **仓库私有 + 不在日志里露馅**：briefing 仓库本身建议设为私有；workflow 里不要把 briefing 正文原样 `echo` 到日志（即使仓库私有，Actions 日志的访问边界和仓库内容并不完全等同，更不能在公开仓库里这么做）。

---

## 一句话总结

在本文测试环境中，GitHub 是 routine 目前唯一跑通且可复现的出口。把 GitHub 当事件总线、Actions 当临时服务器，发邮件这件事就退化成"调一次普通 HTTP"，三堵墙都被绕在了 routine 之外。

写于 2026-05-25。如果你在更晚的时间读到这里，请先重跑探针表、复查 issue #52586 状态、复查 Resend 价格页，再依赖本文里的具体数字。
