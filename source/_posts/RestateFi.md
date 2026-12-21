---
title: RestateFi (RWAT)
date: 2026-12-19 17:25:48
tags:
---



**1.Business Flow**

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 1.8rem 1.5rem; border-radius: 12px; max-width: 720px; margin: 1rem auto; overflow-x: auto; color: #e2e8f0; font-size: 0.88rem;">
  <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.9rem 1.1rem;">
    <div style="font-size: 0.8rem; font-weight: 700; color: #93c5fd; margin-bottom: 0.6rem;">1. 资产端</div>
    <div style="display: flex; align-items: center; justify-content: center; gap: 0.6rem; flex-wrap: wrap;">
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">Property Owner</div><div style="font-size: 0.75rem; color: #94a3b8;">房产所有者</div></div>
      <span style="color: #64748b;">→</span>
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">Broker</div><div style="font-size: 0.75rem; color: #94a3b8;">房产经纪人</div></div>
      <span style="color: #64748b;">→</span>
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">Compliance</div><div style="font-size: 0.75rem; color: #94a3b8;">合规审核</div></div>
    </div>
  </div>
  <div style="text-align: center; color: #64748b; font-size: 1.1rem; line-height: 1.2;">▼</div>
  <div style="background: #2a1f3d; border: 1px solid #4c3575; border-radius: 10px; padding: 0.9rem 1.1rem;">
    <div style="font-size: 0.8rem; font-weight: 700; color: #c4b5fd; margin-bottom: 0.6rem;">2. 资产代币化</div>
    <div style="display: flex; align-items: center; justify-content: center; gap: 0.6rem; flex-wrap: wrap;">
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">PropertyRegistry</div><div style="font-size: 0.75rem; color: #94a3b8;">房产登记</div></div>
      <span style="color: #64748b;">→</span>
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">PropertyNFT</div><div style="font-size: 0.75rem; color: #94a3b8;">ERC-721</div></div>
      <span style="color: #64748b;">→</span>
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">FractionalOwnership</div><div style="font-size: 0.75rem; color: #94a3b8;">ERC-20 份额</div></div>
    </div>
  </div>
  <div style="text-align: center; color: #64748b; font-size: 1.1rem; line-height: 1.2;">▼</div>
  <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.9rem 1.1rem;">
    <div style="font-size: 0.8rem; font-weight: 700; color: #6ee7b7; margin-bottom: 0.6rem;">3. 投资市场</div>
    <div style="text-align: center;">
      <div style="font-weight: 600; color: #f1f5f9;">Marketplace</div>
      <div style="font-size: 0.75rem; color: #94a3b8;">房产展示、份额交易</div>
    </div>
  </div>
  <div style="text-align: center; color: #64748b; font-size: 1.1rem; line-height: 1.2;">▼</div>
  <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.9rem 1.1rem;">
    <div style="font-size: 0.8rem; font-weight: 700; color: #93c5fd; margin-bottom: 0.6rem;">4. 投资者</div>
    <div style="display: flex; align-items: center; justify-content: center; gap: 0.6rem; flex-wrap: wrap;">
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">Wallet</div><div style="font-size: 0.75rem; color: #94a3b8;">连接钱包</div></div>
      <span style="color: #64748b;">→</span>
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">KYC</div><div style="font-size: 0.75rem; color: #94a3b8;">身份核验</div></div>
      <span style="color: #64748b;">→</span>
      <div style="text-align: center;"><div style="font-weight: 600; color: #f1f5f9;">Investment</div><div style="font-size: 0.75rem; color: #94a3b8;">购买份额</div></div>
    </div>
  </div>
  <div style="display: flex; align-items: flex-start; justify-content: center; gap: 0.6rem; margin-top: 0.5rem;">
    <div style="text-align: center;">
      <div style="color: #64748b; font-size: 1rem;">▼</div>
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 8px; padding: 0.5rem 0.8rem; text-align: center;">
        <div style="font-family: 'SF Mono',monospace; font-size: 0.72rem; font-weight: 700; color: #6ee7b7;">RentalDistribution</div>
        <div style="font-size: 0.7rem; color: #94a3b8;">租金分红</div>
      </div>
    </div>
    <div style="text-align: center;">
      <div style="color: #64748b; font-size: 1rem;">▼</div>
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 8px; padding: 0.5rem 0.8rem; text-align: center;">
        <div style="font-family: 'SF Mono',monospace; font-size: 0.72rem; font-weight: 700; color: #fcd34d;">PropertyStaking</div>
        <div style="font-size: 0.7rem; color: #94a3b8;">质押奖励</div>
      </div>
    </div>
    <div style="text-align: center;">
      <div style="color: #64748b; font-size: 1rem;">▼</div>
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 8px; padding: 0.5rem 0.8rem; text-align: center;">
        <div style="font-family: 'SF Mono',monospace; font-size: 0.72rem; font-weight: 700; color: #c4b5fd;">Governance</div>
        <div style="font-size: 0.7rem; color: #94a3b8;">治理投票</div>
      </div>
    </div>
  </div>
  <div style="text-align: center; color: #64748b; font-size: 1rem; line-height: 1.2; margin-top: 0.3rem;">▼</div>
  <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.1rem; text-align: center;">
    <div style="font-weight: 700; color: #f1f5f9;">Portfolio</div>
    <div style="font-size: 0.75rem; color: #94a3b8;">投资组合</div>
  </div>
  <div style="text-align: center; color: #64748b; font-size: 1rem; line-height: 1.2;">▼</div>
  <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.1rem; text-align: center;">
    <div style="font-weight: 700; color: #f1f5f9;">Secondary Market</div>
    <div style="font-size: 0.75rem; color: #94a3b8;">二级市场出售</div>
  </div>
  <div style="text-align: center; color: #64748b; font-size: 1rem; line-height: 1.2;">▼</div>
  <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.7rem 1.1rem; text-align: center;">
    <div style="font-weight: 700; color: #6ee7b7;">投资退出</div>
  </div>
