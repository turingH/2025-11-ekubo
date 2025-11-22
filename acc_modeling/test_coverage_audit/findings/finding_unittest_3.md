# Finding 3 — Fee-on-Transfer Wrapping & Router Multi-Hop Without Balance Reconciliation

## 1. 触发条件（Trigger Conditions）
- 资产为 fee-on-transfer 或税费代币，用户先 wrap 为包装 token（假设 1:1）。
- 包装 token 经 router 多跳 swap 进入多池或 buybacks roll，池/合约按未扣税金额记账。
- 随后执行 collect/take/claim/withdrawMultiple 等提取路径，未核对链上实际余额。

## 2. 未覆盖路径描述（Uncovered Path）
- wrap 记录 totalSupply = 输入数量，但因扣税实际收到的底层减少；测试未覆盖非 1:1 包装。
- router 多跳使用包装 token 进行 swap，pool 根据 amountSpecified 贷记 reserve/feeGrowth，未检查实际转入。
- buybacks roll/collect/take、incentives claim 或 core withdrawMultiple 可基于虚高的 poolBalances/reserves 重复提取。

## 3. 会计建模下的影响（Ledger Impact）
- 资产变化：链上实际资产 < 账面记录的 reserves/poolBalances/totalSupply。
- 负债变化：collect/take/claim/withdraw 等负债减少按账面数执行，导致资产不足以覆盖负债。
- 权益变化：因账面高估资产与收益，权益被虚增，可能为负。
- 是否出现单边 posting：是，swap/roll 贷记未收到的资产，后续提取形成单边贷记。
- 是否可能长期累积失衡：是，多跳与多模块重复提取放大缺口。

## 4. 风险判定（Risk Level）
- High

## 5. 建议验证方向（Next Steps）
- 增加测试：fee-on-transfer 代币 wrap/unwarp + router 多跳，核对 wrapper 底层余额与 totalSupply；swap 后比对池实际 token 余额 vs reserves/feeGrowth。
- buybacks roll/collect/take 前后核对链上余额，拒绝基于虚增余额的 saleRate/collect。
- 在 incentives claim、withdrawMultiple 后对核心 token 余额与总账进行对账，阻断重复提取。
- 关注函数/变量：TokenWrapper.wrap/unwrap、Router exactInput/Output 多跳、pool reserves/feeGrowth、RevenueBuybacks.roll/collect/take、rewardPerShare/ rewardPool 余额、withdrawMultiple 转账。

## 6. 相关 iteration 记录
- 由 iteration_6、iteration_8、iteration_10 推导
