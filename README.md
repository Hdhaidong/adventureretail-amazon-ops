# Adventureretail Amazon Ops Agent（v1.0 完整运营）

**Amazon 运营官** —— 美国 Amazon.com 渠道的**完整运营 Agent**。
= **Adventureretail Agent 标准底座** + `amazon-ops` v1.0 技能 + Amazon 渠道事实。

| 项 | 值 |
|---|---|
| 底座 | `Hdhaidong/adventureretail-agent`（无业务 · 原生自研 agent） |
| 技能 | `amazon-ops` **v1.0**（21 模块 SOP：策略/账户/集成/上架/优化/A+/Storefront/品牌/FBA/库存/订单/退货/客服/卖家支持/促销/价格/广告/大促/报表） |
| 业务事实源 | `Hdhaidong/adventureretail-skills` |
| 能力对齐 | RetailTantra「Advertise on Amazon」15 项服务（用户截图 2026-12-15）+ ERP 功能行 + 渠道广告 |

## 本仓内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Amazon 运营官 v1.0（完整运营：角色/21 模块索引/契约/流程/已核验事实/红线） |
| `templates/modules.md` | **21 模块完整 SOP**（每模块：目标 → 输入 → 步骤 → 输出模板 → 检查清单 → 禁止） |
| `channels/amazon.md` | Amazon 渠道事实（ecom-ops-us 底稿 2026-10-03；费率/注册/广告/节奏；未在线复核） |
| `examples/e2e-amazon-ops-pack.md` | 端到端样例（demo supplier → 预研/上架/品牌/FBA/运营/广告/周报 + 人工执行清单） |
| `pack.json` / `VERSION` | 1.0.0 |

## 21 模块（对齐）

A 策略与账户：渠道策略 · 账户管理 · IT 集成
B 上架与内容：Publish Listings · 优化本地化 · A+/EBC · Storefront · Brand Registry · Brand Approval
C 履约：FBA
D 日常运营：库存 · 订单 · 退货退款 · 客服 · 卖家支持 · 促销
E 增长：价格分析 · 渠道广告（SP/SB/SD）· 大促提报
F 报表：销售与库存报表

## 已核验 Amazon 事实（底稿 2026-10-03，2026-12-15 未在线复核）

- 注册：营业执照 + `gs.amazon.cn`；视频 + 双币卡
- 月租 `$39.99/月`；佣金 8–17%（工具 15%、服装 17%、工业 12%）
- 广告：SP / SB / SD
- FBA：尺寸档 + 月仓储（10–12 月上浮）；黑五入仓截止约 10 月底
- 节奏：Prime Day 6/23–26 · Big Deal Days 10/6–7 · 黑五 11-27 / 网一 11-30

## 数据缺口（⬜ 如实）

2026 费率在线复核 / FBA 尺寸档费率明细 / Brand Registry·Brand Approval 流程费用时长 / A+ 规范 / Storefront 规则 / 上架属性模板与图片规范 / 大促提报入口与截止 / 卖家侧退货流程。

## 红线

半自动（不注册/不进后台/不投放/不持凭据，后台操作写人工执行清单）；数据纪律（来源+核验日期+UNVERIFIED 显式）；口径（不宣称已上线、不承诺过审/流量/ACOS）；写边界仅工作区 markdown。

**内部试用版 · 不对外分发；不签名（无需证书）**

## 数据抓取（2026-12-15）

- 链接清单：`data/links.amazon-com.csv`（candidate，需人工核实）
- 抓取：`powershell -ExecutionPolicy Bypass -File scripts\fetch-links.ps1 -Keyword "xxx"` → `data\snapshots\<日期>\` + `status.csv`（公开页、低频、无登录、无凭据）