</div>




**2.Compliance** (back end)

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 1.6rem 1.5rem; border-radius: 12px; max-width: 560px; margin: 1rem auto; overflow-x: auto;">
  <div style="display: flex; align-items: center; justify-content: center; gap: 0.8rem; color: #e2e8f0; font-size: 0.9rem; flex-wrap: wrap;">
    <div style="background: #2a2f1f; border: 1px solid #6b7a2d; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; white-space: nowrap;">
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #fcd34d; font-size: 0.88rem;">PENDING_APPROVAL</div>
      <div style="font-size: 0.78rem; color: #94a3b8; margin-top: 0.1rem;">待审核</div>
    </div>
    <div style="display: flex; flex-direction: column; align-items: center; gap: 0.1rem;">
      <div style="color: #64748b; font-size: 1.3rem; line-height: 1;">→</div>
      <div style="color: #94a3b8; font-size: 0.72rem; white-space: nowrap;">审核通过</div>
    </div>
    <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; white-space: nowrap;">
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #6ee7b7; font-size: 0.88rem;">LISTED</div>
      <div style="font-size: 0.78rem; color: #94a3b8; margin-top: 0.1rem;">已上架</div>
    </div>
  </div>
</div>



**3.KYC for investors**

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 2rem 1.5rem; border-radius: 12px; max-width: 560px; margin: 1rem auto; overflow-x: auto;">
  <div style="display: flex; flex-direction: column; align-items: center; color: #e2e8f0; font-size: 0.92rem;">
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 180px;">
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #93c5fd; font-size: 0.88rem;">NOT_STARTED</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">未认证</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
      <div style="color: #94a3b8; font-size: 0.78rem;">提交身份资料</div>
    </div>
    <div style="background: #2a2f1f; border: 1px solid #6b7a2d; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 180px;">
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #fcd34d; font-size: 0.88rem;">PENDING</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">审核中</div>
    </div>
    <div style="display: flex; align-items: flex-start; justify-content: center; gap: 3rem; margin-top: 0.4rem;">
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; min-width: 150px; margin-top: 0.2rem;">
          <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #6ee7b7; font-size: 0.88rem;">APPROVED</div>
          <div style="font-size: 0.8rem; color: #94a3b8;">审核通过</div>
        </div>
        <div style="color: #64748b; font-size: 1.2rem; margin-top: 0.3rem;">▼</div>
        <div style="color: #6ee7b7; font-size: 0.82rem; font-weight: 600;">允许投资</div>
      </div>
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #2e1f1f; border: 1px solid #6a2d2d; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; min-width: 150px; margin-top: 0.2rem;">
          <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #fca5a5; font-size: 0.88rem;">REJECTED</div>
          <div style="font-size: 0.8rem; color: #94a3b8;">审核拒绝</div>
        </div>
        <div style="color: #64748b; font-size: 1.2rem; margin-top: 0.3rem;">▼</div>
        <div style="color: #fca5a5; font-size: 0.82rem; font-weight: 600;">不允许投资</div>
      </div>
    </div>
  </div>
