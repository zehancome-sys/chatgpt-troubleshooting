# ChatGPT「降智」恢复手册

**一次从排查出口 IP 到重新验收的实战记录** · [先看核实说明与无脚本复测](./VERIFY.md)

这次把排障过程浓缩成了 5 步。换了网络、开了多个桌面实例，或者帮朋友排查时，都可以对照着看。

> [!IMPORTANT]
> 这是个人经验。调整线路、清理会话、重开对话后，使用体验有所改善。几项操作同时发生，无法确定是哪一步起了作用。文中的“90%”“静默切 mini”和“24～48 小时”均未经证实。
>
> 如果只想排查问题，先看 [服务状态](https://status.openai.com/) 和界面里的模型、用量提示，再用无痕窗口新开对话复测。无需购买住宅 IP，也不需要运行脚本。

## 第 1 步　排查病因，先看是不是 IP 触发风控

当时的猜测是，“ChatGPT 降智 90% 不是模型退化，而是出口 IP 触发了 OpenAI 的 Sentinel 风控 + 动态降级路由”，也就是前台挂旗舰名，后台静默切 `mini` 或砍推理深度。

这只是当时的排查思路，没有统计样本或后台路由记录支持这个比例和机制。OpenAI 提到过安全问题可能导致临时降级，也列出了用量、工作区权限和服务容量等其他原因。[模型功能访问排查](https://help.openai.com/en/articles/10258669-troubleshooting-model-feature-access)

- **自查出口**。当时用 `ip-api.com` 查看出口 IP 和 ASN，用 `chatgpt.com/cdn-cgi/trace` 对照站点看到的出口。分流时两个域名可能走不同线路，查询结果只代表各自那次请求。
- **典型雷区**。商业机房或多人共享的出口、两个代理软件同时接管系统网络、频繁跨地区切节点。先查客户端连接记录，看看实际命中了哪条规则。

## 第 2 步　搭“专线前置 + 住宅落地”链式代理，做精准分流

这里保留当时的网络配置，供已经在用分流的读者对照。遇到异常活动提示，建议先按 [OpenAI 的排查指引](https://help.openai.com/en/articles/10471992-why-am-i-receiving-a-suspicious-activity-alert) 暂停代理，在一台可信设备和一个可信网络上复测。

### 1. 准备落地线路

本次使用的是日本的独享静态住宅 SOCKS5 出口。配置前先查域名解析，再测经前置代理的连通性。当时第三方查询显示 `hosting: false`、`proxy: false`，这两个标签无法证明线路独享、属于家宽或被平台信任。

### 2. 链式代理 + 精准分流，别用全局链式

- **前置跳板**。通过 `dialer-proxy` 指定稳定的专线作为前置，落地走上述 SOCKS5 出口。可参照 [mihomo 的 dialer-proxy 说明](https://wiki.metacubex.one/config/proxies/dialer-proxy/)。
- **只分流 AI 域名**。用代理客户端的覆写脚本保留自定义规则，更新订阅后再检查一次。下表是这次指向家宽链式节点的域名。
- **关闭全局链式开关**。避免国内站、B 站、YouTube 和局域网流量全绕家宽，拖慢速度又白耗流量。

| 服务 | 当时使用的域名 |
| --- | --- |
| OpenAI | `chatgpt.com`、`openai.com`、`oaistatic.com`、`oaiusercontent.com`、`sora.com`、`chatgpt.livekit.cloud` |
| Claude | `claude.ai`、`claude.com`、`anthropic.com`、`claudeusercontent.com` |

这是个案列表。排查登录、上传或连接问题时，请另查 [OpenAI 网络建议及域名清单](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)。
静态节点推荐：https://sableproxy.com?sharecode=74673574

### 3. 四路实测验证分流

| 测试对象 | 本次预期路径 | 核对方法 |
| --- | --- | --- |
| `chatgpt.com` / `claude.ai` | 日本家宽出口 | 分别打开网页，查看各自命中的策略和出站节点 |
| 日常海外站 | 原有海外线路 | 确认没有命中 AI 专用规则 |
| 国内站 | `DIRECT` 直连 | 检查客户端连接记录 |
| 桌面端 / 多开实例 | 同一个本地代理端口 | 逐个发起请求，核对系统代理和各实例实际生效的配置 |

本次使用的本地端口是 `127.0.0.1:7890`，仅作示例。多开 Codex 时还检查了各实例的 `.env` 配置，并退出后台已废弃的旧代理软件，避免端口冲突。不要公开自己的 `.env` 或订阅地址。

## 第 3 步　清理旧会话，换完 IP 后重新登录

当时怀疑旧 Cookie 和长连接会“粘着”之前出口留下的降级标记。这个机制没有得到验证。想少折腾，可以先开无痕窗口，确认有差异再清理站点数据。

1. **退出历史会话**。本次在 ChatGPT 的 `Settings → Security and login → Active sessions` 里选择 `Log out all`，再确认 `Log out of all devices`。这会让当前设备立即退出，其他设备可能需要最多 30 分钟。操作前确认自己能重新登录。[退出所有设备的说明](https://help.openai.com/en/articles/9243857-how-do-i-log-out-of-all-of-my-devices)
2. **清理站点数据**。清理 `chatgpt.com` / `openai.com` 的 Cookie 与站点数据，在新线路下重新登录，**新开对话（New Chat）**。
3. **重启桌面端**。保存工作，彻底退出 `ChatGPT.exe`、Codex 桌面端和多开实例，再重新启动登录。

## 第 4 步　10 秒验收是不是真“满血”

“10 秒”指快速查看字段。要看原先的问题有没有改善，可以直接做 [同题复测](./VERIFY.md#同题复测)，比较同一道题在调整前后的表现。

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

### 当时记录的“满血合格线”

| 本次观察 | 当时的理解 | 核实说明 |
| --- | --- | --- |
| `default_model_slug` 与 `model_slug` / `resolved_model_slug` 一致 | 没被暗切 `mini` | 字段相符不能独立验证后台实际路由 |
| `thinking_effort` 为所选档位，如 `"max"`，并有 `reasoning_start_time` 和 `reasoning_end_time` | 保持了推理档位，能看到耗时 | 时间戳无法衡量推理质量，也不能证明实际算力 |
| `model_switcher_deny` 为 `[]` | 没有限流或禁用 | 空数组只说明这个字段当时没有列出条目，不能排除其他限制 |

**原笔记还提到两条猜测**。一是看 `chat-requirements` 里的 `proofofwork.difficulty`，认为前导 `0` 越少、有效位达到 4～5 位，或 `required: false` 就表示 IP 信任度更高。二是偶尔锁 `mini` 时静置 24～48 小时，等旧风控缓存过期。

这两条都缺少公开依据。上面的脚本也没有请求 `chat-requirements`。请以界面给出的限制原因、重置时间和实际复测结果为准。

## 第 5 步　日常防复发的 3 条习惯

1. **固定单地区**。本次固定使用同一地区的稳定线路，排查期间避免频繁跨国切换节点。
2. **多端别打架**。手机、网页、Codex 桌面端分别核对网络设置，避免电脑走一条线路、手机后台还挂着另一个地区的旧代理。
3. **多开错峰**。同时使用多个实例时，先暂停不必要的并发任务，逐个恢复，观察问题从哪一步开始复现。

如果仍然出现功能不可用、报错或异常活动提示，记录发生时间、设备、界面提示和复现步骤，再 [联系 OpenAI 支持](https://help.openai.com/en/articles/6614161-how-can-i-contact-support)。公开讨论时请隐去账号、IP、会话链接和网络凭据。

---

[核实说明与复测记录表](./VERIFY.md) · 本文为个人排障记录，已隐去私人路径、具体节点及线路标识。
