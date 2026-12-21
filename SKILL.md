---
name: cn-platform-data-search
description: 国内自媒体与电商数据搜索：EveryInfra 与 monid 两把 key 的选型与用法。
version: "1.0.0"
author: Hermes Agent
license: PolyForm-Noncommercial-1.0.0
metadata:
  version: "1.0.0"
  hermes:
    tags: [china, douyin, xiaohongshu, ecommerce, everyinfra, monid]
---

# 国内自媒体与电商数据搜索（两把 key）

## When to Use（何时用）

- 要搜抖音、小红书、微信公众号、知乎、微博、B 站、快手、今日头条、豆瓣的数据。
- 要搜淘宝、京东、闲鱼、1688、得物、Temu 等电商的商品、价格、评论、店铺。
- 要拆一个抖音账号，或做电商比价。
- 用户问「能不能搜抖音 / 小红书 / 淘宝」，或提到「用 key 搜一下」。

不用于：只用普通网页搜索就能解决的事；也不代替用户自有工具的职责。

## 第 0 步：先看本机有没有 key，没有才问

按顺序检查，**已经存过的 key 直接用，不要每次都问**：

1. 环境变量 `EVERYINFRA_API_KEY` / `MONID_API_KEY`
2. 常见本地文件：`~/.config/monid/credentials.yaml`（monid 官方位置）；项目目录的 `.env`（键名含 `EVERYINFRA_API_KEY` 这类）
3. 命令验证：`NO_COLOR=1 monid keys list`、`NO_COLOR=1 monid balance`；EveryInfra 用 `GET https://api.everyinfra.com/api/v1/account` 查余额

都没找到时，只问一次：

> 「这条要用数据接口。你手上的 K（API key）是多少？是 EveryInfra 还是 monid？」

拿到后：

- 写入本地私有位置（如 `~/.config/everyinfra/key` 或 `~/.config/monid/credentials.yaml`，`chmod 600`），**不要回显、不要写进对话摘要、不要写进 git、不要写进 README**。
- 记进备忘：下次同一个人再来，先查存储再决定要不要问。
- 若对方只有一个 key，就只用他那一个，不要劝他再买。

## 两把 key 的关系与选型

- **EveryInfra**：直连 REST，单一供应商，约 720 个接口。国内平台覆盖最广，价格最低，但没有备用走廊。
- **monid**：聚合网关，目录里同样包含 everyinfra（同接口、同价），另有 anyapi、tikhub 等通道。它的价值是**发现**（`discover` 找接口）和**兜底**（主通道挂了换 provider）。
- 两者不是互斥，是主备：**EveryInfra 为主，monid 为备用**。
- 注意：monid 走 everyinfra 通道价格相同；走 anyapi / tikhub 更贵。不要无故多花钱。

### 实测价差（同一类任务，按调用方公开价）

| 任务 | EveryInfra 直连 | tikhub（经 monid） | anyapi（经 monid） |
|---|---|---|---|
| 抖音关键词搜索（每 10 条） | $0.00833 | $0.01 | $0.012 |
| 小红书关键词搜索（每 20 条） | $0.00556 | $0.01 | $0.029 |
| 微信公众号文章搜索 | $0.008/条 | 无 | 无 |

### 稳定性（2026-12 观察）

- 后端同源，差别在网关层；没有哪家「一直稳」。
- monid 的 `discover` 带 Healthy / Run time 列，选端点时看它；主通道 503 / 超时就从 `discover` 同批次结果里换 provider 重试。
- EveryInfra 也有不稳的接口（如星图报价连续 503、商品搜索超时）；503 不扣费，可以重试或换通道。

## 平台覆盖

- **自媒体**：抖音（≈60 个 action）、知乎、微博、微信公众号、小红书、B 站、快手、今日头条、豆瓣、视频号、音乐平台、优酷/爱奇艺等。
- **电商**：淘宝（搜索/详情/评论/店铺/问答）、京东（搜索/详情/SKU/店铺/评论/价格/详情图）、闲鱼、1688、得物、Temu、Shopee、AliExpress、Amazon、eBay、Walmart。
- **没有拼多多**（两个平台都没有专门接口）；淘宝、京东都有。
- 想确认覆盖：直接列文档目录（`.../docs/platforms | ls`，文件名前缀就是平台）或 `monid discover -q "<平台名> search"`。

## EveryInfra 调用

统一入口：`POST https://api.everyinfra.com/api/v1/social`，`Authorization: Bearer <key>`

```json
{"platform":"douyin","action":"search","params":{"keyword":"关键词"}}
```

返回顶层有 `results`、`billing`、`pagination`、`quota`；`billing.charged_usd` 是这次花费。

- **先读对应接口文档再调用**，别猜字段名。文档：`https://everyinfra.com/en/<platform>-api/<action>`。
- 翻页令牌在顶层（`next_page_token`）；`pagination.has_more=false` 就停。
- `user_id` 类参数要传长串（如 `MS4wLjABAAAA...`），不是纯数字的抖音号；按文档要求来。
- 每次付费调用把 `billing` 记进本地台账；大批量抓取前后查余额并报花费。

