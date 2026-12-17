---
title: A lightweight DEFI
date: 2026-12-10 20:24:17
tags:
---

Flow:


<div style="font-family: 'SF Mono', 'Fira Code', Menlo, Consolas, monospace; background: #1a1d23; padding: 2rem 1.5rem; border-radius: 12px; max-width: 860px; margin: 1rem auto; overflow-x: auto;">
  <div style="min-width: 640px;">
    <svg viewBox="0 0 900 320" width="100%" style="display:block;">
      <defs>
        <marker id="arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M 0 0 L 10 5 L 0 10 z" fill="#a78bfa"/>
        </marker>
      </defs>
      <line x1="90" y1="70" x2="810" y2="70" stroke="#e2e8f0" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="90" y1="55" x2="90" y2="85" stroke="#e2e8f0" stroke-width="2.5" stroke-linecap="round"/>
      <text x="90" y="38" font-size="14" font-weight="700" fill="#f1f5f9" text-anchor="middle">t0</text>
      <line x1="330" y1="55" x2="330" y2="85" stroke="#e2e8f0" stroke-width="2.5" stroke-linecap="round"/>
      <text x="330" y="38" font-size="13" font-weight="700" fill="#f1f5f9" text-anchor="middle">settleTime</text>
      <line x1="690" y1="55" x2="690" y2="85" stroke="#e2e8f0" stroke-width="2.5" stroke-linecap="round"/>
      <text x="690" y="38" font-size="13" font-weight="700" fill="#f1f5f9" text-anchor="middle">endTime</text>
      <path d="M 90 115 L 90 138 L 330 138 L 330 115" fill="none" stroke="#60a5fa" stroke-width="2" stroke-dasharray="5 3"/>
      <text x="210" y="130" font-size="13" font-weight="700" fill="#93c5fd" text-anchor="middle">MATCH (0)</text>
      <text x="210" y="158" font-size="11" fill="#cbd5e1" text-anchor="middle">存款期 · deposit</text>
      <path d="M 330 115 L 330 138 L 690 138 L 690 115" fill="none" stroke="#34d399" stroke-width="2" stroke-dasharray="5 3"/>
      <text x="510" y="130" font-size="13" font-weight="700" fill="#6ee7b7" text-anchor="middle">EXECUTION (1)</text>
      <text x="510" y="158" font-size="11" fill="#cbd5e1" text-anchor="middle">计息期 · claim / refund</text>
      <path d="M 690 115 L 690 138 L 810 138 L 810 115" fill="none" stroke="#fbbf24" stroke-width="2" stroke-dasharray="5 3"/>
      <text x="750" y="130" font-size="13" font-weight="700" fill="#fcd34d" text-anchor="middle">FINISH (2)</text>
      <text x="750" y="158" font-size="11" fill="#cbd5e1" text-anchor="middle">还本期 · withdraw</text>
      <line x1="330" y1="85" x2="330" y2="215" stroke="#475569" stroke-width="1.5" stroke-dasharray="3 3"/>
      <line x1="330" y1="215" x2="560" y2="215" stroke="#a78bfa" stroke-width="2" stroke-dasharray="6 3" marker-end="url(#arr)"/>
      <text x="450" y="207" font-size="12" font-weight="600" fill="#c4b5fd" text-anchor="middle">也可能直接</text>
      <text x="450" y="235" font-size="12" font-weight="700" fill="#c4b5fd" text-anchor="middle">UNDONE (4)</text>
      <text x="450" y="253" font-size="11" fill="#a5b4fc" text-anchor="middle">任一侧为 0</text>
      <line x1="330" y1="85" x2="330" y2="295" stroke="#475569" stroke-width="1.5" stroke-dasharray="3 3"/>
      <line x1="330" y1="295" x2="410" y2="295" stroke="#f59e0b" stroke-width="2" stroke-dasharray="5 3"/>
      <text x="418" y="292" font-size="11" font-weight="600" fill="#fbbf24">注意：</text>
      <text x="418" y="309" font-size="11" fill="#fcd34d">liquidate(3) 可以从 settleTime 就开始，不必等到 endTime</text>
    </svg>
  </div>
</div>

