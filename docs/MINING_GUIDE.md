# CityCoins Mining Guide

A comprehensive guide for mining CityCoins (MIA, NYC) on the Stacks blockchain.

## Table of Contents

1. [Introduction](#introduction)
2. [How Mining Works](#how-mining-works)
3. [Mining Setup](#mining-setup)
4. [Mining Strategies](#mining-strategies)
5. [Claiming Rewards](#claiming-rewards)
6. [Stacking CityCoins](#stacking-citycoins)
7. [FAQ](#faq)

## Introduction

CityCoins are community-driven tokens that generate STX rewards for cities. When you mine CityCoins:

- You commit STX to participate in mining
- 30% goes to the city's wallet
- 70% goes to stackers (CityCoins holders who stack)
- You receive CityCoins based on your proportional commitment

## How Mining Works

### Mining Mechanism

```
Block N:
├── Miner A commits 100 STX (20% of total)
├── Miner B commits 200 STX (40% of total)
└── Miner C commits 200 STX (40% of total)

Winner Selection: VRF-based random selection
                  weighted by commit amounts

If Miner B wins:
└── Receives: Block reward (decreasing over time)
```

### Reward Schedule

| Block Range | MIA Reward | NYC Reward |
|-------------|------------|------------|
| 0-10,000 | 250,000 | 250,000 |
| 10,001-200,000 | 100,000 | 100,000 |
| 200,001-500,000 | 50,000 | 50,000 |
| 500,001+ | 25,000 | 25,000 |

## Mining Setup

### Prerequisites

1. STX tokens in a Stacks wallet
2. Access to a Stacks wallet (Leather, Xverse)
3. Understanding of mining risks

### Contract Addresses

```typescript
const CITYCOIN_CONTRACTS = {
  miamicoin: {
    core: 'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.miamicoin-core-v2',
    token: 'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.miamicoin-token-v2'
  },
  newyorkcitycoin: {
    core: 'SPSCWDV3RKV5ZRN1FQD84YE1NQFEDJ9R1F4DYQ11.newyorkcitycoin-core-v2',
    token: 'SPSCWDV3RKV5ZRN1FQD84YE1NQFEDJ9R1F4DYQ11.newyorkcitycoin-token-v2'
  }
};
```

### Mining with @stacks/connect

```typescript
import { openContractCall } from '@stacks/connect';
import { uintCV, PostConditionMode, makeStandardSTXPostCondition, FungibleConditionCode } from '@stacks/transactions';

interface MineParams {
  cityToken: 'mia' | 'nyc';
  amountMicroSTX: number;
  senderAddress: string;
}

const contracts = {
  mia: 'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.miamicoin-core-v2',
  nyc: 'SPSCWDV3RKV5ZRN1FQD84YE1NQFEDJ9R1F4DYQ11.newyorkcitycoin-core-v2'
};

async function mine(params: MineParams) {
  const [contractAddress, contractName] = contracts[params.cityToken].split('.');

  // Create post-condition to limit STX spent
  const postConditions = [
    makeStandardSTXPostCondition(
      params.senderAddress,
      FungibleConditionCode.Equal,
      params.amountMicroSTX
    )
  ];

  openContractCall({
    network: 'mainnet',
    contractAddress,
    contractName,
    functionName: 'mine',
    functionArgs: [uintCV(params.amountMicroSTX)],
    postConditionMode: PostConditionMode.Deny,
    postConditions,
    onFinish: (data) => {
      console.log('Mining TX:', data.txId);
      // Mining commit submitted!
    },
    onCancel: () => {
      console.log('Mining cancelled');
    }
  });
}

// Example: Mine with 10 STX
mine({
  cityToken: 'mia',
  amountMicroSTX: 10_000_000, // 10 STX
  senderAddress: 'SP...'
});
```

### Mine Multiple Blocks

```typescript
async function mineMany(params: {
  cityToken: 'mia' | 'nyc';
  amounts: number[]; // Array of amounts per block
  senderAddress: string;
}) {
  const [contractAddress, contractName] = contracts[params.cityToken].split('.');
  const totalAmount = params.amounts.reduce((a, b) => a + b, 0);

  openContractCall({
    network: 'mainnet',
    contractAddress,
    contractName,
    functionName: 'mine-many',
    functionArgs: [
      listCV(params.amounts.map(a => uintCV(a)))
    ],
    postConditions: [
      makeStandardSTXPostCondition(
        params.senderAddress,
        FungibleConditionCode.Equal,
        totalAmount
      )
    ],
    onFinish: (data) => {
      console.log('Mine-many TX:', data.txId);
    }
  });
}

// Mine for 5 consecutive blocks
mineMany({
  cityToken: 'mia',
  amounts: [5_000_000, 5_000_000, 5_000_000, 5_000_000, 5_000_000],
  senderAddress: 'SP...'
});
```

## Mining Strategies

### 1. Consistent Mining

Mine the same amount every block for statistical consistency:

```typescript
// Daily mining budget: 100 STX
// Blocks per day: ~144
// Per block: ~0.69 STX

const dailyBudget = 100_000_000; // 100 STX in microSTX
const blocksPerDay = 144;
const perBlock = Math.floor(dailyBudget / blocksPerDay);

// Set up recurring mining
async function consistentMine() {
  await mine({
    cityToken: 'mia',
    amountMicroSTX: perBlock,
    senderAddress: 'SP...'
  });
}
```

### 2. Strategic Timing

Monitor mempool and mine when competition is low:

```typescript
async function getBlockMiningActivity(blockHeight: number): Promise<number> {
  const response = await fetch(
    `https://api.mainnet.hiro.so/extended/v1/block/by_height/${blockHeight}`
  );
  const block = await response.json();
  
  // Count mining commits in block
  const miningTxs = block.txs.filter((tx: any) => 
    tx.contract_call?.function_name === 'mine' ||
    tx.contract_call?.function_name === 'mine-many'
  );
  
  return miningTxs.length;
}

// Mine more when competition is low
async function strategicMine(baseAmount: number) {
  const currentHeight = await getCurrentBlockHeight();
  const recentActivity = await getBlockMiningActivity(currentHeight - 1);
  
  let amount = baseAmount;
  if (recentActivity < 5) {
    amount = baseAmount * 2; // Double down when low competition
  }
  
  await mine({
    cityToken: 'mia',
    amountMicroSTX: amount,
    senderAddress: 'SP...'
  });
}
```

### 3. Portfolio Distribution

Split mining across multiple CityCoins:

```typescript
async function diversifiedMining(totalBudget: number) {
  const miaAllocation = Math.floor(totalBudget * 0.6); // 60% MIA
  const nycAllocation = Math.floor(totalBudget * 0.4); // 40% NYC
  
  // Mine MIA
  await mine({
    cityToken: 'mia',
    amountMicroSTX: miaAllocation,
    senderAddress: 'SP...'
  });
  
  // Mine NYC
  await mine({
    cityToken: 'nyc',
    amountMicroSTX: nycAllocation,
    senderAddress: 'SP...'
  });
}
```

## Claiming Rewards

### Check Mining Status

```typescript
import { callReadOnlyFunction, cvToValue, standardPrincipalCV, uintCV } from '@stacks/transactions';

async function getMiningStatus(
  cityToken: 'mia' | 'nyc',
  address: string,
  blockHeight: number
): Promise<{
  participated: boolean;
  won: boolean;
  claimable: boolean;
}> {
  const [contractAddress, contractName] = contracts[cityToken].split('.');
  
  const result = await callReadOnlyFunction({
    contractAddress,
    contractName,
    functionName: 'get-miner-at-block',
    functionArgs: [uintCV(blockHeight), standardPrincipalCV(address)],
    network: new StacksMainnet(),
    senderAddress: address
  });

  const data = cvToValue(result);
  return {
    participated: data !== null,
    won: data?.winner === true,
    claimable: data?.claimed === false && data?.winner === true
  };
}
```

### Claim Mining Rewards

```typescript
async function claimMiningReward(
  cityToken: 'mia' | 'nyc',
  blockHeight: number
) {
  const [contractAddress, contractName] = contracts[cityToken].split('.');

  openContractCall({
    network: 'mainnet',
    contractAddress,
    contractName,
    functionName: 'claim-mining-reward',
    functionArgs: [uintCV(blockHeight)],
    onFinish: (data) => {
      console.log('Claim TX:', data.txId);
    }
  });
}

// Batch claim multiple blocks
async function claimManyBlocks(
  cityToken: 'mia' | 'nyc',
  blockHeights: number[]
) {
  const [contractAddress, contractName] = contracts[cityToken].split('.');

  openContractCall({
    network: 'mainnet',
    contractAddress,
    contractName,
    functionName: 'claim-mining-reward-many',
    functionArgs: [listCV(blockHeights.map(h => uintCV(h)))],
    onFinish: (data) => {
      console.log('Batch claim TX:', data.txId);
    }
  });
}
```

## Stacking CityCoins

Earn STX rewards by stacking your CityCoins:

### Stack CityCoins

```typescript
async function stackCityCoins(
  cityToken: 'mia' | 'nyc',
  amount: number,
  cycles: number
) {
  const [contractAddress, contractName] = contracts[cityToken].split('.');

  openContractCall({
    network: 'mainnet',
    contractAddress,
    contractName,
    functionName: 'stack-tokens',
    functionArgs: [uintCV(amount), uintCV(cycles)],
    onFinish: (data) => {
      console.log('Stack TX:', data.txId);
    }
  });
}

// Stack 100,000 MIA for 5 cycles
stackCityCoins('mia', 100_000_000_000, 5);
```

### Claim Stacking Rewards

```typescript
async function claimStackingReward(
  cityToken: 'mia' | 'nyc',
  targetCycle: number
) {
  const [contractAddress, contractName] = contracts[cityToken].split('.');

  openContractCall({
    network: 'mainnet',
    contractAddress,
    contractName,
    functionName: 'claim-stacking-reward',
    functionArgs: [uintCV(targetCycle)],
    onFinish: (data) => {
      console.log('Stacking reward claim TX:', data.txId);
    }
  });
}
```

## FAQ

### What are my chances of winning?

Your probability = Your commit / Total commits for that block

Example: If you commit 10 STX and total commits are 100 STX, you have a 10% chance.

### How long until I can claim rewards?

Mining rewards can be claimed after the block matures (~100 blocks, approximately 16 hours).

### Is mining profitable?

Profitability depends on:
- Your mining commit amount
- Competition from other miners
- Current citycoin price
- STX price
- Your time horizon

### What happens to unclaimed rewards?

Unclaimed rewards remain claimable indefinitely. There's no deadline to claim.

### Can I mine and stack simultaneously?

Yes! Mining and stacking are independent. You can:
- Mine to earn new CityCoins
- Stack existing CityCoins to earn STX

## Additional Resources

- [CityCoins Documentation](https://docs.citycoins.co/)
- [Mining Calculator](https://mining.citycoins.co/)
- [CityCoins Discord](https://discord.gg/citycoins)

---

*This guide is maintained by the community. Contributions welcome!*
