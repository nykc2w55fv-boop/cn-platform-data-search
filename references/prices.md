# 端点价目与平台覆盖（2026-12 快照）

价格以平台页面为准，这里只供估算。EveryInfra 的计价单位要看清：有的是每次，有的是每 10 条、每 20 条、每 5 条。

## 抖音（douyin）

| action | 价格 | 备注 |
|---|---|---|
| `search` | $0.00833 / 10 条块 | 最多 50 条/次；默认 10 条 |
| `video` | $0.000556 / 次 | 单条视频详情；同一 URL 1 小时内重复不扣费 |
| `profile` | $0.000556 / 次 | 账号主页；账号已封禁/删除不扣费 |
| `user_posts` | $0.000556 / 次 | 只返回最近 20 条 |
| `user_overview` | $0.0016 / 次 | 包含 recent_stats、posts_per_week |
| `comments` | $0.000556 / 次 | 默认 20 条顶层评论 |
| `comment_replies` | $0.000556 / 次 | 需要 `comment_id` |
| `transcript` | $0.000556 / 次 | 自动字幕，可能有假名与错字 |
| `resolve_links` | $0.000792 / 次 | 短链只返回 needs_expansion，需自己跟 302 |
| `hashtag_search` / `hashtag_detail` | $0.01556 / 次 | 话题池大小、视频数、点赞数 |
| `creator_audience` | $0.000556 / 次 | dimension=age/gender/province/device_price_band |
| `xingtu_creator_search` | $0.000556 / 次 | 星图公开报价、带货等级、成交额区间 |
| `xingtu_rate_card` | $0.000556 / 次 | 可能 503 capacity_exhausted，不扣费 |
| `product_search` | $0.008 / 次 | 只有第 1 页可用 |
| `shop_products` | $0.008 / 次 | 一页 10 条 |
| `user_live` | $0.000792 / 次 | 是否直播 |

## 小红书（xiaohongshu）

| action | 价格 | 备注 |
|---|---|---|
| `search` | $0.005556 / 次 | 一页 20 条，`limit` 被忽略 |
| `note` | $0.005556 / 次 | 单篇全文 |
| `comments` / `reviews` | $0.005556 / 次 | 评论与商品评价 |
| `product_search` | $0.005556 / 次 | 小红书商城商品 |
| `search_users` | $0.005556 / 次 | 找账号 |

## 微信公众号（wechat_oa）

- `article_search` $0.008 / 条。

## 电商

| 平台 | action | 价格 | 备注 |
|---|---|---|---|
| 淘宝 taobao | `search` | $0.0135 / 20 条 | 纯关键词最稳；带价格区间/排序只回 10-20 条且不能翻页 |
| 淘宝 | `product-detail` / `reviews` / `shop` / `questions` | 约 $0.000556-$0.001 | |
| 京东 jd | `search` | $0.002472 / 5 条 | 同关键词两次结果不同，搜到立刻存链接 |
| 京东 | `product-detail` / `skus` / `shop` / `reviews` / `product-price` / `description-images` | 约 $0.000556-$0.001 | |
| 闲鱼 xianyu | `search` | ≈$0.024 / 次 | 二手行情 |
| 1688 | `search` / `product-detail` / `image-search` | — | 批发价 |
| 得物 dewu | `product_summary` | $0.005556 / 次 | |
| Temu / Shopee / AliExpress / Amazon / eBay / Walmart | 搜索与详情 | — | |

**没有拼多多**（EveryInfra 与 monid 都没有专门接口）。

## 平台覆盖（EveryInfra，约 720 个 action）

国内自媒体：抖音 ~60、知乎 27、微博 27、微信公众号 18、小红书 17、B 站 14、快手 12、今日头条、豆瓣、视频号、喜马拉雅/网易云等。

电商：淘宝、京东、闲鱼、1688、得物、Temu、Shopee、AliExpress、Amazon、eBay、Walmart。

海外社媒：Instagram、Twitter/X、TikTok、YouTube、Threads、Reddit、Facebook、LinkedIn、Google 等。

## monid 里的其他通道（供兜底比对）

| 需求 | provider / endpoint | 价格 |
|---|---|---|
| 抖音搜索 | anyapi `/douyin.search_videos` | $0.012 |
| 抖音搜索 | tikhub `/api/v1/douyin/search/fetch_general_search_v2` | $0.01 |
| 小红书搜索 | tikhub `/api/v1/xiaohongshu/app_v2/search_notes` | $0.01 |
| 小红书搜索 | anyapi `/rednote.search` | $0.029 |
| 公众号搜索 | everyinfra `/wechat_oa/article_search` | $0.008/条 |

用 `monid discover -q "<query>"` 可看当时的 Health 与 Run time。