</div>



**4.Tech-implements **

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 2rem 1.5rem; border-radius: 12px; max-width: 600px; margin: 1rem auto; overflow-x: auto;">
  <div style="display: flex; flex-direction: column; align-items: center; color: #e2e8f0; font-size: 0.9rem;">
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">A real esset</div>
    </div>
    <div style="color: #64748b; font-size: 1.2rem;">▼</div>
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">PropertyRegistry</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">房产信息登记</div>
    </div>
    <div style="color: #64748b; font-size: 1.2rem;">▼</div>
    <div style="background: #2a1f3d; border: 1px solid #4c3575; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 200px;">
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #c4b5fd;">ERC-721 NFT</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">房产数字凭证</div>
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-size: 0.78rem; color: #a78bfa; margin-top: 0.2rem;">#001</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
      <div style="color: #94a3b8; font-size: 0.78rem;">关联投资份额</div>
    </div>
    <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 200px;">
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #6ee7b7;">ERC-20 Token</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">总量 10000</div>
    </div>
    <div style="display: flex; align-items: flex-start; justify-content: center; gap: 1.2rem; margin-top: 0.6rem; flex-wrap: wrap;">
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.6rem 1rem; min-width: 100px;">
          <div style="font-weight: 700; color: #f1f5f9;">钱包 A</div>
          <div style="font-family: 'SF Mono',monospace; font-size: 0.8rem; color: #93c5fd;">100 份</div>
          <div style="font-size: 0.75rem; color: #64748b;">1%</div>
        </div>
      </div>
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.6rem 1rem; min-width: 100px;">
          <div style="font-weight: 700; color: #f1f5f9;">钱包 B</div>
          <div style="font-family: 'SF Mono',monospace; font-size: 0.8rem; color: #93c5fd;">200 份</div>
          <div style="font-size: 0.75rem; color: #64748b;">2%</div>
        </div>
      </div>
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.6rem 1rem; min-width: 100px;">
          <div style="font-weight: 700; color: #f1f5f9;">钱包 C</div>
          <div style="font-family: 'SF Mono',monospace; font-size: 0.8rem; color: #93c5fd;">700 份</div>
          <div style="font-size: 0.75rem; color: #64748b;">7%</div>
        </div>
      </div>
    </div>
  </div>
</div>


**5. How do investors actually make money**

