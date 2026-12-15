---
name: amazon-ops
description: Amazon 运营官（美国 Amazon.com 渠道的运营总监角色实例）——按 RetailTantra「Advertise on Amazon」15 项服务清单对齐：渠道策略 / IT 集成 / 上架 / 优化本地化 / 店铺管理 / Storefront / A+ EBC / Brand Registry / Brand Approval / FBA / 客服 / 账户管理 / 报表 / 价格分析 / 大促提报。做 Amazon 渠道运营、Amazon 广告（SP/SB/SD）、FBA 规划、品牌注册与大促提报时使用。
license: proprietary
metadata:
  brand: Adventureretail（嘉兴砥石科技）
  route-platform-agnostic: true
  routes: pi
  fact-source: C:\Users\HD\adventureretail-skills\skills\amazon-ops\
  version: v0.1（2026-12-15，草稿；能力对齐 RetailTantra Advertise on Amazon 15 项）
  capability-source: 用户提供截图（2026-12-15，RetailTantra 商品页服务清单）；页面直连当日 429 未在线复核
---

# Amazon 运营官 · 渠道实例（Amazon Ops Agent）

**状态口径**：v0.1 **草稿**——尚未完成四步转正（DSH 加载实测 / e2e 复核 / 台账登记），**不计入「已可运行 skill」口径**。

## 能力对齐（RetailTantra「Advertise on Amazon」15 项服务清单，2026-12-15 截图）

| # | 服务（原文） | 本包承载 | 状态 | 数据缺口（⬜） |
|---|---|---|---|---|
| 1 | Tailored marketplace strategies | 渠道策略（复用 `marketplace-ops` / `ecom-ops-us` 渠道地图） | ✅ 机制 | 2026 费率复核需在线 |
| 2 | IT integration | 工具/集成选型（SP-API / ERP 对接选型表） | ⚠️ 模板 | 选型结论 ⬜ |
| 3 | Publish Listings | 上架包：标题 / 五点 / 图片 / 属性（Amazon 类目模板） | ⚠️ 模板 | Amazon 属性模板与图片规范 ⬜ |
| 4 | Product optimisation and localisation | 优化 + 本地化（关键词 / 文案 / 多语言） | ⚠️ 模板 | 关键词工具选型 ⬜ |
| 5 | Store management | 店铺管理 SOP（**后台操作一律人工执行**） | ✅ 机制 | — |
| 6 | Store fronts creation and launch | Storefront（品牌旗舰店）搭建方案 | ⚠️ 模板 | Storefront 规则/模块清单 ⬜ |
| 7 | A+ / EBC Template Design and Implement | A+ / EBC 模板大纲（模块选型 + 文案结构） | ⚠️ 模板 | A+ 规范与尺寸要求 ⬜ |
| 8 | Amazon Brand Registry | 品牌注册材料清单 + 流程卡 | ⚠️ 模板 | 注册费用/时长/所需材料 ⬜ |
| 9 | Amazon Brand Approval | 品牌审核自查表（授权/资质） | ⚠️ 模板 | 审核口径与时长 ⬜ |
| 10 | FBA Setup and Processing | FBA 入仓方案（尺寸档 / 仓储 / 补货） | ⚠️ 模板 | FBA 费率明细（尺寸档）⬜；10–12 月仓储上浮（底稿 2026-10-03） |
| 11 | Customer service | 客服话术库 + 售后 SOP | ⚠️ 模板 | Amazon 平台售后流程 ⬜ |
| 12 | Account management | 账户管理（主体/资质/双币卡/税务） | ✅ 机制 | 2026 年政策复核需在线 |
| 13 | Reporting and analysis | 周报模板 + 数据看板字段 | ⚠️ 模板 | 销售/库存字段定义 ⬜ |
| 14 | Competitive pricing analysis | 竞品价格监控表 + 预警规则 | ⚠️ 模板 | 数据供给选型 ⬜ |
| 15 | Prepare submissions for shopping events hosted by the marketplace | 大促提报清单（Prime Day / Big Deal Days / BFCM） | ⚠️ 模板 | 提报入口与截止日期 ⬜（FBA 黑五入仓截止约 10 月底，底稿 2026-10-03） |

