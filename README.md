# 📌 **[静态节点推荐 · SableProxy ↗](https://sableproxy.com?sharecode=74673574)**

这是我的分享链接，分享码 **74673574**。这次我用的是 **日本独享静态住宅 IP（SOCKS5）**，原来的专线也留着，拿来做前置。

## ChatGPT「降智」，换静态 IP 真有用吗？

本来只想救一下 GPT，折腾到最后，我连自己刷 B 站走的哪条线都查了一遍 😂

这次弄完，GPT 用着确实顺了。不过那天我还清了 Cookie、重新登了账号，连两个 Codex 都重启了。到底是哪一步救回来的，我还真说不准。

**如果再来一次，我会先把 GPT 刚才答砸的那道题存下来。** 同一个模型、同一个思考档位，开个新对话再问一遍。要是这样就好了，买节点的钱也省了。

手头没有合适的题？我留了 [一道可以直接复制的测试题和参考答案](./VERIFY.md#同题复测)，不用跑脚本。

## 第 1 步 🔍 看看 GPT 到底走了哪条线

开了分流以后，查 IP 的网站显示日本，ChatGPT 还真有可能在走老线路。

给 GPT 发条消息，趁它还在回，打开代理客户端的「连接」，搜 `chatgpt.com`。点开这条记录，看看它命中了哪条规则，最后走了哪个节点。

我还把两个页面打开，放在一起对了对。

- `ip-api.com` 能看到这次访问用的出口 IP 和所属网络（ASN）。
- `chatgpt.com/cdn-cgi/trace` 里的 `ip=` 可以拿来对照，看看访问 ChatGPT 这个域名时用的出口。

两个结果对不上，先查分流。再看一眼后台，旧代理软件可能还开着，跟现在用的那个抢系统代理。

如果是模型选项变灰了，先看看旁边有没有用量提示，再查一下 [服务状态](https://status.openai.com/) 和 [模型访问限制](https://help.openai.com/en/articles/10258669-troubleshooting-model-feature-access)。遇到 [异常活动提醒](https://help.openai.com/en/articles/10471992-why-am-i-receiving-a-suspicious-activity-alert)，先保护账号，暂停代理，用一台可信设备和一个可信网络复测。

## 第 2 步 🏠 我怎么用这条日本家宽

**我的电脑 → 原来的专线 → 日本静态住宅 IP → ChatGPT / Claude**

我喜欢这套搭配，主要是图个省心。哪天前面的专线卡了，换条快的就行。只要最后还从同一个家宽 IP 出去，GPT 那头看到的地址就没变。

### 哪些流量走家宽？

| 我在用什么 | 走哪条线 |
| --- | --- |
| ChatGPT、Claude | 日本静态住宅 IP |
| YouTube 和其他日常海外网站 | 原来的海外线路 |
| B 站、国内网站、局域网 | 直连（`DIRECT`） |

这就是我特意打开 B 站检查的原因。可别 GPT 还没干多少活，我刷一晚上视频先把家宽流量用完了 🤣

### 具体怎么配？

1. 先看落地节点的域名能不能正常解析，再试试从前置专线能不能连上这个 SOCKS5 节点。
2. 在落地节点的 `dialer-proxy` 里填前置专线的名称。用 mihomo 的话，可以对照 [官方配置示例](https://wiki.metacubex.one/config/proxies/dialer-proxy/) 看这两个节点怎么接。
3. 关掉全局链式代理，用客户端的覆写脚本单独给下面这些域名加规则。更新订阅后，再去「连接」里看一眼规则还在不在。

| 服务 | 当时使用的域名 |
| --- | --- |
| OpenAI | `chatgpt.com`、`openai.com`、`oaistatic.com`、`oaiusercontent.com`、`sora.com`、`chatgpt.livekit.cloud` |
| Claude | `claude.ai`、`claude.com`、`anthropic.com`、`claudeusercontent.com` |

这是我当时用的清单。登录或上传文件还有问题的话，可以对照 [OpenAI 的网络建议和域名清单](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) 查漏。

顺便提一句，我查这条线路时看到的是 `hosting: false`、`proxy: false`。光看这两个标签，判断不了 IP 是不是独享家宽，也看不出平台有多信任它。

### 同时开了两个 Codex，怎么查？

我把两个实例分开测。先用第一个发一条消息，看客户端的连接记录，再换第二个。浏览器走对了，桌面端还得单独确认。

我这边用的本地代理端口是 `127.0.0.1:7890`。你按自己客户端实际监听的端口来，顺手检查一下系统代理和每个实例的 `.env`，看有没有哪个还指着旧端口。**别把 `.env` 或订阅地址贴到公开页面。**

## 第 3 步 🪟 先试无痕窗口，别急着退出所有设备

我当时直接点了「退出所有设备」，结果手机、电脑全得重新登录。下次我会按这个顺序试，哪一步好了就停。

1. 开个无痕窗口，登录同一个账号，选回原来的模型和思考档位，开新对话再问一次。
2. 如果只有无痕窗口正常，先逐个停用浏览器扩展试试。还没找到原因，再清理 `chatgpt.com` 和 `openai.com` 的 Cookie 与站点数据，重新登录。
3. 如果网页已经正常，桌面端还不对劲，保存好工作，彻底退出 ChatGPT 和各个 Codex 实例，再重新打开。

<details>
<summary>确实需要退出所有设备？点这里看入口</summary>

网页端打开 `Settings → Security and login → Active sessions`，选 `Log out all`，再确认 `Log out of all devices`。

先确认自己能重新登录。当前设备会立即退出，其他设备可能需要最多 30 分钟。[查看官方说明](https://help.openai.com/en/articles/9243857-how-do-i-log-out-of-all-of-my-devices)

</details>

## 第 4 步 🧪 到底有没有恢复？拿原题再试

拿写小红书笔记举个例子。假设我要求标题不超过 20 个字、正文带上 GitHub 链接，结果它老是漏掉链接。复测时我就把同一段要求再发一遍，看看链接带上了没，顺手数数标题有几个字。

**先想好怎么判，再看答案。** 如果每次问的题都不一样，最后很容易只剩一句“感觉它今天聪明了点”。

[复制测试题、看参考答案和复测记录表 →](./VERIFY.md#同题复测)

### 我当时还用 F12 看了哪些字段？

> [!WARNING]
> **原脚本会读取当前登录会话的 `accessToken`，并用它请求当前对话的完整数据。** 只有筛选后的部分字段会打印出来。不要在他人的账号、共享电脑或不明网页中运行，不要绕过浏览器的粘贴警告。看不懂代码就跳过。
>
> 不要发送令牌、Cookie、请求头、原始响应或控制台截图。即使筛选过的输出也可能包含私密信息。参见 [Chrome 关于控制台粘贴风险的说明](https://developer.chrome.com/blog/self-xss?hl=zh-CN)。

<details>
<summary><strong>展开查看 F12 原脚本（可选，涉及登录令牌）</strong></summary>

当时在已登录的 ChatGPT 网页里，发了一条需要推理的问题，等回复结束、地址栏出现 `/c/xxx` 后，在 `F12 → Console` 里运行了以下代码。这里按原样保留，网页内部接口及字段可能随时变化。

```js
(async () => {
  const id = location.pathname.match(/\/c\/([^/?#]+)/)?.[1];
  if (!id) return console.log("请先发一条消息，等地址栏出现 /c/xxx 后再运行");
  const { accessToken } = await (await fetch("/api/auth/session")).json();
  const conv = await (await fetch(`/backend-api/conversation/${id}`, {
    headers: { Authorization: `Bearer ${accessToken}` }
  })).json();
  const turns = Object.values(conv.mapping || {})
    .map(n => n?.message)
    .filter(m => m?.author?.role === "assistant")
    .map(m => {
      const out = {};
      for (const [k, v] of Object.entries(m.metadata || {})) {
        if (/model|slug|reason|think|effort|route|tier|switch/i.test(k)) out[k] = v;
      }
      return out;
    });
  console.log(JSON.stringify({ default_model_slug: conv.default_model_slug, turns }, null, 2));
})();
```

</details>

| 我当时看到的 | 能说明什么？ |
| --- | --- |
| `default_model_slug` 和 `model_slug` / `resolved_model_slug` 一致 | 这几个字段对得上。仅凭它们还原不了后台实际路由。 |
| `thinking_effort` 显示所选档位，如 `"max"`，还有 `reasoning_start_time` 和 `reasoning_end_time` | 能看到档位和时间记录。花了多久，不能说明这道题答得好不好。 |
| `model_switcher_deny` 是 `[]` | 这个列表当时是空的，其他限制仍有可能存在。 |

原笔记里我猜过“90% 是 IP 的问题”，也怀疑过后台会静默切到 `mini`。这次排查没有足够的证据支持这些猜测。

至于看 `proofofwork.difficulty` 给 IP 信任度打分，或者等 24～48 小时就一定能恢复，这两条也缺少公开依据。上面的脚本甚至没请求过 `chat-requirements`。[核实说明和脚本解读](./VERIFY.md)

## 第 5 步 📝 下次再碰上，我会少折腾一点

排查时我会先固定一个地区、一条线路。手机、网页、桌面端挨个看，尤其留意手机后台是不是还挂着旧代理。开着好几个 Codex 的话，先暂停其他任务，一个一个试。

这回最可惜的就是几样东西一起改了。用着顺了，回头却说不清到底是哪一步管用。**下次我就改一项，测一次。**

如果仍然报错或用不了某个功能，记下时间和时区、设备、报错原文，还有怎么操作能复现，再 [联系 OpenAI 支持](https://help.openai.com/en/articles/6614161-how-can-i-contact-support)。公开发截图前，记得遮住账号、IP、会话链接和凭据。
