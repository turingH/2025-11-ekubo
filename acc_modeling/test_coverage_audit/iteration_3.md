📜 Iteration 3 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 新增关注测试：RevenueBuybacksTest。
- 触达的外部函数：RevenueBuybacks.configure/deconfigure/roll/collect/take/approveMax、orders.mintAndIncreaseSellAmount、positions.mintAndDeposit、twamm advanceTime（继承 BaseOrdersTest）。
- 状态转换映射：
  - configure 设置 token 的目标/最小持续时间与 fee 并记录 state；deconfigure 清空 state。
  - donate 直接将 token/ETH 转入 buybacks 合约，roll 读取合约余额并在 TWAMM 池上创建/续期订单，产出 endTime+saleRate。
  - collect 根据 token/fee/endTime 从 TWAMM 收益中提款；take 将 buybacks 合约余额转出。
- 边界条件：configure 对 minOrderDuration<=targetOrderDuration、>0 的 require；roll 对未配置 token revert；advanceTime 对时间推进覆盖 type(uint32) 边界。
- 覆盖的资产/负债入口：donate 增加 buybacks 合约持有资产；roll 将资产转为 TWAMM 卖单（假定资金离开合约）；collect 将收益转给调用者；take 提取未使用资产。
- 覆盖的二级指标：BuybacksState 中 targetOrderDuration/minOrderDuration/fee/lastEndTime/lastOrderDuration/lastFee 更新；saleRate 计算与 endTime 对齐。
- 覆盖的 debit/credit posting：donate 记借方（资产增加），roll 假定贷记 TWAMM 扩展卖出资产、借记 buybacks 合约余额，collect 为贷记收益、借记 TWAMM 持仓，take 借记合约余额。
- 精度相关入口：saleRate 计算依赖 TWAMM 时间分片；fee 通过 Q64.64；未验证舍入后余额。
- 覆盖的 revert/require 分支：configure 无效参数 revert；roll token 未配置 revert；collect/roll 未显式检查余额不足。
- 覆盖的用户输入组合空间：ETH/token 路径、不同 fee/duration、连续 roll/collect、跨时间 warp 测试。

2. 单元测试覆盖的部分（补充或细化）
- configure/roll/collect 的 happy path，包括 ETH 与 ERC20 两种资产、连续 roll 以及时间跨 uint32 边界。
- roll 返回 endTime 与 saleRate 的确定性断言（固定值场景）。
- take/approveMax 基本授权与余额移动行为验证。

3. 单元测试未覆盖的部分（新增）
- donate 后 roll 未核对 buybacks 合约余额与实际发送到 TWAMM 的金额，未验证 positions/twamm 接收资产；可能形成账面贷记但资产未离开合约。
- collect 对 TWAMM 收益的资金来源未核对池 reserves，缺少累计执行索引检查，可能重复提款或超额提款。
- roll 针对部分已存在订单的累积 saleRate、lastEndTime/lastFee 与实际资金余额未对账，长期可能出现 state 与资产不匹配。
- take 可以在未清算 open order 前提取合约余额，未验证与未来 deliverable 负债的关系（潜在资金挪用）。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| roll 未确认资产是否实际转入 TWAMM | 账上记录卖出（减少 buybacks 资产、增加订单卖出），但池/扩展未收到，对后续 collect 形成单边 posting | 测试只断言返回值，无 token balance 对比 | 可疑 |
| collect 对 TWAMM 收益缺少累计检查 | 可能重复提款导致资产减少>实际收益，形成资产侧亏空 | 未有对账或索引校验 | 可疑 |
| take 在 open order 存续时提走余额 | 未来交付资金被提前抽走，资产减少且负债（未完成订单）未同步 | 未有保护逻辑测试 | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：否。
- 若重复：N/A
- 重复理由简述：关注 buybacks 路径中的资金进出对账，区别于 iteration_2 的 TWAMM 时间回绕风险。

6. 本轮结论
- 本轮关键新增思路：检查捐赠资产到 TWAMM 卖单、再到收益提取的全链条对账缺口。
- 新的风险点：roll/collect/take 对核心余额与未结算订单缺少对账，可能出现资产提前提取或虚增收益。
- 是否需要下一轮：是。
- 下一轮建议方向：审阅 FlashAccountant/withdrawMultiple、Router 扩展捕获路径，对比锁仓资金与支付/偿还流程。
- 若发现 finding：将基于 buybacks 对账缺口形成新的 finding。
