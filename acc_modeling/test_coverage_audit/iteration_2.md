📜 Iteration 2 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 新增关注测试：TWAMMInvariantTest、OrdersTest。
- 触达的外部函数：orders.mintAndIncreaseSellAmount/increaseSellAmount/decreaseSaleRate/collectProceeds、router.swap（TWAMM池）、positions.deposit/withdraw（全范围）、TWAMM extension lockAndExecuteVirtualOrders（通过 advanceTime 触发）。
- 状态转换映射：
  - 创建 TWAMM 池 -> deposit 全范围流动性 -> 创建时间分段订单 -> 通过 advanceTime 累积 totalAdvanced，并在 uint32 边界时强制执行虚拟订单。
  - decreaseSaleRate 减少活跃订单 saleRate；collectProceeds 将销售结果转给下单人。
  - swap 在全范围池执行交易但不更新本地账簿。
- 边界条件：advanceTime 在 totalAdvanced>uint32.max 时重置；approximateDuration 下界 256；startTime/endTime 限制在 uint64；skipAhead 限制 uint8；amount 受 token 余额限制。
- 覆盖的资产/负债入口：订单卖出金额转入 TWAMM 扩展，collectProceeds 从扩展取回；deposit/withdraw 改变池净头寸。
- 覆盖的二级指标：saleRate 计算（amount<<(32)/duration）、nextValidTime 对齐；未跟踪池内费用/指数累积。
- 覆盖的 debit/credit posting：订单卖出视为借出对应 token；collectProceeds 贷记收益；withdraw 在 collectFees=true/false 下减少活跃头寸。
- 精度相关入口：saleRate 通过移位除以持续时间；advanceTime 跳转跨越 uint32 边界时假设执行所有订单；未覆盖舍入遗留。
- 覆盖的 revert/require 分支：createOrder 对 SaleRateOverflow/MaxSaleRateDeltaPerTime；swap 对 PartialSwapsDisallowed/溢出；withdraw 对溢出；advanceTime 无显式 revert。
- 覆盖的用户输入组合空间：是否 isToken1、startDelay=0/非零、approximateDuration 范围、collectFees 开关、skipAhead fuzz、跨 token 余额约束。

2. 单元测试覆盖的部分（补充或细化）
- TWAMM 订单创建与 saleRate 计算在 startDelay=0 与非零的对齐路径。
- advanceTime 跨越 uint32.max 时调用 lockAndExecuteVirtualOrders 覆盖时间回绕场景。
- decreaseSaleRate/collectProceeds 结合 withdraw 释放流动性的基本流程。

3. 单元测试未覆盖的部分（新增）
- 虚拟订单执行后的池 token 余额与 TWAMM 扩展内部账簿未做对账，swap/collectProceeds 未验证资金来源与池 reserves 一致。
- saleRate 计算与 fee 收取之间的精度/舍入误差未校验（不同 duration、fee 组合）。
- advanceTime 在跨越边界时假设所有池均执行，未覆盖部分执行失败或跳过导致累计 saleRate 与池余额不同步的路径。
- collectProceeds 未验证 ordersId / poolKey 对应的累计执行索引或余额是否足够，可能允许重复或过量提取。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| 虚拟订单执行失败/跳过但 totalAdvanced 重置 | 订单 saleRate 继续累积但未真实扣减池资产，collectProceeds 可能支付不存在的收益 | advanceTime 越界时直接调用 lockAndExecuteVirtualOrders，未检查执行是否覆盖全部活跃订单且未做余额校验 | 可疑 |
| collectProceeds 未校验池 reserves | 借出资产不足时仍可贷记收益，形成资产减少不匹配 | 测试只断言函数不 revert，无对账 | 可疑 |
| saleRate 舍入/fee 交互未测 | 长期分段卖出累积误差可能导致资产虚增或减少 | 未对比 theoretical vs 实际收款 | 待下一轮 |

5. 重复性检查（与历史轮次对比）
- 是否重复：否。
- 若重复：N/A
- 重复理由简述：新增 TWAMM/Orders 维度，区别于 iteration_1 的 poolBalances/扩展费用路径。

6. 本轮结论
- 本轮关键新增思路：引入时间推进与虚拟订单执行的对账视角。
- 新的风险点：时间回绕导致虚拟订单未执行完毕即重置；collectProceeds 无资金核对。
- 是否需要下一轮：是。
- 下一轮建议方向：审阅 MEVCaptureRouter/RevenueBuybacks 等协议费与回购路径，对比核心余额与会计科目。
- 若发现 finding：暂未新增，但将持续跟踪 TWAMM 对账缺口。