Function list:

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 1.5rem; border-radius: 12px; max-width: 1000px; margin: 1rem auto; overflow-x: auto;">
  <table style="width: 100%; border-collapse: collapse; font-size: 0.9rem; color: #e2e8f0; min-width: 1000;">
    <thead>
      <tr style="border-bottom: 2px solid #475569;">
        <th style="text-align: left; padding: 0.7rem 2.8rem 0.7rem 0.6rem; color: #f1f5f9; font-weight: 700; white-space: nowrap;">Action</th>
        <th style="text-align: left; padding: 0.7rem 2.8rem 0.7rem 0.6rem; color: #f1f5f9; font-weight: 700; white-space: nowrap;">Caller</th>
        <th style="text-align: left; padding: 0.7rem 2.8rem 0.7rem 0.6rem; color: #f1f5f9; font-weight: 700; white-space: nowrap;">Time / State</th>
        <th style="text-align: left; padding: 0.7rem 0.6rem; color: #f1f5f9; font-weight: 700; white-space: nowrap;">Fund Flow</th>
      </tr>
    </thead>
    <tbody>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #93c5fd; font-weight: 600; white-space: nowrap;">depositLend</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Lender</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">before settle · MATCH</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Lender transfers BUSD into the pool</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #93c5fd; font-weight: 600; white-space: nowrap;">depositBorrow</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Borrower</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">before settle · MATCH</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Borrower transfers BTC into the pool</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #6ee7b7; font-weight: 600; white-space: nowrap;">claimLend</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Lender</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">after settle · EXECUTION</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Only mints sp; funds do not move</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #6ee7b7; font-weight: 600; white-space: nowrap;">claimBorrow</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Borrower</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">after settle · EXECUTION</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Mints jp + disburses loan BUSD</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #6ee7b7; font-weight: 600; white-space: nowrap;">refundLend</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Lender</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">after settle · EXECUTION</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Refunds unmatched BUSD to lender</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #6ee7b7; font-weight: 600; white-space: nowrap;">refundBorrow</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Borrower</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">after settle · EXECUTION</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Refunds unused BTC to borrower</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #fcd34d; font-weight: 600; white-space: nowrap;">withdrawLend</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Lender</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">· FINISH / LIQUIDATION</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Burns sp, withdraws principal + interest BUSD</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #fcd34d; font-weight: 600; white-space: nowrap;">withdrawBorrow</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Borrower</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">· FINISH / LIQUIDATION</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Burns jp, withdraws remaining BTC</td>
      </tr>
      <tr>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #fca5a5; font-weight: 600; white-space: nowrap;">liquidate</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">Multisig</td>
        <td style="padding: 0.65rem 2.8rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">after settle · EXECUTION</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">Sells collateral for BUSD to repay debt; <br>remaining collateral returned to borrower</td>
      </tr>
    </tbody>
  </table>
</div>