​	5.1.Rental Income

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 2rem 1.5rem; border-radius: 12px; max-width: 620px; margin: 1rem auto; overflow-x: auto;">
  <div style="display: flex; flex-direction: column; align-items: center; color: #e2e8f0; font-size: 0.9rem;">
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">租客 Tenant</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
      <div style="color: #94a3b8; font-size: 0.78rem;">缴纳租金</div>
    </div>
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">房产管理机构</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
      <div style="color: #94a3b8; font-size: 0.78rem;">扣除相关费用和税费</div>
    </div>
    <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.7rem 1.6rem; text-align: center; min-width: 200px;">
      <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #6ee7b7;">RentalDistribution</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">分红智能合约</div>
    </div>
    <div style="display: flex; align-items: flex-start; justify-content: center; gap: 1.2rem; margin-top: 0.6rem; flex-wrap: wrap;">
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.6rem 1rem; min-width: 100px;">
          <div style="font-weight: 700; color: #f1f5f9;">投资人 A</div>
          <div style="font-size: 0.78rem; color: #93c5fd;">持有 1%</div>
        </div>
      </div>
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.6rem 1rem; min-width: 100px;">
          <div style="font-weight: 700; color: #f1f5f9;">投资人 B</div>
          <div style="font-size: 0.78rem; color: #93c5fd;">持有 5%</div>
        </div>
      </div>
      <div style="text-align: center;">
        <div style="color: #64748b; font-size: 1.2rem;">▼</div>
        <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.6rem 1rem; min-width: 100px;">
          <div style="font-weight: 700; color: #f1f5f9;">投资人 C</div>
          <div style="font-size: 0.78rem; color: #93c5fd;">持有 10%</div>
        </div>
      </div>
    </div>
  </div>
</div>
​	5.2.Capital Appreciation (**Capital Gain**)

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 2rem 1.5rem; border-radius: 12px; max-width: 640px; margin: 1rem auto; overflow-x: auto; color: #e2e8f0; font-size: 0.9rem;">
  <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.9rem 1.2rem; margin-bottom: 0.8rem;">
    <div style="font-size: 0.78rem; color: #93c5fd; font-weight: 700; margin-bottom: 0.5rem; letter-spacing: 0.5px;">买入时</div>
    <div style="display: flex; flex-direction: column; gap: 0.3rem; font-size: 0.85rem;">
      <div style="display: flex; justify-content: space-between;">
        <span style="color: #94a3b8;">房产价值</span>
        <span style="font-family: 'SF Mono',monospace; color: #f1f5f9;">$2,850,000</span>
      </div>
      <div style="display: flex; justify-content: space-between;">
        <span style="color: #94a3b8;">单个 Token 价格</span>
        <span style="font-family: 'SF Mono',monospace; color: #f1f5f9;">$285</span>
      </div>
      <div style="display: flex; justify-content: space-between;">
        <span style="color: #94a3b8;">持有数量</span>
        <span style="font-family: 'SF Mono',monospace; color: #f1f5f9;">100 Token</span>
      </div>
    </div>
  </div>
  <div style="text-align: center; line-height: 1.4; margin-bottom: 0.8rem;">
    <div style="color: #64748b; font-size: 1.2rem;">▼</div>
    <div style="color: #94a3b8; font-size: 0.78rem;">一年后</div>
  </div>
  <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.9rem 1.2rem; margin-bottom: 0.8rem;">
    <div style="font-size: 0.78rem; color: #6ee7b7; font-weight: 700; margin-bottom: 0.5rem; letter-spacing: 0.5px;">卖出时</div>
    <div style="display: flex; flex-direction: column; gap: 0.3rem; font-size: 0.85rem;">
      <div style="display: flex; justify-content: space-between;">
        <span style="color: #94a3b8;">房产价值</span>
        <span style="font-family: 'SF Mono',monospace; color: #f1f5f9;">$3,135,000</span>
      </div>
      <div style="display: flex; justify-content: space-between;">
        <span style="color: #94a3b8;">单个 Token 价格</span>
        <span style="font-family: 'SF Mono',monospace; color: #f1f5f9;">$313.5</span>
      </div>
    </div>
  </div>
  <div style="background: #2a2a1f; border: 1px solid #7a7a2d; border-radius: 10px; padding: 0.9rem 1.2rem;">
    <div style="font-size: 0.78rem; color: #fcd34d; font-weight: 700; margin-bottom: 0.5rem; letter-spacing: 0.5px;">收益计算</div>
    <div style="display: flex; flex-direction: column; gap: 0.35rem; font-size: 0.85rem;">
      <div style="display: flex; justify-content: space-between;">
        <span style="color: #94a3b8;">买入成本</span>
        <span style="font-family: 'SF Mono',monospace; color: #cbd5e1;">$28,500</span>
      </div>
      <div style="display: flex; justify-content: space-between;">
        <span style="color: #94a3b8;">卖出收入</span>
        <span style="font-family: 'SF Mono',monospace; color: #cbd5e1;">$31,350</span>
      </div>
      <div style="display: flex; justify-content: space-between; border-top: 1px solid #4d4d2d; padding-top: 0.45rem; margin-top: 0.2rem;">
        <span style="color: #fcd34d; font-weight: 700;">差价收益</span>
        <span style="font-family: 'SF Mono',monospace; color: #fcd34d; font-weight: 700;">+$2,850</span>
      </div>
    </div>
  </div>
