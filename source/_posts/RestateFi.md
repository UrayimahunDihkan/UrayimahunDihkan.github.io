---
title: RestateFi (RWAT)
date: 2026-12-19 17:25:48
tags:
---



**1.Business Flow**


<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif; background: #1a1d23; padding: 2rem 1.5rem; border-radius: 12px; max-width: 520px; margin: 1rem auto; overflow-x: auto;">
  <div style="display: flex; flex-direction: column; align-items: center; gap: 0.4rem; color: #e2e8f0; font-size: 0.92rem;">
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">Property Owner</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">房产所有者</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #94a3b8; font-size: 0.78rem; margin-bottom: 0.1rem;">委托出售</div>
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
    </div>
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">Broker</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">房产经纪人</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #94a3b8; font-size: 0.78rem; margin-bottom: 0.1rem;">提交房产信息</div>
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
    </div>
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.9rem 1.6rem; text-align: center; min-width: 220px;">
      <div style="font-weight: 700; color: #f1f5f9; margin-bottom: 0.5rem;">RestateFi</div>
      <div style="display: flex; flex-direction: column; gap: 0.25rem; font-size: 0.8rem; color: #94a3b8;">
        <div><span style="color: #93c5fd;">Admin</span> 平台管理员</div>
        <div><span style="color: #6ee7b7;">Compliance</span> 合规审核</div>
        <div><span style="color: #fcd34d;">Marketplace</span> 市场</div>
      </div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #94a3b8; font-size: 0.78rem; margin-bottom: 0.1rem;">上架投资项目</div>
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
    </div>
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">Investor</div>
      <div style="font-size: 0.8rem; color: #94a3b8;">投资者</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #94a3b8; font-size: 0.78rem; margin-bottom: 0.1rem;">购买 Token 份额</div>
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
    </div>
    <div style="background: #1f2d3b; border: 1px solid #2d5a7a; border-radius: 10px; padding: 0.7rem 1.4rem; text-align: center; min-width: 200px;">
      <div style="font-weight: 700; color: #f1f5f9;">获得投资权益</div>
    </div>
    <div style="text-align: center; line-height: 1.4;">
      <div style="color: #64748b; font-size: 1.2rem;">▼</div>
      <div style="color: #94a3b8; font-size: 0.78rem;">租金分红 / 出售份额</div>
    </div>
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



**5. Profit: Renting && Capital Appreciation**

Renting:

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
