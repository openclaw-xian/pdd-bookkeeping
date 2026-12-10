# Changelog

## 0.2.15 — 2026-12-10

- orders：结束日 +1 天、下载按钮遮挡/真实鼠标点击/报表行严格匹配、下载超时 45s；单店默认超时 600s。
- promo：只取「花费(元)」指标卡，排除「每笔/每单/笔均」单均指标。
- kefu：截图钉宽 1908、从 y=0 截整页含店铺名；目标 png 被删时不再误判“数据未变”。
- bills：无流水日且汇总一致时标「区间内无流水」，不再误报 ❌。
- 总控：子进程输出改日志文件，避免受限沙箱管道 EPERM；启动打印 PRODUCT_ROOT。
- 文档：区分业务产物 `<root>/<店铺>/<期间>/` 与操作留痕 `<ledgerRoot>/店铺/...`。

## 0.2.14 — 2026-11-30

- 模块客服/推广测试金额继续脱敏。

## 0.2.13 — 2026-11-30

- 模块测试文档金额/单量脱敏为 <金额>/<单量>。

## 0.2.12 — 2026-11-30

- 模块测试文档脱敏：临时绝对路径替换为 <临时目录>。

## 0.2.11 — 2026-11-30

- 补统一并发模型文档：模块内按店铺并发，一店一 space + 一 page；模块顺序执行。

## 0.2.10 — 2026-11-28

- README 补 orders 3 个月 / kefu 62 天限制与模块 root 口径。

## 0.2.9 — 2026-11-28

- C1：README 删除“必须 clone 四个模块仓库”和 child_not_found 矛盾说明，明确只装本 skill。
- C3：README 的 skillsRoot 改为实际存在的 modulesRoot。

## 0.2.8 — 2026-11-27

- 脱敏：真实店铺名/推广金额改为 `<店铺>`/`<金额>`。
- 默认路径从 `<旧默认路径>` 改为 `process.cwd()/pdd-bills`。
## 0.2.7 — 2026-11-27

- 店铺账本按导出 period 的起始月归档，不再用当前月份。
- 修复 2026-10 记录写进 2026-11 目录的问题。

## 0.2.6 — 2026-11-27

- 店铺账本 outputs 按模块过滤，不再把整个期间目录所有文件都记到每个模块。
- bills/promo/orders/kefu 只记录本模块产物。

## 0.2.5 — 2026-11-27

- 读取共享账本配置；店铺账本自动复用同一目录。
- 未配置时仍返回 `ledger_root_required`。

## 0.2.4 — 2026-11-27

- 首次使用必须指定 `ledgerRoot`，未配置返回 `ledger_root_required`，不再默认 C 盘。
- 店铺账本不会在未配置时写入。

## 0.2.3 — 2026-11-27

- 新增店铺级账本 `shop-ledger.mjs`：`店铺/<店铺>/<模块>/<YYYY-MM>/操作记录.jsonl`。
- 总控每跑完一个模块，按店铺记录导出结果、产物、runId。
- 生成 `店铺/<店铺>/店铺档案.json`。

## 0.2.2 — 2026-11-27

- 修复订单模块日期：结束日不再用 `to+1`（今天不能选明天），改为选到 `to` 当天。
- 批量导出弹窗显式写入用户时间范围，避免默认“近90天”覆盖查询范围。
- 放宽报表列表匹配并延长等待，解决生成报表后找不到下载按钮。
- 实测订单：2026-11-01~2026-11-27，<单量> 单，paySum=<金额>，recvSum=<金额>。
- 四模块完整跑通：bills done、promo done/no_data、orders done、kefu done。

## 0.2.1 — 2026-11-27

- 修复总控把模块 `no_data` 误判为 missing/failed：读取子模块 report，`no_data` 视为正常完成。
- 实测内置 `modules/promo`：<店铺> 2026-11-01~2026-11-27，spend=<金额>，生成推广花费.md/截图/账单信息.md。
- 第一次 no_data、第二次有数据，确认总控两种情况都能处理。

## 0.2.0 — 2026-11-27

- `pdd-bookkeeping` 改为唯一入口；`bills/promo/orders/kefu` 四个 skill 原样内置到 `modules/`。
- 总控不再依赖 `~/.agents/skills` 外部路径，默认从本 skill `modules/` 调用。
- 缺少 `modules` 返回 `modules_missing`，先问用户导出内容；时间由用户指定。
- 模块格式/字段/默认值/校验规则完全沿用原 skill。

## 0.1.2 — 2026-11-21

- README 增加 5 个 skill 安装清单、仓库链接、git clone / mklink 示例和装完自检。
- 明确总控不包含子 skill；只装总控会报 child_not_found。

## 0.1.1 — 2026-11-21

- 3 店 10 月总控实测：bills 21.9s、promo 10.1s、orders 47.3s、kefu 15.1s，全部 done，exit 0。
- 一店已有账单时 bills 子 skill skipped，总控按产物校验仍记 done（含义为已完整）。

## 0.1.0 — 2026-11-21

- 新增记账四件套总控：bills → promo → orders → kefu，模块顺序执行。
- 自动生成四份子配置，校验四类产物，汇总 report.json / summary.txt。
- 支持 `modules/only/concurrency/periodDir/label/kefu retention`。
- 单店 10 月实测：bills skipped（已有产物）、promo 5.9s、orders 29.6s、kefu 14.2s，全部产物齐全。