</div>



**6.How platform make money**

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 1.5rem; border-radius: 12px; max-width: 860px; margin: 1rem auto; overflow-x: auto;">
  <table style="width: 100%; border-collapse: collapse; font-size: 0.9rem; color: #e2e8f0; min-width: 600px;">
    <thead>
      <tr style="border-bottom: 2px solid #475569;">
        <th style="text-align: left; padding: 0.7rem 2.4rem 0.7rem 0.6rem; color: #f1f5f9; font-weight: 700; white-space: nowrap;">盈利方式</th>
        <th style="text-align: left; padding: 0.7rem 2.4rem 0.7rem 0.6rem; color: #f1f5f9; font-weight: 700; white-space: nowrap;">English</th>
        <th style="text-align: left; padding: 0.7rem 0.6rem; color: #f1f5f9; font-weight: 700; white-space: nowrap;">举例</th>
      </tr>
    </thead>
    <tbody>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">资产上架费</td>
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #93c5fd; white-space: nowrap;">Listing Fee</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">房产方申请上架时支付费用</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">代币发行服务费</td>
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #93c5fd; white-space: nowrap;">Tokenization Fee</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">帮助房产方发行代币</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">交易手续费</td>
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #6ee7b7; white-space: nowrap;">Trading Fee</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">每笔买卖收取 0.5%</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">资产管理费</td>
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #6ee7b7; white-space: nowrap;">Management Fee</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">每年收取管理资产的 1%</td>
      </tr>
      <tr style="border-bottom: 1px solid #334155;">
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">租金管理费</td>
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #6ee7b7; white-space: nowrap;">Rental Management Fee</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">收取租金收入的 5%</td>
      </tr>
      <tr>
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; color: #cbd5e1; white-space: nowrap;">提现服务费</td>
        <td style="padding: 0.65rem 2.4rem 0.65rem 0.6rem; font-family: 'SF Mono','Fira Code',monospace; color: #fcd34d; white-space: nowrap;">Withdrawal Fee</td>
        <td style="padding: 0.65rem 0.6rem; color: #cbd5e1;">用户提现时收取服务费</td>
      </tr>
    </tbody>
  </table>
</div>




Tech logic:

