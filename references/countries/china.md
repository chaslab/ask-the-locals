# China (mainland) playbook

Language: Simplified Chinese (简体中文). Always search the Chinese brand name (中文名) as well as any Latin name. Many brands have a distinct Chinese name, and Chinese shoppers search by it.

Search engine: **Baidu 百度** (baidu.com) is what Chinese users search with. Chinese-language queries on Google or Bing still reach SMZDM, news sites, Douyin video pages and some Zhihu. Xiaohongshu is a closed app and poorly indexed everywhere: try `site:xiaohongshu.com` or `<品牌> 小红书 避雷`, and if little comes back, say so rather than guess. If you can open URLs, try `https://www.baidu.com/s?wd=<中文>`.

## Where locals actually look

| Purpose | Site | Notes |
|---|---|---|
| **Where most people check first today** | Xiaohongshu 小红书 (xiaohongshu.com, "RED") | The main place Chinese shoppers look up a product before buying. It has lots of sponsored posts (广告 / 合作 / 种草), so: search `<品牌> 避雷`, `<品牌> 踩雷`, `<品牌> 真实测评`; prefer ordinary accounts with few followers; **read the comments**, where the real complaints often are. Needs login and blocks bots, so use `site:xiaohongshu.com` snippets. |
| Short-video reviews and live sales | Douyin 抖音, Kuaishou 快手 | Huge sales channel. Watch for 直播间 (live-stream) "deep discounts" off an inflated list price. |
| Main stores, sales volume, Q&A | JD.com 京东 (jd.com), Tmall 天猫 / Taobao 淘宝 (tmall.com, taobao.com), Pinduoduo 拼多多 | Official flagship = 官方旗舰店 / 自营. "已售 10万+" sales counts and 追评 (follow-up reviews) are useful. Pages often need login: use search snippets. |
| Long-form Q&A | Zhihu 知乎 (zhihu.com) | Less central than it used to be, but still useful for detailed answers. Search `<品牌> 怎么样`, `<品牌> 智商税`. Beware answers that end in a purchase link (带货). Blocks bots (403). |
| Deals and real buyer reports | SMZDM 什么值得买 (smzdm.com) | Price history, deal posts, and 晒单 (buyer posts) with comments. Strong for electronics and appliances. **Bot-friendly**: the best source for real dated prices. |
| Community, anti-hype groups | Douban 豆瓣 (douban.com) groups (小组), Baidu Tieba 百度贴吧 | Douban groups are often blunt about scams and 假洋牌. Douban search is rendered by JavaScript, so use `site:douban.com` snippets. |
| Ingredient lists | Meili Xiuxing 美丽修行 (bevol.cn), NMPA filing page | Full ingredient list with safety notes. |
| Video reviews and teardowns | Bilibili 哔哩哔哩 (bilibili.com), Douyin 抖音 | Bilibili teardown and lab-test channels are good for electronics and cosmetics ingredient tests. |
| Restaurants and local shops | Dianping 大众点评 / Meituan 美团 | See `category-traps.md` for fake-review signs. |
| Price history | Manmanbuy 慢慢买 (manmanbuy.com), SMZDM | Check whether a "discount" is real. |
| Specs, reference price, dealer quotes | ZOL 中关村在线 (detail.zol.com.cn), IT之家 (ithome.com), ifanr 爱范儿 | **These load from abroad.** Use them as the fallback when JD, Zhihu, Tieba, Bilibili or SMZDM search block you. |

## Regulators and hard records

| What | Where | How |
|---|---|---|
| Cosmetics registration and notification | NMPA 国家药品监督管理局 (nmpa.gov.cn), "化妆品注册备案信息" query | Domestic products are 国产 (备案号 like 粤G妆网备字…). Imports are 进口 (国妆网备进字… / 国妆特进字…). A "Japanese" or "French" brand filed as **国产** = made in China. "Special" cosmetics (whitening, sunscreen, hair dye) need 特证. |
| Health food (保健食品) | SAMR special-food query (特殊食品信息查询平台) | Real health food carries the blue-hat mark (蓝帽子) with 国食健注/国食健备 numbers. Ordinary food sold as "health" product has none, so it cannot legally claim health benefits. |
| Company registry | National Enterprise Credit Information Publicity System 国家企业信用信息公示系统 (gsxt.gov.cn); Tianyancha 天眼查 / Qichacha 企查查 for quick lookups. These often block bots or foreign IPs. For big companies, news and IPO prospectuses (招股书) are faster: search `<品牌> 母公司 成立 招股书`. | Check founding date, registered capital, address, shareholders, penalties (行政处罚), and whether the "foreign" brand is owned by a Chinese company. |
| Trademarks | CNIPA 中国商标网 (sbj.cnipa.gov.cn) | Who owns the Chinese trademark and since when. |
| Complaints | Black Cat Complaints 黑猫投诉 (tousu.sina.com.cn), 12315 | Note the volume and the top recurring complaint types. Its own search needs a login, but individual complaint pages load. Find them with `site:tousu.sina.com.cn <品牌>`. |
| Quality spot checks | SAMR and provincial 市场监督管理局 抽检 notices | Search `<品牌> 抽检 不合格`. |

## Search keywords (Chinese)

- Negative: `避雷` `踩雷` `智商税` `劝退` `后悔` `翻车` `差评` `缺点` `过敏` `烂脸` `闷痘` `搓泥` `没效果` `假货` `平替`
- Fake-foreign check: `<品牌> 假洋牌` `<品牌> 哪国的` `<品牌> 国产` `<品牌> 代工` `<品牌> 贴牌` `<品牌> 日本官网`
- Long-term: `<品牌> 用了一个月` `<品牌> 追评` `<品牌> 长期使用`
- Price: `<品牌> 历史低价` `<品牌> 多少钱`

## Local quirks

- From outside China, Zhihu, Tieba, Bilibili search, JD search, SMZDM search and 黑猫 search usually block bots. What still works: SMZDM single `/p/` posts, individual 黑猫 complaint pages, news sites, ZOL and IT之家. Brand sites (e.g. dji.com/cn) may redirect to the visitor's own country.

- 假洋牌 (fake-foreign brands) are common. Classic pattern: Chinese company, shell company in Japan/Korea/Europe, foreign-language packaging, made by a Chinese contract factory (代工厂). Read the back label: 生产企业 / 受托生产企业 / 委托方 / 原产国.
- 跨境 (cross-border e-commerce) listings may carry no Chinese registration. That is legal, but there is less recourse if something goes wrong.
- For a non-Chinese user checking a Chinese brand: Chinese reviewers are usually the most detailed source, especially on Xiaohongshu (comments), SMZDM, Bilibili and Zhihu. A Chinese brand marketed abroad as "German engineering" or similar is worth flagging.