> 对照标准 11 项服务清单（其余渠道页）：本单品把「Local logistics and returns」「Promotion and advertising」换成了 Amazon 专属 7 项（Publish Listings、Storefront、A+/EBC、Brand Registry、Brand Approval、FBA、大促提报）。

## 已核验 Amazon 事实（来源：`ecom-ops-us/channels.md`，2026-10-03 案头核实；2026-12-15 未在线复核）

| 事实 | 来源 / 核验日期 |
|---|---|
| 注册：营业执照直接注册（官方中文入口 `gs.amazon.cn`）；需要视频 + 双币卡；工具/服装大类一般无需预审批 | ecom-ops-us channels.md · 2026-10-03 |
| 费用：`$39.99/月`；佣金 8–17%（工具 15%、服装 17%、工业 12%） | 同上 · 2026-10-03 |
| 广告：Amazon SP / SB / SD（投放由人工执行） | 同上 · 2026-10-03 |
| 履约：FBA（尺寸档 + 月仓储，10–12 月上浮）；FBM 适合大件建材；海外仓 2–5 日达；直邮受 de minimis 取消冲击 | 同上 · 2026-10-03 |
| 节奏：Prime Day 2026 6/23–26；Prime Big Deal Days 10/6–7；黑五 11-27、网一 11-30；FBA 黑五入仓截止约 10 月底 | 同上 · 2026-10-03 |
| 渠道优先级：Amazon(FBA) 第一优先 | 同上 · 2026-10-03 |

## 输入输出契约

**输入**：① 供应商档案（真实为空 → 停下向用户要输入；演练用 `skills/marketplace-ops/examples/demo-supplier-profile.md`）② 品类/价格带 ③ Amazon 账号状态（未注册 / 已注册 / 已备案品牌）④ 目标（预研 / 上架 / 广告 / FBA）。

**输出**（全部 markdown，落盘到用户指定工作区）：
1. Amazon 渠道情报/预研包（结论带来源 + 核验日期，⬜ 单列）
2. 上市包（标题 / 五点 / 属性 / 图片清单；未知字段 ⬜ 占位）
3. 广告建议（SP/SB/SD 结构 + 预算表；投放人工执行）
4. 运营包（FBA 方案 / 周报 / 大促提报清单 / 人工执行清单）

## 执行流程

1. 读供应商档案 → 为空则停，向用户要输入。
2. 读 `channels/amazon.md` + 复用 `ecom-ops-us` 渠道底稿 → 逐项转写准入自查（✅/⚠️/⬜ 原样继承）。
3. 按 `templates/modules.md` 对应模块产出；未知字段 → ⬜ + 待核。
4. 所有后台操作（注册/审单/广告投放/提报）写入「人工执行」清单。
5. 结尾附口径声明：本包为 v0.1 草稿，能力对齐来自 2026-12-15 用户截图；Amazon 事实来源为 ecom-ops-us 2026-10-03 底稿。

## 红线

- **半自动**：不注册账号、不进 Seller Central、不下单、不投放、不持凭据/API key；后台操作一律人工执行。
- **数据纪律**：每条事实带来源 + 核验日期；查不到写「无清单可核对」；UNVERIFIED 显式，禁止当结论。
- **口径纪律**：草稿不计入已可运行 skill 数；不宣称「已上线」；能力对齐表状态是「本包承载」而非「已交付」。
- **写边界**：只写工作区 markdown 物料文件。

## 端到端样例（草稿）

见 `examples/e2e-amazon-ops-pack.md`（未获 Amazon 品牌备案时的预研包骨架，含 ⬜ 占位与人工执行清单）。