<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 1.8rem 1.5rem; border-radius: 12px; max-width: 760px; margin: 1rem auto; overflow-x: auto; color: #e2e8f0; font-size: 0.88rem;">
  <div style="background: #2a1f3d; border: 1px solid #4c3575; border-radius: 10px; padding: 0.9rem 1.2rem; text-align: center;">
    <div style="font-weight: 700; color: #c4b5fd; font-size: 0.95rem;">PropertyNFT 合约</div>
    <div style="font-size: 0.78rem; color: #94a3b8; margin-top: 0.15rem;">ERC-721 标准 · 地址 0xAAA</div>
  </div>
  <div style="display: flex; justify-content: space-around; align-items: flex-start; margin-top: 0.4rem;">
    <div style="flex: 1; text-align: center; color: #64748b; font-size: 1rem;">▼</div>
    <div style="flex: 1; text-align: center; color: #64748b; font-size: 1rem;">▼</div>
    <div style="flex: 1; text-align: center; color: #64748b; font-size: 1rem;">▼</div>
  </div>
  <div style="display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; margin-top: 0.2rem;">
    <div style="flex: 1 1 180px; min-width: 170px;">
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 0.9rem; text-align: center;">
        <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #93c5fd;">NFT #1</div>
        <div style="font-size: 0.78rem; color: #94a3b8;">迪拜公寓</div>
      </div>
      <div style="text-align: center; color: #64748b; font-size: 0.95rem; line-height: 1.2;">▼</div>
      <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.65rem 0.9rem; text-align: center;">
        <div style="font-weight: 700; color: #6ee7b7; font-size: 0.82rem;">ERC-20 合约</div>
        <div style="font-family: 'SF Mono',monospace; font-size: 0.72rem; color: #94a3b8;">0x111</div>
      </div>
      <div style="text-align: center; color: #64748b; font-size: 0.95rem; line-height: 1.2;">▼</div>
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.65rem 0.9rem; text-align: center;">
        <div style="font-family: 'SF Mono',monospace; font-weight: 700; color: #fcd34d;">DUBAI Token</div>
        <div style="font-size: 0.75rem; color: #94a3b8;">10000 份</div>
      </div>
    </div>
    <div style="flex: 1 1 180px; min-width: 170px;">
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 0.9rem; text-align: center;">
        <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #93c5fd;">NFT #2</div>
        <div style="font-size: 0.78rem; color: #94a3b8;">东京公寓</div>
      </div>
      <div style="text-align: center; color: #64748b; font-size: 0.95rem; line-height: 1.2;">▼</div>
      <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.65rem 0.9rem; text-align: center;">
        <div style="font-weight: 700; color: #6ee7b7; font-size: 0.82rem;">ERC-20 合约</div>
        <div style="font-family: 'SF Mono',monospace; font-size: 0.72rem; color: #94a3b8;">0x222</div>
      </div>
      <div style="text-align: center; color: #64748b; font-size: 0.95rem; line-height: 1.2;">▼</div>
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.65rem 0.9rem; text-align: center;">
        <div style="font-family: 'SF Mono',monospace; font-weight: 700; color: #fcd34d;">TOKYO Token</div>
        <div style="font-size: 0.75rem; color: #94a3b8;">10000 份</div>
      </div>
    </div>
    <div style="flex: 1 1 180px; min-width: 170px;">
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 0.9rem; text-align: center;">
        <div style="font-family: 'SF Mono','Fira Code',monospace; font-weight: 700; color: #93c5fd;">NFT #3</div>
        <div style="font-size: 0.78rem; color: #94a3b8;">纽约别墅</div>
      </div>
      <div style="text-align: center; color: #64748b; font-size: 0.95rem; line-height: 1.2;">▼</div>
      <div style="background: #1a2e2a; border: 1px solid #2d6a5a; border-radius: 10px; padding: 0.65rem 0.9rem; text-align: center;">
        <div style="font-weight: 700; color: #6ee7b7; font-size: 0.82rem;">ERC-20 合约</div>
        <div style="font-family: 'SF Mono',monospace; font-size: 0.72rem; color: #94a3b8;">0x333</div>
      </div>
      <div style="text-align: center; color: #64748b; font-size: 0.95rem; line-height: 1.2;">▼</div>
      <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.65rem 0.9rem; text-align: center;">
        <div style="font-family: 'SF Mono',monospace; font-weight: 700; color: #fcd34d;">NYC Token</div>
        <div style="font-size: 0.75rem; color: #94a3b8;">10000 份</div>
      </div>
    </div>
  </div>
</div>