Settle (**Matching function**) :

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 1.8rem; border-radius: 12px; max-width: 900px; margin: 1rem auto; color: #e2e8f0; line-height: 1.6; font-size: 0.92rem;">
  <div style="font-size: 1.3rem; font-weight: 700; color: #f1f5f9; margin-bottom: 1.2rem;">settle 流程</div>
  <div style="display: flex; align-items: center; gap: 0.7rem; margin-bottom: 0.6rem;">
    <span style="display: inline-block; width: 26px; height: 26px; line-height: 26px; text-align: center; background: #2563eb; color: #fff; border-radius: 50%; font-size: 0.75rem; font-weight: 700; flex-shrink: 0;">1</span>
    <span style="color: #f1f5f9; font-weight: 600;">settle(pid) 被调用 <span style="color: #64748b; font-weight: 400; font-size: 0.82rem;">— 必须由多签通过 validCall 触发</span></span>
  </div>
  <div style="margin-left: 2rem; background: #15171c; border: 1px solid #2a2f3a; border-radius: 10px; padding: 0.9rem 1.1rem; margin-bottom: 0.7rem;">
    <div style="font-size: 0.75rem; color: #64748b; font-weight: 700; margin-bottom: 0.5rem;">前置检查（不满足直接 revert）</div>
    <div style="display: flex; flex-direction: column; gap: 0.35rem; font-family: 'SF Mono',monospace; font-size: 0.8rem;">
      <div><span style="color: #fca5a5;">require</span> <span style="color: #cbd5e1;">block.timestamp &gt; settleTime</span> <span style="color: #64748b;">← 已过结算日</span></div>
      <div><span style="color: #fca5a5;">require</span> <span style="color: #cbd5e1;">pool.state == MATCH</span> <span style="color: #64748b;">← 只能撮合一次，调完就变 EXECUTION/UNDONE</span></div>
    </div>
  </div>
  <div style="display: flex; align-items: center; gap: 0.7rem; margin: 0.9rem 0 0.5rem 2rem;">
    <span style="display: inline-block; width: 26px; height: 26px; line-height: 26px; text-align: center; background: #7c3aed; color: #fff; border-radius: 50%; font-size: 0.75rem; font-weight: 700; flex-shrink: 0;">2</span>
    <span style="color: #f1f5f9; font-weight: 600;">lendSupply &gt; 0 && borrowSupply &gt; 0 ？</span>
  </div>
  <div style="display: flex; gap: 1rem; margin-left: 2.5rem; flex-wrap: wrap;">
    <div style="flex: 1 1 220px; background: #2a1f3d; border: 1px solid #4c3575; border-radius: 10px; padding: 1rem;">
      <div style="font-size: 0.78rem; color: #c4b5fd; font-weight: 700; margin-bottom: 0.4rem;">否（任一侧为 0）→ UNDONE</div>
      <div style="font-family: 'SF Mono',monospace; font-size: 0.78rem; color: #c4b5fd; margin-bottom: 0.5rem; line-height: 1.5;">state = UNDONE<br>settleAmountLend = lendSupply<br>settleAmountBorrow = borrowSupply</div>
      <div style="color: #cbd5e1; font-size: 0.82rem;">没有撮合，用户走 emergency*Withdrawal 原路退回本金</div>
    </div>
    <div style="flex: 2 1 400px;">
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 1rem;">
        <div style="font-size: 0.78rem; color: #6ee7b7; font-weight: 700; margin-bottom: 0.7rem;">是 ↓ 进入撮合计算</div>
        <div style="display: flex; align-items: flex-start; gap: 0.6rem; margin-bottom: 0.8rem;">
          <span style="display: inline-block; width: 22px; height: 22px; line-height: 22px; text-align: center; background: #0ea5e9; color: #fff; border-radius: 50%; font-size: 0.7rem; font-weight: 700; flex-shrink: 0;">3</span>
          <div style="flex: 1;">
            <div style="color: #f1f5f9; font-weight: 600; font-size: 0.88rem; margin-bottom: 0.3rem;">查预言机价格，算两个值</div>
            <div style="font-family: 'SF Mono',monospace; font-size: 0.78rem; color: #7dd3fc; line-height: 1.6;">
              prices = getUnderlyingPriceView(pid)<br>
              totalValue = borrowSupply × (prices[1] / prices[0])<br>
              <span style="color: #94a3b8;">↑ 抵押物折成 lendToken 计价的总价值</span><br>
              actualValue = totalValue × 1e8 / martgageRate<br>
              <span style="color: #94a3b8;">↑ 抵押率约束下，最多能支撑多少借款</span>
            </div>
          </div>
        </div>
        <div style="display: flex; align-items: flex-start; gap: 0.6rem; margin-bottom: 0.7rem;">
          <span style="display: inline-block; width: 22px; height: 22px; line-height: 22px; text-align: center; background: #0ea5e9; color: #fff; border-radius: 50%; font-size: 0.7rem; font-weight: 700; flex-shrink: 0;">4</span>
          <div style="color: #f1f5f9; font-weight: 600; font-size: 0.88rem;">lendSupply vs actualValue 比大小 → 看谁是瓶颈</div>
        </div>
        <div style="color: #94a3b8; font-size: 0.82rem; line-height: 1.55; margin-bottom: 0.6rem; padding: 0.5rem 0.7rem; background: #1a2633; border-left: 3px solid #3b5a73; border-radius: 0 6px 6px 0;">
          Either all the USDC can be lent out (leaving some collateral), or only part of the USDC can be lent out (leaving some USDC).
        </div>
        <div style="display: flex; gap: 0.8rem; flex-wrap: wrap; margin-bottom: 0.8rem;">
          <div style="flex: 1 1 170px; background: #1a2633; border: 1px solid #3b5a73; border-radius: 8px; padding: 0.8rem;">
            <div style="font-size: 0.75rem; color: #93c5fd; font-weight: 700; margin-bottom: 0.4rem;">lendSupply &gt; actualValue</div>
            <div style="font-size: 0.78rem; color: #cbd5e1; line-height: 1.55;">
              <span style="color: #fca5a5;">钱多货少</span><br>
              settleAmountLend = actualValue<br>
              settleAmountBorrow = borrowSupply<br>
              <span style="color: #64748b;">抵押物全用上，多余资金靠 refundLend 退</span>
            </div>
          </div>
          <div style="flex: 1 1 170px; background: #1a2633; border: 1px solid #3b5a73; border-radius: 8px; padding: 0.8rem;">
            <div style="font-size: 0.75rem; color: #6ee7b7; font-weight: 700; margin-bottom: 0.4rem;">lendSupply &lt;= actualValue</div>
            <div style="font-size: 0.78rem; color: #cbd5e1; line-height: 1.55;">
              <span style="color: #6ee7b7;">货多钱少</span><br>
              settleAmountLend = lendSupply<br>
              settleAmountBorrow = lendSupply × martgageRate / (prices[1] × 1e8 / prices[0])<br>
              <span style="color: #64748b;">资金全用上，多余抵押物靠 refundBorrow 退</span>
            </div>
          </div>
        </div>
        <div style="display: flex; align-items: center; gap: 0.6rem;">
          <span style="display: inline-block; width: 22px; height: 22px; line-height: 22px; text-align: center; background: #0ea5e9; color: #fff; border-radius: 50%; font-size: 0.7rem; font-weight: 700; flex-shrink: 0;">5</span>
          <div style="font-family: 'SF Mono',monospace; font-size: 0.8rem; color: #6ee7b7;">state = EXECUTION + emit StateChange(pid, MATCH, EXECUTION)</div>
        </div>
      </div>
    </div>
  </div>
  <div style="margin-top: 1.4rem; background: #15171c; border: 1px solid #2a2f3a; border-radius: 10px; padding: 0.9rem 1.1rem;">
    <div style="font-size: 0.85rem; font-weight: 700; color: #f1f5f9; margin-bottom: 0.6rem;">数字示例（BUSD=1, BTC=50000, 抵押率 200%）</div>
    <div style="font-family: 'SF Mono',monospace; font-size: 0.78rem; color: #cbd5e1; line-height: 1.7;">
      <span style="color: #93c5fd;">例 A：</span>lend=1000 BUSD, borrow=2 BTC<br>
      <span style="padding-left: 1.2rem; display: inline-block;">totalValue = 2 × 50000 = 100,000 → actualValue = 100,000 / 2 = 50,000</span><br>
      <span style="padding-left: 1.2rem; display: inline-block; color: #6ee7b7;">1000 &lt;= 50000 → 分支 B：settleLend=1000, settleBorrow=1000×2/50000=0.04 BTC</span><br>
      <span style="padding-left: 1.2rem; display: inline-block; color: #64748b;">剩余 1.96 BTC 走 refundBorrow</span><br><br>
      <span style="color: #93c5fd;">例 B：</span>lend=1000 BUSD, borrow=0.01 BTC<br>
      <span style="padding-left: 1.2rem; display: inline-block;">totalValue = 0.01 × 50000 = 500 → actualValue = 500 / 2 = 250</span><br>
      <span style="padding-left: 1.2rem; display: inline-block; color: #fca5a5;">1000 &gt; 250 → 分支 A：settleLend=250, settleBorrow=0.01 BTC</span><br>
      <span style="padding-left: 1.2rem; display: inline-block; color: #64748b;">剩余 750 BUSD 走 refundLend</span>
    </div>
  </div>
  <div style="margin-top: 1rem; background: #1f1f2e; border: 1px solid #334155; border-radius: 10px; padding: 0.9rem 1.1rem;">
    <div style="font-size: 0.85rem; font-weight: 700; color: #f1f5f9; margin-bottom: 0.5rem;">全程不动的东西</div>
    <div style="display: flex; gap: 0.6rem; flex-wrap: wrap;">
      <span style="background: #2a2f3a; color: #94a3b8; padding: 0.2rem 0.6rem; border-radius: 5px; font-size: 0.78rem;">不转账</span>
      <span style="background: #2a2f3a; color: #94a3b8; padding: 0.2rem 0.6rem; border-radius: 5px; font-size: 0.78rem;">不铸币</span>
      <span style="background: #2a2f3a; color: #94a3b8; padding: 0.2rem 0.6rem; border-radius: 5px; font-size: 0.78rem;">不改 lendSupply/borrowSupply</span>
      <span style="background: #2a2f3a; color: #94a3b8; padding: 0.2rem 0.6rem; border-radius: 5px; font-size: 0.78rem;">不算利息</span>
      <span style="background: #2a2f3a; color: #94a3b8; padding: 0.2rem 0.6rem; border-radius: 5px; font-size: 0.78rem;">不收手续费</span>
    </div>
    <div style="color: #64748b; font-size: 0.8rem; margin-top: 0.5rem;">唯一副作用：写入 settleAmountLend / settleAmountBorrow + 状态切换 + 事件</div>
  </div>
  <div style="margin-top: 1rem; background: #2a1f1f; border: 1px solid #5a2d2d; border-radius: 10px; padding: 0.9rem 1.1rem;">
    <div style="font-size: 0.85rem; font-weight: 700; color: #fca5a5; margin-bottom: 0.5rem;">边界 / 坑</div>
    <ul style="color: #cbd5e1; font-size: 0.82rem; margin: 0; padding-left: 1.2rem; line-height: 1.7;">
      <li>预言机价格无合理性校验 — 为 0 或过期会 revert / 算错</li>
      <li>validCall 意味着时间到了也不会自动触发 — 多签不调，池子永远卡 MATCH</li>
      <li>martgageRate 按“抵押率”解释（2e8 = 200%），代码里是除以它，但注释写成 LTV，容易算反</li>
    </ul>
  </div>
</div>