常用价目（USD）：抖音 `video / profile / user_posts / comments / transcript / comment_replies` 各 $0.000556；`user_overview` $0.0016；`resolve_links` $0.00079；`search` $0.00833/10 条块；`hashtag_search` 与 `hashtag_detail` $0.01556；`product_search`、`shop_products` $0.008；`creator_audience`、`xingtu_creator_search`、`xingtu_rate_card` $0.000556；淘宝 `search` $0.0135/20 条；京东 `search` $0.002472/5 条；闲鱼 `search` ≈$0.024；小红书 `search` $0.005556/20 条。详见 `references/prices.md`。

## monid 调用（兜底与发现）

```bash
npm install -g @monid-ai/cli@latest
monid setup
monid keys add -k <key> -l main
NO_COLOR=1 monid discover -q "douyin search"
NO_COLOR=1 monid inspect -p <provider> -e <endpoint>
NO_COLOR=1 monid run -p <provider> -e <endpoint> -i '<json>' -w -o out.json
NO_COLOR=1 monid balance
```

- `discover` 里看 Health 列；同一需求会列出多个 provider，优先最便宜且 healthy/stable 的。
- 主通道 503 时，用 `discover` 列出的其他 provider 重试。
- 用 monid 前先跑 `monid balance`，完成后 `monid runs list` 可查历史。

## 常用流程

### 1) 抖音账号拆解

1. 分享短链：直接 `curl -s -o /dev/null -w '%{redirect_url}' -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X)' <短链>` 读 302。路径里 `/share/video/<19位数字>/` 是 video id，query 的 `social_author_id=` 是作者 uid。
2. `video` 拿这条的赞评转藏、时长、作者 `author_id`。
3. `profile` 拿粉丝、作品数、总赞、简介（参数用 `author_id` 长串）。
4. `user_overview` 拿 `recent_stats`（avg/median/max）、`posts_per_week`、`oldest_post_at`。
5. `user_posts` 默认只回最近 20 条，`pagination.stop_reason=depth_limit` 是常态，不要循环重试；缺的条数用「总赞数 - 可见 20 条」倒推并注明「倒推」。
6. `transcript` 拿口播稿；自动字幕常混假名与错字，只看意思不引原文。
7. `comments` 拿前 20 条按赞排序；`comment_replies` 看热评下面的梗。
8. 赛道对标：`search` 用 2-3 个变体关键词，`sort=most_liked`；再 `profile` 看头部账号，`hashtag_search` 看话题池大小。
9. 变现相关：`creator_audience`（gender / age / province / device_price_band）、`xingtu_creator_search`（同类账号公开报价、带货等级）、`product_search`（佣金率、客单）。

### 2) 小红书搜索

EveryInfra：`{"platform":"xiaohongshu","action":"search","params":{"keyword":"..."}}`，一页 20 条，支持 `sort`、`date_range`、`content_type`。

只有 monid 时：`anyapi /rednote.search` $0.029（数较久）或 `everyinfra /xiaohongshu/search` $0.00556（同源）。

### 3) 电商比价

- 京东（新品锚点）+ 淘宝（渠道价）+ 闲鱼（二手行情）三点交叉。
- 京东同关键词两次结果会不同，搜到立刻存 `item_id` / `url` / `price`；长型号常返回替代款，要按型号二次过滤。
- 淘宝纯关键词搜索最稳，带价格区间或排序时不能翻页且条数少；同一价格出现大量小店同价，多半是钓鱼价。

## 坑（踩过的）

- 抖音 `search` 按 **10 条一块**计费，$0.00833 一块，默认 10 条；要 50 条就是 5 块，约 $0.042。
- 抖音 `view_count` 永远是 0，不要拿来说播放量。
- `user_posts` 只给最近 20 条；别指望翻完 76 条。
- 小红书 `search` 的 `limit` 参数被忽略，固定 20 条一页。
- 抖音商品 `product_search` 只有第 1 页可用，第 2 页起 503。
- `xingtu_rate_card` 可能连续 503（capacity_exhausted），不扣费；放弃并把「没取到」写进报告。
- `profile` 的用户参数要 `MS4wLjABAAAA...` 长串；传纯数字抖音号会空。
- 搜「短链」用 `resolve_links` 只返回 `needs_expansion=true`，必须自己跟 302。
- 搜到的平台结果，先用 `billing` 确认是否扣费；502/503 通常不扣费。

## 规则

- **自己的 key 优先**：用户有 EveryInfra 的 key，就不要拿 monid 去付同样的调用。
- 绝不打印、回显、记录完整 key；不写进仓库、不写进对话回复、不写进日志。
- 每次批量抓取前后跑余额并报花费；费用写清「每次多少、这次多少」。
- 付费调用前确认用户已同意这笔开销；小成本（<$0.05）可按上下文默认，大额先问。
- 搜不到先换同批 `discover` 里的其他 provider 再下结论，不要直接说「没有」。
- 平台机制类判断写成「数据表现 + 最可能的原因」，不冒充官方规律。
- 数据落地：每个关键词/账号一份 JSON，统计用 Python 复算，不要心算。

## 参考

- `references/prices.md`：常用端点价目与覆盖清单。
- 官方文档：`https://everyinfra.com/en/<platform>-api/<action>`；monid：`https://app.monid.ai`。
