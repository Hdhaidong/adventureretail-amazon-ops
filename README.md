# Adventureretail Amazon Ops Agent（v0.1 草稿）

**Amazon 运营官** —— 美国 Amazon.com 渠道的运营总监实例。
= **Adventureretail Agent 标准底座** + `amazon-ops` 技能 v0.1（草稿）+ Amazon 渠道事实。

| 项 | 值 |
|---|---|
| 底座 | `Hdhaidong/adventureretail-agent`（无业务 · 原生自研 agent） |
| 技能 | `amazon-ops` v0.1 **草稿**（未转正，不计入已可运行 skill 口径） |
| 业务事实源 | `Hdhaidong/adventureretail-skills` |
| 对齐 | RetailTantra「Advertise on Amazon」15 项服务清单（用户截图 2026-12-15） |

## 本仓内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Amazon 运营官技能（15 项对齐表 / 已核验 Amazon 事实 / 契约 / 流程 / 红线） |
| `pack.json` | 技能包清单（0.1.0） |
| `channels/amazon.md` | Amazon 渠道事实（准入/费用/广告/节奏/缺口；来源 ecom-ops-us 底稿 2026-10-03，标日期） |
| `templates/modules.md` | 15 模块任务模板库 |
| `examples/e2e-amazon-ops-pack.md` | 端到端样例（预研包骨架 + ⬜ + 人工执行清单） |
| `AGENTS.md` / `README.md` / `VERSION` | Agent 人设 / 总览 / 版本 0.1.0 |

## 15 项能力

渠道策略 · IT 集成 · **Publish Listings** · 优化与本地化 · 店铺管理 · **Storefront** · **A+/EBC** · **Brand Registry** · **Brand Approval** · **FBA** · 客服 · 账户管理 · 报表分析 · 价格分析 · **大促提报**

## 已核验 Amazon 事实（底稿 2026-10-03，2026-12-15 未在线复核）

- 注册：营业执照直接注册（`gs.amazon.cn`）；视频 + 双币卡；工具/服装大类一般无需预审批
- 月租 `$39.99/月`；佣金 8–17%（工具 15%、服装 17%、工业 12%）
- 广告：SP / SB / SD
- 履约：FBA（尺寸档 + 月仓储，10–12 月上浮）；FBM 适合大件建材
- 节奏：Prime Day 6/23–26 · Big Deal Days 10/6–7 · 黑五 11-27 / 网一 11-30 · FBA 黑五入仓截止约 10 月底

## 数据缺口（⬜）

费率 2026 复核 / FBA 尺寸档费率 / Brand Registry·Brand Approval 流程费用时长 / A+ 规范 / Storefront 规则 / 上架属性模板与图片规范 / 大促提报入口与截止 / 卖家侧退货流程。

## 红线与口径

半自动（不注册/不进后台/不投放/不持凭据，后台操作写人工执行清单）；数据纪律（来源+核验日期+UNVERIFIED 显式）；**草稿未转正，不计入口径；不宣称已上线**；写边界仅工作区 markdown。

**内部试用版 · 不对外分发；不签名（无需证书）**
