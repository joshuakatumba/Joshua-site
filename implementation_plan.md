# Enterprise Supply Chain DApp: Implementation Proposal

This proposal outlines the implementation plan for the core application workflow and the integration of the enterprise features we identified (specifically focusing on **IoT & Oracle Integration** and **DeFi Trade Finance**). 

## User Review Required

> [!IMPORTANT]
> Please review the architecture and flow diagrams below. Once you approve this high-level structure, we can proceed to execute the code implementation (e.g., writing the Oracle contracts, DeFi lending integrations, and Next.js UI updates).

## Open Questions

1. **DeFi Protocol**: For the Trade Finance pool, would you prefer we integrate with an existing protocol like Aave/Compound, or build a custom isolated lending pool specifically for these escrow-backed NFTs?
2. **Oracle Network**: Should we use Chainlink Functions for the IoT data feeds, or a customized push-oracle system?
3. **AppChain/Network**: Is the primary deployment target Ethereum Mainnet, a Layer 2 (like Base or Arbitrum), or an Initia/Custom AppChain?

---

## 1. Core System Workflow (Phase 1)

This flow diagram illustrates the existing lifecycle of a Lot and the financial Trade Escrow between a Producer (Seller) and a Retailer (Buyer).

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    actor Producer (Seller)
    actor Retailer (Buyer)
    participant ActorRegistry
    participant LotRegistry
    participant TradeEscrow
    participant ERC20 Token

    Admin->>ActorRegistry: registerActor(Producer, metadata)
    Admin->>ActorRegistry: registerActor(Retailer, metadata)
    
    Note over Producer (Seller),LotRegistry: 1. Physical Good Creation
    Producer (Seller)->>LotRegistry: createLot(metadataHash, location)
    LotRegistry-->>Producer (Seller): returns lotId (State: CREATED)
    Producer (Seller)->>LotRegistry: listLot(lotId)
    
    Note over Producer (Seller),TradeEscrow: 2. Trade Agreement & Escrow Funding
    Retailer (Buyer)->>TradeEscrow: createTrade(lotId, amount, deadlines)
    Retailer (Buyer)->>ERC20 Token: approve(TradeEscrow, amount)
    Retailer (Buyer)->>TradeEscrow: fundEscrow(tradeId)
    TradeEscrow-->>TradeEscrow: Lock ERC20 Tokens (State: FUNDED)
    
    Note over Producer (Seller),LotRegistry: 3. Logistics & Custody Transfer
    Producer (Seller)->>LotRegistry: transferCustody(lotId, Retailer)
    Producer (Seller)->>TradeEscrow: markShipped(tradeId)
    
    Retailer (Buyer)->>LotRegistry: markReceived(lotId)
    Retailer (Buyer)->>TradeEscrow: confirmReceipt(tradeId)
    
    Note over Retailer (Buyer),TradeEscrow: 4. Financial Settlement
    Retailer (Buyer)->>TradeEscrow: releasePayment(tradeId)
    TradeEscrow->>ERC20 Token: transfer(Producer, amount)
    TradeEscrow-->>TradeEscrow: Unlock Escrow (State: RELEASED)
```

---

## 2. Proposed Feature: DeFi Trade Finance (Invoice Factoring)

**Goal:** Solve supplier cash-flow constraints. When funds are locked in Escrow, the Seller can tokenize that locked state into an NFT and use it as collateral to borrow stablecoins from a Liquidity Pool instantly.

```mermaid
sequenceDiagram
    autonumber
    actor Producer (Seller)
    participant TradeEscrow
    participant EscrowNFT (ERC721)
    participant DeFi Lending Pool
    participant Retailer (Buyer)

    Note over Producer (Seller),DeFi Lending Pool: A trade is FUNDED but goods are IN_TRANSIT (Funds Locked)
    
    Producer (Seller)->>EscrowNFT: mintBorrowerNFT(tradeId)
    EscrowNFT-->>Producer (Seller): Mints NFT representing locked funds
    
    Producer (Seller)->>DeFi Lending Pool: depositCollateral(EscrowNFT)
    Producer (Seller)->>DeFi Lending Pool: borrowUSDC(amount = 80% of Escrow)
    DeFi Lending Pool-->>Producer (Seller): Transfers 80% USDC immediately
    
    Note over Retailer (Buyer),DeFi Lending Pool: Weeks pass... Buyer receives physical goods
    Retailer (Buyer)->>TradeEscrow: releasePayment(tradeId)
    
    Note over TradeEscrow,DeFi Lending Pool: Automated Loan Repayment
    TradeEscrow->>DeFi Lending Pool: Route released funds to Pool
    DeFi Lending Pool->>DeFi Lending Pool: Repay Principal + Interest
    DeFi Lending Pool->>Producer (Seller): Transfer remaining margin (20% - Interest)
    DeFi Lending Pool->>EscrowNFT: burn(NFT)
