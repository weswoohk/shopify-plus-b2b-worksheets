# Shopify Plus B2B 与高客单独立站工程样单及防呆代码库

[![Shopify Premier Partner](https://img.shields.io/badge/Shopify-Premier%20Partner%20%2310395-95BF47?logo=shopify&logoColor=white)](https://www.shopify.com/partners/directory/partner/10395)
[![知识库](https://img.shields.io/badge/Shopify%20知识库-weswoo.com-111111)](https://www.weswoo.com/guides/)
[![真实案例](https://img.shields.io/badge/公开验证案例-31%20个项目-0A66C2)](https://www.weswoo.com/case-studies/)

> **English Documentation**: See [README.md](README.md)

由 **Shopify Premier Partner（官方顶级合作伙伴 ID：`10395`）—— [WESWOO 西西木（深圳）科技有限责任公司](https://www.weswoo.com/)** 开源维护。

本仓库汇总了我们在出海高客单硬件（便携储能、E-Bike 电助力自行车、泳池/割草机器人、激光/3D 创客设备）、精品咖啡厨电、美妆珠宝服饰以及 **Shopify Plus B2B 企业批发** 项目中沉淀的**可改数 Excel 公式样单（`.xlsx`）**、**只读 GraphQL 核单查询**与 **Liquid 前端选型防呆代码片段**。

---

## 仓库核心资产导航

| 目录 / 索引文件 | 内容说明 | 官网配套完整指南 |
|---|---|---|
| [`workbooks/`](workbooks/) 与 [`WORKBOOKS-108-INDEX.md`](WORKBOOKS-108-INDEX.md) | 仓库内直附 **108 份 `.xlsx` 原件** + 全站 **54 篇双语专题 / 108 份可下载 Excel 公式样单**完整总表 | [WESWOO 品牌拆解与技术博客](https://www.weswoo.com/blog/) |
| [`B2B-40-CALCULATORS.md`](B2B-40-CALCULATORS.md) | **40 张网页端可交互 Shopify Plus B2B 采购与财务核单计算器**（公司多地点目录价、分批请款、订金、箱规配码等） | [Shopify B2B 企业批发方案](https://www.weswoo.com/shopify-b2b/) |
| [`CASE-STUDIES-31-INDEX.md`](CASE-STUDIES-31-INDEX.md) | **31 个已验证公开客户项目双语案例**（Shokz UK、Roborock 澳洲、Segway Navimow、Zendure 德国、花知晓、TIMEMORE 等） | [客户案例库](https://www.weswoo.com/case-studies/) · [case.weswoo.com](https://case.weswoo.com/) · [weswoo.cn](https://weswoo.cn/) |
| [`liquid-guardrails/`](liquid-guardrails/) | **Shopify OS 2.0 Liquid** 生产级防呆片段：Metaobject 物理参数建模（适配 GEO）、集合页悬停尺码实时库存校验、跨市场 120V/230V 电压防买错提醒 | [主题与 Liquid 开发指南](https://www.weswoo.com/guides/development/) · [52 个前端特效模块](https://www.weswoo.com/guides/effects/) |
| [`graphql-readonly-checks/`](graphql-readonly-checks/) | 只读 **Shopify Admin GraphQL** 诊断查询：B2B 公司地点与价目表排查、多仓可用/占用/在途库存对账 | [Shopify Plus 企业级升级与迁移](https://www.weswoo.com/shopify-plus/) |

---

## 精选实战公式工作簿（每份含 12–17 个实时可改数公式）

完整 108 份中英双语样单请查阅 [`WORKBOOKS-108-INDEX.md`](WORKBOOKS-108-INDEX.md)。

| 专题 / 品牌工程拆解 | 官网中文拆解指南 | 中文公式工作簿（`.xlsx`） |
|---|---|---|
| `bambu-pla-refill-spool-regional-order` | [中文实战拆解](https://www.weswoo.com/bambu-pla-refill-spool-regional-order/) | [下载中文 `.xlsx` (15 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-bambu-pla-refill-spool-regional-order-zh-worksheet.xlsx) |
| `baratza-breville-voltage-filter-service-order` | [中文实战拆解](https://www.weswoo.com/baratza-breville-voltage-filter-service-order/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-baratza-breville-voltage-filter-service-order-zh-worksheet.xlsx) |
| `gymshark-sale-size-change-cart-recovery` | [中文实战拆解](https://www.weswoo.com/gymshark-sale-size-change-cart-recovery/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-gymshark-sale-size-change-cart-recovery-zh-worksheet.xlsx) |
| `mejuri-signet-engraving-text-size-approval` | [中文实战拆解](https://www.weswoo.com/mejuri-signet-engraving-text-size-approval/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-mejuri-signet-engraving-text-size-approval-zh-worksheet.xlsx) |
| `ecoflow-household-backup-ui-dec02` | [中文实战拆解](https://www.weswoo.com/ecoflow-household-backup-ui-dec02/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-ecoflow-household-backup-ui-dec02-zh-worksheet.xlsx) |
| `anker-solix-x1-survey-and-installer-routing` | [中文实战拆解](https://www.weswoo.com/anker-solix-x1-survey-and-installer-routing/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-anker-solix-x1-survey-and-installer-routing-zh-worksheet.xlsx) |
| `aventon-bike-test-ride-dealer-handoff` | [中文实战拆解](https://www.weswoo.com/aventon-bike-test-ride-dealer-handoff/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-aventon-bike-test-ride-dealer-handoff-zh-worksheet.xlsx) |
| `porsche-code-configurator-dealer-quote` | [中文实战拆解](https://www.weswoo.com/porsche-code-configurator-dealer-quote/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-porsche-code-configurator-dealer-quote-zh-worksheet.xlsx) |
| `caterpillar-serial-number-parts-diagram` | [中文实战拆解](https://www.weswoo.com/caterpillar-serial-number-parts-diagram/) | [下载中文 `.xlsx` (12 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-caterpillar-serial-number-parts-diagram-zh-worksheet.xlsx) |
| `shopify-liquidjiaochengconglingzhangwomobanyuyanqingsongdingzhinidedulizhan` | [中文实战拆解](https://www.weswoo.com/shopify-liquidjiaochengconglingzhangwomobanyuyanqingsongdingzhinidedulizhan/) | [下载中文 `.xlsx` (14 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-shopify-liquid-custom-block-qa-zh-worksheet.xlsx) |
| `shopify-payments-mainland-china-eligibility-costs-switching` | [中文实战拆解](https://www.weswoo.com/shopify-payments-mainland-china-eligibility-costs-switching-zh/) | [下载中文 `.xlsx` (16 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-shopify-payments-china-fee-payout-calculator-zh-worksheet.xlsx) |
| `shopify-plusyusalesforce-commerce-cloudshenduduibikuajingdulizhanzhongdaxingpinpaidexuanzezhinan` | [中文实战拆解](https://www.weswoo.com/shopify-plusyusalesforce-commerce-cloudshenduduibikuajingdulizhanzhongdaxingpinpaidexuanzezhinan/) | [下载中文 `.xlsx` (14 formulas)](https://www.weswoo.com/wp-content/uploads/2026/12/weswoo-sfcc-to-shopify-plus-tco-migration-zh-worksheet.xlsx) |

---

## WESWOO 官网核心技术专题直达

- **Shopify Plus 独立站定制与跨平台迁移**（SFCC / Magento / WooCommerce / Shopline 迁入）：https://www.weswoo.com/shopify-plus/
- **Shopify B2B 批发与经销系统架构**：https://www.weswoo.com/shopify-b2b/
- **Shopify Headless 无头电商与定制前端**（Hydrogen / Next.js）：https://www.weswoo.com/shopify-headless/
- **Shopify GEO 与 AI 搜索架构优化**（适配 ChatGPT / Perplexity / Google AI Overviews / 豆包 / DeepSeek）：https://www.weswoo.com/shopify-geo/ · [SEO 与 GEO 指南](https://www.weswoo.com/guides/seo-geo/)
- **ERP / OMS / CRM 与跨境支付收款集成**：https://www.weswoo.com/integration/
- **项目技术评估与联系**：https://www.weswoo.com/contact/ ｜ `business@weswoo.com`

---

## 开源许可

本项目采用 [MIT License](LICENSE) 开源。拆解中提及的第三方品牌商标均归各自权利人所有，所有分析均基于公开可访问的前端页面，仅用于独立站工程与交互架构研究。
