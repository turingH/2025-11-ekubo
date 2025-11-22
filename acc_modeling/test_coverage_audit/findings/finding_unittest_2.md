# Finding 2 — Buybacks Roll & Collect Without Cross-Module Balance Checks

## 1. 触发条件（Trigger Conditions）
- 向 RevenueBuybacks 合约直接 donate ERC20/ETH 后调用 `roll` 创建/续期 TWAMM 订单。
- 未验证资金是否实际转入 TWAMM/Positions；随后在订单执行或时间推进后调用 `collect` / `take` 或其他模块（如 withdrawMultiple）提取同一资产。
- 无全局余额 invariant，依赖本地状态字段（lastEndTime/lastFee/saleRate）。

## 2. 未覆盖路径描述（Uncovered Path）
- `roll` 依据 buybacks 合约余额计算 saleRate 并提交订单，但测试未核对核心/池/扩展的真实余额是否收到资产。
- `collect` 仅断言不 revert，未检查 TWAMM reserves/执行索引，可能重复或超额领取。
- 多模块组合时，同一虚增或已提取资产可在 `take` 或 `withdrawMultiple` 中再次借出/转出。

## 3. 会计建模下的影响（Ledger Impact）
- 资产变化：账面记录卖单并在 collect/take/withdraw 中减少资产，但若资金未实际投入池/扩展，则链上资产不足。
- 负债变化：未对应记录未结算订单负债，collect/take/withdraw 可能透支。
- 权益变化：因虚假收益或透支导致权益被高估或为负。
- 是否出现单边 posting：是，可能多次贷记同一资产而无真实入账。
- 是否可能长期累积失衡：是，重复 roll/collect/withdraw 会放大缺口。

## 4. 风险判定（Risk Level）
- High

## 5. 建议验证方向（Next Steps）
- 在测试中记录 roll 前后 buybacks/positions/twamm/core 的 token 余额与 saleRate，对比 pool reserves；模拟扩展/transfer 失败或舍入为零。
- 为 collect 添加累计执行索引/余额核对，阻止重复提取；roll 后锁定对应资产避免 take/withdrawMultiple 重复转出。
- 关注函数/变量：`RevenueBuybacks.roll`、`collect`、`take`、`BuybacksState.lastEndTime/lastFee`、核心余额检查、TWAMM 执行索引。

## 6. 相关 iteration 记录
- 由 iteration_3 与 iteration_5 推导