```

---

## 3. Proposed Feature: IoT & Oracle Parametric Execution

**Goal:** Eliminate manual clicking for logistics. Use IoT sensors (temperature, GPS) to trigger state changes via Chainlink Oracles. If a cold-chain shipment exceeds a threshold, instantly halt the escrow and refund the buyer.

```mermaid
flowchart TD
    subgraph Physical World
        IoT[IoT Sensors: Temp & GPS]
    end

    subgraph Decentralized Oracle Network (DON)
        Chainlink[Chainlink Functions Node]
    end

    subgraph Smart Contracts
        LotReg[LotRegistry.sol]
        TradeEsc[TradeEscrow.sol]
    end

    IoT -- 1. Streams Telemetry Data --> Chainlink
    Chainlink -- 2. Evaluates Thresholds (e.g. Temp > 8°C) --> Chainlink
    
    Chainlink -- 3a. Condition OK (GPS reached dest) --> LotReg
    LotReg -. "Auto markReceived()" .-> TradeEsc
    
    Chainlink -- 3b. Condition Failed (Spoiled) --> TradeEsc
    TradeEsc -. "markDisputed() \n Auto-Refund Escrow" .-> TradeEsc

    style IoT fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px
    style Chainlink fill:#e8f5e9,stroke:#4caf50,stroke-width:2px
    style LotReg fill:#fff3e0,stroke:#ff9800,stroke-width:2px
    style TradeEsc fill:#fff3e0,stroke:#ff9800,stroke-width:2px
```

## Proposed Changes

### Solidity Contracts (`contracts/src`)

#### [NEW] [EscrowNFT.sol](file:///home/joshua/Documents/Louis/Supply_Chain/contracts/src/EscrowNFT.sol)
- ERC721 contract to tokenize locked Escrows for the Seller.

#### [NEW] [SupplyChainPool.sol](file:///home/joshua/Documents/Louis/Supply_Chain/contracts/src/SupplyChainPool.sol)
- The DeFi liquidity pool where investors provide USDC liquidity and Sellers lock their `EscrowNFT` to borrow against it.

#### [NEW] [IoTOracleConsumer.sol](file:///home/joshua/Documents/Louis/Supply_Chain/contracts/src/IoTOracleConsumer.sol)
- Chainlink Functions consumer contract that receives off-chain IoT telemetry and interfaces with `LotRegistry.sol` to execute state changes.

#### [MODIFY] [TradeEscrow.sol](file:///home/joshua/Documents/Louis/Supply_Chain/contracts/src/TradeEscrow.sol)
- Modify `releasePayment` to route funds to the `SupplyChainPool` if the trade is currently tokenized and collateralized.

### Backend APIs (`services/api`)

#### [MODIFY] [index.js](file:///home/joshua/Documents/Louis/Supply_Chain/services/api/index.js)
- Add `/api/defi/pools` and `/api/defi/borrow` endpoints to fetch liquidity metrics.
- Add webhook receivers for physical IoT streams to push to the Chainlink oracle.

### Frontend (`apps/web`)

#### [NEW] `/defi-finance` (Page)
- A new dashboard for Sellers to view locked escrows, tokenize them, and take out immediate loans.

#### [NEW] `/logistics-tracking` (Page)
- A live map view powered by the IoT endpoints, showing real-time location and temperature data of Lots in transit.

## Verification Plan

### Automated Tests
- Run Foundry test suite (`forge test`) covering the `EscrowNFT` minting and `SupplyChainPool` liquidations/repayments.
- Mock Chainlink Oracle responses to verify that `LotRegistry` auto-refunds on IoT temperature breach.

### Manual Verification
- Deploy to a local anvil node or testnet.
- Use the Next.js frontend to visually simulate the entire workflow: List Lot, Fund Escrow, Borrow against Escrow, Simulate physical delivery via IoT, and verify automatic loan repayment.
