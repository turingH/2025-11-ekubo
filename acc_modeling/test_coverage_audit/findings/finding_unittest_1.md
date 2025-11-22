# Finding 1 — Ledger Balance Risk from Uncovered Test Path

## 1. 触发条件（Trigger Conditions）
- 使用带扩展的池调用 `accumulateFees`，扩展内部未实际转移或结算对应资产（转账失败、返回空数据、四舍五入为零）。
- 随后依赖 `poolBalances` 记账结果进行 withdraw 或 swap，对资金可用性假设为真实入账。

## 2. 未覆盖路径描述（Uncovered Path）
- 测试仅在扩展调用成功时将 `amount0/amount1` 直接计入 `poolBalances`，缺乏对 token 真实余额或核心/仓位模块会计科目的核对。
- 若扩展吞掉转账或因舍入误差未入账，`poolBalances` 仍被增加，形成账面资产与链上资金错配。

## 3. 会计建模下的影响（Ledger Impact）
- 资产变化：账面资产增加（poolBalances +amount0/+amount1），实际链上资产可能不变。
- 负债变化：未对应增加，导致资产侧虚增。
- 权益变化：虚增，因资产虚高而权益被高估。
- 是否出现单边 posting：是。
- 是否可能长期累积失衡：是，重复调用可累积虚增资产。

## 4. 风险判定（Risk Level）
- Medium

## 5. 建议验证方向（Next Steps）
- 增加测试：调用 `accumulateFees` 后比对 core/positions/pool token 真实余额与 poolBalances 记录是否一致；模拟扩展返回成功但不转账的情境。
- 检查涉及的函数/变量：`MockExtension.accumulateFees`、`poolBalances` 记账、`collectFees` 提现路径、核心 fee 累计器。
- 可能的攻击前置条件：拥有扩展控制权或扩展可拒绝转账；用户可调用 accumulateFees 触发虚增。

## 6. 相关 iteration 记录
- 由 iteration_1 推导
