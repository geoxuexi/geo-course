<p align="center">
  <a href="https://geoxuexi.net/start/"><img src="assets/banner.svg" alt="GEO学习网 7 天免费课程：自己做 GEO，让豆包推荐你" width="100%"></a>
</p>

<p align="center">
  <a href="https://geoxuexi.net/start/"><b>开始学习</b></a> ·
  <a href="https://geoxuexi.net/data/">每周 AI 引用榜</a> ·
  <a href="https://geoxuexi.net/tools/">免费工具</a> ·
  <a href="https://github.com/geoxuexi/geo-tools">工具源码</a>
</p>

<p align="center">
  <img alt="7 天" src="https://img.shields.io/badge/课程-7_天-0f6b5c">
  <img alt="免费" src="https://img.shields.io/badge/价格-免费-0f6b5c">
  <img alt="CC BY-NC 4.0" src="https://img.shields.io/badge/协议-CC_BY--NC_4.0-0f6b5c">
</p>

# GEO 7 天入门课：大纲、要点和模板

GEO（生成式引擎优化）是让你的内容更容易被豆包、DeepSeek、通义千问、腾讯元宝这类 AI 在回答里引用的方法。这门课用 7 天带你完整做一遍：先看清 AI 现在怎么说你，再改内容和网站，然后去 AI 常读的平台发布，最后用数据确认效果。

这个仓库放的是课程的**大纲、每天的要点、动手清单和可以直接用的模板**。完整的讲解、案例和小测在 [geoxuexi.net/start/](https://geoxuexi.net/start/)，同样免费。

## 七天怎么安排

| 天 | 要解决的问题 | 做完你手里会有 | 用时 | 全文 |
|---|---|---|---|---|
| [第 1 天](days/day-1.md) | 豆包等 AI 是怎么决定引用哪些网页的？ | 一张 6 行的“AI 引用观察表” | 约 50 分钟 | [读全文](https://geoxuexi.net/start/day-1/) |
| [第 2 天](days/day-2.md) | 怎么给品牌做一次 AI 体检？ | 你的“第 0 天基线”：提及率和说法准确率 | 约 2 小时 | [读全文](https://geoxuexi.net/start/day-2/) |
| [第 3 天](days/day-3.md) | 怎么找出 AI 最常引用哪些网站？ | 一张信源地图和 5 个目标问题 | 约 1.5 小时 | [读全文](https://geoxuexi.net/start/day-3/) |
| [第 4 天](days/day-4.md) | 怎么写一篇 AI 愿意引用的文章？ | 一篇答案前置、有数字有出处的文章 | 约 2 小时 | [读全文](https://geoxuexi.net/start/day-4/) |
| [第 5 天](days/day-5.md) | AI 搜不到我的网站怎么办？8 项技术检查 | 一份 8 项技术检查结果 | 约 1.5 小时 | [读全文](https://geoxuexi.net/start/day-5/) |
| [第 6 天](days/day-6.md) | GEO 站外怎么做，内容该发在哪些平台？ | 一张平台信息核对表，两篇站外发布 | 约 1.5 小时 | [读全文](https://geoxuexi.net/start/day-6/) |
| [第 7 天](days/day-7.md) | 怎么判断 GEO 有没有效果？复测方法 | 第一次复测和一份周报 | 约 1 小时 | [读全文](https://geoxuexi.net/start/day-7/) |

用时包括阅读和动手。第 2、4 天最重，时间紧可以把一天拆成两天。没有网站的人可以跳过第 5 天。

## 你需要准备什么

- 一部能用豆包和 DeepSeek 的手机，第 2 天起最好再加上腾讯元宝或通义千问
- 一张表格，在线表格、Excel 或者纸都行
- 想清楚你希望被推荐的是什么：一个品牌、一家店、一个产品，或者你自己

不需要会写代码，也不需要买任何工具。

## 模板

| 模板 | 用在哪天 | 说明 |
|---|---|---|
| [AI 引用观察表](templates/01-AI引用观察表.md) | 第 1 天 | 3 个问题 × 2 个 AI，记下引用了谁 |
| [AI 体检记录表](templates/02-AI体检记录表.csv) | 第 2 天 | CSV，可以用 Excel 或 WPS 打开；问题清单可以用[体检问卷](https://geoxuexi.net/tools/checkup/)生成 |
| [发布前检查清单](templates/04-发布前检查清单.md) | 第 4 天 | 8 条，发布文章前逐条过一遍 |
| [8 项技术检查表](templates/05-8项技术检查表.md) | 第 5 天 | 其中 5 项可以用[门禁检查](https://geoxuexi.net/tools/site-check/)自动查 |
| [robots.txt 配置](templates/05-robots.txt) | 第 5 天 | 放行国内主要爬虫，改一行域名就能用 |
| [平台信息核对表](templates/06-平台信息核对表.md) | 第 6 天 | 核对各平台上的名称、地址、电话、营业时间 |
| [GEO 周报模板](templates/07-GEO周报模板.md) | 第 7 天 | 每次复测后写几行，给自己或老板看 |

## 这门课有什么不一样

- **每一步都有出处。** 课里的数字要么来自论文和官方文档，要么来自本站自己的实测，并给出链接。“GEO”这个词出自被 KDD 2024 收录的论文 [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735)。
- **用本站自己做案例。** GEO学习网也在用这门课的方法给自己做 GEO。2026 年 12 月 10 日的基线是：100 个“学 GEO”的问题问了 4 个国内 AI，796 个回答里本站一次都没有被提到。我们每周用同一套问题复测，把这个数字往上推的过程全部公开，见 [AI 引用榜](https://geoxuexi.net/data/)。
- **不承诺结果。** 没有人能保证豆包推荐你。课程能做到的是：让你知道 AI 现在怎么回答你的问题，你的内容有没有可能被选中，改完之后用数据确认有没有变化。

## 适合谁

- **做新媒体或内容运营的**：重点看第 3、4、6 天，写法和平台是最需要调整的。
- **做 SEO 的**：重点看第 2、3、7 天，GEO 的衡量方式和 SEO 很不一样。
- **中小企业老板**：重点看第 1、2、7 天，先看清现状、学会验收，再决定投不投入。
- **刚入行做服务商的**：七天都要认真做。

## 学完之后

- [GEO 中级课](https://geoxuexi.net/courses/intermediate/)：20 节，讲 AI 怎么写出一个回答、怎么测才能分清真实效果和运气等。
- [行业动态](https://geoxuexi.net/dongtai/)：每周一期，AI 信源变化、政策法规、岗位行情。
- [geo-tools](https://github.com/geoxuexi/geo-tools)：课里用到的两个工具的源码。

## 协议和转载

本仓库的文字采用 [CC BY-NC 4.0](LICENSE) 协议：可以转载和改编，需要署名“GEO学习网”并链接到 https://geoxuexi.net ，不可用于商业用途。发现内容有错，欢迎提 issue。
