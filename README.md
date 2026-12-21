# 国内自媒体与电商数据搜索 · cn-platform-data-search

一个给 AI Agent 用的 Skill：用一把 key 检索抖音、小红书、微信公众号、知乎、微博、B 站、快手，以及淘宝、京东、闲鱼、1688、得物等电商数据。

不绑平台官方账号，不用登录，按次计费（几分钱一次），不用自己写爬虫。

> **English summary**: A Hermes / Claude Code / Codex skill for querying Chinese social media (Douyin, Xiaohongshu, WeChat, Zhihu, Weibo, Bilibili, Kuaishou) and e-commerce (Taobao, JD, Xianyu, 1688, Dewu) data through a paid API gateway. It covers key setup, endpoint selection, price comparison, real pitfalls, and standard workflows such as Douyin account audits.

---

## 它能干什么

| 类别 | 平台 | 能拿到的数据 |
|---|---|---|
| 短视频 / 图文 | 抖音、小红书、快手、B 站 | 关键词搜索、作品详情、账号主页、作品列表、评论与回复、字幕稿、热榜、话题 |
| 文字社区 | 微信公众号、知乎、微博、今日头条、豆瓣 | 文章搜索、正文、评论、作者信息 |
| 电商 | 淘宝、京东、闲鱼、1688、得物、Temu、Shopee | 商品搜索、价格、详情、评价、店铺、SKU |
| 达人商业数据 | 抖音（星图） | 粉丝画像、公开报价、带货等级、近 30 天成交额区间 |

**没有拼多多**。淘宝、京东、闲鱼都有。

## 两把 key 怎么选

这个生态里有两个入口，接口高度重叠：

| | EveryInfra | monid |
|---|---|---|
| 形态 | 直连 REST API | CLI 聚合网关 |
| 覆盖 | 约 720 个接口 | 除自有外，还聚合 EveryInfra、anyapi、tikhub 等 |
| 价格 | 主通道最低 | 走自己的通道更贵 |
| 作用 | **主力** | **发现接口 + 主通道挂了时兜底** |

价格对比（公开目录价）：

| 任务 | EveryInfra | tikhub | anyapi |
|---|---|---|---|
| 抖音搜索（每 10 条） | $0.00833 | $0.01 | $0.012 |
| 小红书搜索（每 20 条） | $0.00556 | $0.01 | $0.029 |
| 公众号文章搜索 | $0.008/条 | 无 | 无 |

**用法：EveryInfra 为主，monid 为备。** 不要同一个需求两边都付钱。

## 安装

需要 Python 3.9+。装好 Skill 后，Agent 会在遇到国内平台搜索需求时自动加载。

```bash
git clone https://github.com/nykc2w55fv-boop/cn-platform-data-search.git
mkdir -p ~/.hermes/skills/research
cp -r cn-platform-data-search ~/.hermes/skills/research/
```

Claude Code 放进 `~/.claude/skills/`，Codex 放进你项目的 `skills/` 目录即可，SKILL.md 是纯 Markdown 加 frontmatter，通用。

想要 monid 兜底的话再装一次 CLI：

```bash
npm install -g @monid-ai/cli@latest
monid setup
```

## 第一次用：给 key

技能会先检查本机有没有存过 key，**存过就直接用，不会再问**。没存过才会问：

> 你手上的 K（API key）是多少？是 EveryInfra 还是 monid？

拿到后存到本地，权限 600，不要提交进 git：

```bash
# EveryInfra
mkdir -p ~/.config/everyinfra
printf '%s' 'YOUR_KEY' > ~/.config/everyinfra/key
chmod 600 ~/.config/everyinfra/key
export EVERYINFRA_API_KEY="$(cat ~/.config/everyinfra/key)"

# monid
monid keys add -k YOUR_KEY -l main
```

申请地址：EveryInfra 官网；monid 为 <https://app.monid.ai/access/api-keys>。

## 一个最小例子

```python
import json, os, urllib.request

key = os.environ["EVERYINFRA_API_KEY"]
body = {"platform": "douyin", "action": "search", "params": {"keyword": "城市骑行"}}
req = urllib.request.Request(
    "https://api.everyinfra.com/api/v1/social",
    data=json.dumps(body).encode(),
    headers={"Authorization": f"Bearer {key}", "Content-Type": "application/json"},
    method="POST",
)
with urllib.request.urlopen(req, timeout=60) as r:
    d = json.loads(r.read())
print(len(d["results"]), d["billing"]["charged_usd"])
```

## 仓库内容

```
SKILL.md              技能主体：选型、调用、流程、坑
references/prices.md  端点价目与平台覆盖快照
LICENSE               PolyForm Noncommercial 1.0.0
COMMERCIAL.md         商业授权说明
```

## 说明

- 价格、规则、接口字段会变，动手前以平台页面为准，本仓库只作导航。
- 只做公开数据的检索，不抓登录态、私密内容或个人隐私。
- 使用时请注意各平台的内容规范与当地法律，采集后自己负责合规。

## 许可

[PolyForm Noncommercial License 1.0.0](LICENSE)。个人学习、研究和非营利使用免费；商业用途请看 [COMMERCIAL.md](COMMERCIAL.md)。
