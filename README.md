# Loon 分流规则

个人 Loon 远程规则集。GitHub 文件列表按名称排序，不代表匹配顺序；Loon 里请按下面顺序从上到下引用。

## 引用顺序

| 顺序 | 文件 | 内容 | 策略 |
|---|---|---|---|
| 1 | [apple-ai.list](apple-ai.list) | Apple Intelligence / Siri AI | 固定节点 |
| 2 | [proxy.list](proxy.list) | YouTube、X、Telegram | 代理组 |
| 3 | [Google-Meta.list](Google-Meta.list) | Google、Gemini、Meta / Muse | 固定节点 |
| 4 | [cn.list](cn.list) | .cn、小米 / 米家、GEOIP CN | 直连 |

## 为什么是这个顺序

- Loon 按从上到下匹配，先命中先走。
- `apple-ai` 放最上，避免 Siri AI 域名被后面的直连规则抢走。
- `proxy` 必须在 `Google-Meta` 上面，先接住 `youtubei.googleapis.com`、`yt3.ggpht.com` 等 YouTube 域名，避免被 Google 后缀规则带走。
- `cn` 放最后兜底，文件内的 `GEOIP,CN` 也是最后一行。

## Raw 链接

```text
https://raw.githubusercontent.com/shengruxiahuax/loon-rules-apple-intelligence/main/apple-ai.list
https://raw.githubusercontent.com/shengruxiahuax/loon-rules-apple-intelligence/main/proxy.list
https://raw.githubusercontent.com/shengruxiahuax/loon-rules-apple-intelligence/main/Google-Meta.list
https://raw.githubusercontent.com/shengruxiahuax/loon-rules-apple-intelligence/main/cn.list
```
