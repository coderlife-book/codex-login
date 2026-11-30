# Codex 登录要手机号验证？先别急着重发验证码

ChatGPT 网页端能进，登录 Codex 却卡在手机号验证，验证码还收不到。这通常不是 Codex 坏了，是网络、账号状态、号码历史叠在一起的问题。

## 30 秒版

1. 别连续点「重新发送验证码」。
2. 固定一个网络，别频繁切节点、切地区。
3. 等 5 分钟，重新登录一次 Codex。
4. 仍要手机号，就换一个能收短信的号码。

第 4 步需要接码，可以从这里进（DogeSMS 邀请链接）：

<https://www.dogesms.com/r/coderwhy>

> 通过上面的链接注册，我会拿到返佣，价格和你直接注册一样。

## 为什么会被要求验证

- 节点被太多人用过，或者短时间内切了太多地区。
- 账号以前只聊天，最近突然高频用 Codex。
- 号码以前被别人绑过，平台已经不认。

同一个账号，ChatGPT 能进，不代表 Codex 一定不拦。

## 具体怎么处理

**先稳定网络。** 别一边失败一边切节点、切国家、换浏览器。多人共用节点就换一个干净的，这比反复点验证码有用。

**然后停几分钟。** 失败后连续点发送，只会让风控更严。等一会儿，重新登录一次。

**最后才是换号码。** 页面明确要手机号就绕不开短信。选号时注意：

- 选对平台，别买错服务项。
- 看清国家/地区、价格和成功率。
- 一个号码等太久没短信就换，别硬等。

## 别这么干

- 批量注册、薅免费额度。
- 同一网络反复登录一堆账号。
- 相信「百分百过验证」的说法。
- 把公共接码号码当找回账号的唯一方式。

## 常见问题

**是不是 OpenAI 在针对我的账号？** 大概率不是。节点不干净、用法突变、号码被人用过，正常用户也会被误伤。

**接码平台为什么收不到验证码？** 号码被太多账号用过、号段本身不好用，或者目标平台根本没发短信。收不到不一定是平台坏了，换个号码。

**免费账号更容易触发吗？** 有可能。免费额度容易被滥用，平台会更小心。稳定网络、正常使用，通常更稳。

需要接码的话，还是这个入口（同上，邀请链接）：

<https://www.dogesms.com/r/coderwhy>

更多细节：

- [排查指南](docs/codex-phone-verification-guide.md)
- [常见问题](docs/faq.md)
- [Issue 草稿](docs/github-issue-draft.md)
- [素材来源](docs/source-notes.md)
- [验证问答合集](https://github.com/coderlife-book/chatgpt-codex-login-verification)：几十个具体问题的短答案

---

英文摘要：Troubleshooting guide for "Codex asks for phone verification" — why it happens (shared proxy nodes, sudden heavy usage, reused phone numbers), the order to fix it, and how to receive an SMS code. Affiliate link disclosed above.
