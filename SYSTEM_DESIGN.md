# BizBlock-SCM: Comprehensive System Design Documentation

## Table of Contents
1. [System Overview](#system-overview)
2. [Hyperledger Fabric Network Architecture](#hyperledger-fabric-network-architecture)
3. [Certificate Authority (CA) Design](#certificate-authority-ca-design)
4. [Organization Structure](#organization-structure)
5. [Orderer Configuration](#orderer-configuration)
6. [System Flow Diagrams](#system-flow-diagrams)
7. [Sequence Diagrams](#sequence-diagrams)
8. [Data Model](#data-model)
9. [Security & Access Control](#security--access-control)
10. [Industry-Standard SCM Enhancements](#industry-standard-scm-enhancements)

---

## System Overview

BizBlock-SCM is a blockchain-based Supply Chain Management system built on Hyperledger Fabric. It provides end-to-end traceability, transparency, and immutability for supply chain operations involving multiple stakeholders: Manufacturers, Retailers, Distributors, Customers, and Administrators.

### Key Features
- **Product Lifecycle Management**: Track products from manufacturing to delivery
- **Order Management**: Complete order processing with state tracking
- **Identity Management**: Role-based access control using Fabric CA
- **Audit Trail**: Complete transaction history with timestamps
- **Multi-Organization Support**: Designed for multiple organizations in the supply chain
- **Product Verification**: Admin verification workflow for product authenticity

---

## Hyperledger Fabric Network Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[Node.js Web Application<br/>Express.js + Handlebars]
        SDK[Fabric SDK<br/>Node.js]
    end
    
    subgraph "Hyperledger Fabric Network"
        subgraph "Ordering Service"
            Orderer[Orderer Node<br/>Solo/Kafka/Raft]
        end
        
        subgraph "Organization 1 - Manufacturer"
            CA1[Fabric CA<br/>ca.org1.example.com]
            Peer1[Peer0.org1.example.com<br/>Endorsing/Committing]
            CouchDB1[(CouchDB<br/>State Database)]
            Chaincode1[Chaincode<br/>bebshabazar]
        end
        
        subgraph "Organization 2 - Retailer"
            CA2[Fabric CA<br/>ca.org2.example.com]
            Peer2[Peer0.org2.example.com<br/>Endorsing/Committing]
            CouchDB2[(CouchDB<br/>State Database)]
        end
        
        subgraph "Organization 3 - Distributor"
            CA3[Fabric CA<br/>ca.org3.example.com]
            Peer3[Peer0.org3.example.com<br/>Endorsing/Committing]
            CouchDB3[(CouchDB<br/>State Database)]
        end
        
        subgraph "Channel"
            Channel[SCM-Channel<br/>Private Channel]
        end
    end
    
    subgraph "Ledger"
        Blockchain[Blockchain<br/>Immutable Transaction Log]
        WorldState[World State<br/>Current State Database]
    end
    
    WebApp --> SDK
    SDK -->|gRPC| Peer1
    SDK -->|gRPC| Peer2
    SDK -->|gRPC| Peer3
    
    Peer1 --> Chaincode1
    Peer1 --> CouchDB1
    Peer2 --> CouchDB2
    Peer3 --> CouchDB3
    
    Peer1 -->|Endorse| Orderer
    Peer2 -->|Endorse| Orderer
    Peer3 -->|Endorse| Orderer
    
    Orderer -->|Blocks| Peer1
    Orderer -->|Blocks| Peer2
    Orderer -->|Blocks| Peer3
    
    Peer1 --> Blockchain
    Peer2 --> Blockchain
    Peer3 --> Blockchain
    
    Peer1 --> WorldState
    Peer2 --> WorldState
    Peer3 --> WorldState
    
    CA1 -->|Certificates| Peer1
    CA2 -->|Certificates| Peer2
    CA3 -->|Certificates| Peer3
    
    Peer1 -.->|Gossip| Peer2
    Peer2 -.->|Gossip| Peer3
```

### Network Components

#### 1. **Ordering Service (Orderer)**
- **Type**: Solo (Development) / Raft (Production)
- **Function**: Orders transactions and creates blocks
- **Consensus**: Ensures all peers receive transactions in the same order
- **Port**: 7050

#### 2. **Peer Nodes**
- **Endorsing Peer**: Executes chaincode and endorses transactions
- **Committing Peer**: Validates and commits transactions to ledger
- **Anchor Peer**: Facilitates cross-organization communication via gossip
- **Ports**: 7051 (gRPC), 7053 (Event Service)

#### 3. **Certificate Authority (CA)**
- **Function**: Issues X.509 certificates for network entities
- **Enrollment**: Registers and enrolls users, peers, orderers
- **Port**: 7054

#### 4. **State Database (CouchDB)**
- **Function**: Stores current state of assets (key-value pairs)
- **Features**: Rich queries using CouchDB query language
- **Port**: 5984

#### 5. **Chaincode (Smart Contract)**
- **Name**: bebshabazar
- **Language**: Go / JavaScript
- **Functions**: Product, Order, User, Manufacturer, Track management

---

## Certificate Authority (CA) Design

### CA Architecture

```mermaid
graph TB
    subgraph "Fabric CA Server"
        CA[Fabric CA Server<br/>ca.org1.example.com]
        CAConfig[CA Configuration<br/>- CA Name<br/>- Certificate<br/>- Private Key]
        Database[(CA Database<br/>Identities & Certificates)]
    end
    
    subgraph "Registration Process"
        Admin[Admin User]
        RegReq[Registration Request<br/>- Name<br/>- Type<br/>- Attributes]
        Secret[Enrollment Secret]
    end
    
    subgraph "Enrollment Process"
        User[User/Peer/Orderer]
        EnrollReq[Enrollment Request<br/>- Name<br/>- Secret]
        Cert[Certificate & Private Key<br/>X.509]
    end
    
    subgraph "Identity Management"
        Wallet[FileSystem Wallet<br/>~/.wallet]
        MSP[MSP<br/>Membership Service Provider]
    end
    
    Admin -->|Register| CA
    CA -->|Generate Secret| Secret
    Secret --> User
    User -->|Enroll with Secret| CA
    CA -->|Issue Certificate| Cert
    Cert --> Wallet
    Wallet --> MSP
    CA --> Database
    
    CA --> CAConfig
```

### CA Configuration Details

#### Current Configuration (Basic)
```yaml
CA Name: ca.example.com
CA Certificate: ca.org1.example.com-cert.pem
CA Private Key: 4239aa0dcd76daeeb8ba0cda701851d14504d31aad1b2ddddbac6a57365e497c_sk
Bootstrap Admin: admin:adminpw
Port: 7054
```

#### Industry-Standard Multi-Org CA Design

```mermaid
graph TB
    subgraph "Root CA"
        RootCA[Root CA<br/>Certificate Authority]
    end
    
    subgraph "Organization 1 - Manufacturer"
        CA1[CA1<br/>ca.org1.example.com]
        PeerCA1[Peer CA1]
        UserCA1[User CA1]
    end
    
    subgraph "Organization 2 - Retailer"
        CA2[CA2<br/>ca.org2.example.com]
        PeerCA2[Peer CA2]
        UserCA2[User CA2]
    end
    
    subgraph "Organization 3 - Distributor"
        CA3[CA3<br/>ca.org3.example.com]
        PeerCA3[Peer CA3]
        UserCA3[User CA3]
    end
    
    subgraph "Orderer Organization"
        OrdererCA[Orderer CA<br/>ca.orderer.example.com]
    end
    
    RootCA -->|Signs| CA1
    RootCA -->|Signs| CA2
    RootCA -->|Signs| CA3
    RootCA -->|Signs| OrdererCA
    
    CA1 --> PeerCA1
    CA1 --> UserCA1
    CA2 --> PeerCA2
    CA2 --> UserCA2
    CA3 --> PeerCA3
    CA3 --> UserCA3
```

### CA Enrollment Flow

```mermaid
sequenceDiagram
    participant Admin
    participant CA as Fabric CA
    participant User
    participant Wallet as FileSystem Wallet
    participant Peer as Peer Node
    
    Note over Admin,Peer: Registration Phase
    Admin->>CA: Register User (name, type, attributes)
    CA->>Admin: Enrollment Secret
    
    Note over Admin,Peer: Enrollment Phase
    User->>CA: Enroll (name, secret)
    CA->>CA: Generate X.509 Certificate
    CA->>CA: Generate Private Key
    CA->>User: Certificate + Private Key
    
    User->>Wallet: Store Identity
    Wallet->>Peer: Use Identity for Transactions
    Peer->>Peer: Validate Certificate
    Peer->>Peer: Check MSP Membership
```

### Certificate Hierarchy

```
Root CA
├── Organization 1 CA
│   ├── Peer Certificates
│   │   ├── peer0.org1.example.com
│   │   └── peer1.org1.example.com
│   └── User Certificates
│       ├── Admin@org1.example.com
│       ├── User1@org1.example.com
│       └── Manufacturer@org1.example.com
├── Organization 2 CA
│   ├── Peer Certificates
│   └── User Certificates
└── Orderer CA
    └── Orderer Certificates
        └── orderer.example.com
```

---

## Organization Structure

### Current Single-Org Structure

```mermaid
graph TB
    subgraph "Organization 1 (Org1MSP)"
        Org1[Org1.example.com]
        CA1[CA: ca.org1.example.com]
        Peer1[Peer0.org1.example.com]
        Admin1[Admin@org1.example.com]
        User1[User1@org1.example.com]
    end
    
    subgraph "Orderer Organization"
        OrdererOrg[OrdererMSP]
        Orderer[orderer.example.com]
    end
    
    Org1 --> CA1
    Org1 --> Peer1
    CA1 --> Admin1
    CA1 --> User1
    OrdererOrg --> Orderer
```

### Industry-Standard Multi-Organization Structure

```mermaid
graph TB
    subgraph "Consortium: SCMConsortium"
        subgraph "Organization 1: Manufacturer"
            Org1[Org1MSP<br/>Manufacturer Organization]
            CA1[CA1<br/>ca.org1.example.com]
            Peer1A[Peer0.org1.example.com<br/>Anchor Peer]
            Peer1B[Peer1.org1.example.com]
            Users1[Manufacturer Users<br/>- Admin<br/>- Product Manager<br/>- Quality Control]
        end
        
        subgraph "Organization 2: Retailer"
            Org2[Org2MSP<br/>Retailer Organization]
            CA2[CA2<br/>ca.org2.example.com]
            Peer2A[Peer0.org2.example.com<br/>Anchor Peer]
            Peer2B[Peer1.org2.example.com]
            Users2[Retailer Users<br/>- Admin<br/>- Sales Manager<br/>- Inventory Manager]
        end
        
        subgraph "Organization 3: Distributor"
            Org3[Org3MSP<br/>Distributor Organization]
            CA3[CA3<br/>ca.org3.example.com]
            Peer3A[Peer0.org3.example.com<br/>Anchor Peer]
            Peer3B[Peer1.org3.example.com]
            Users3[Distributor Users<br/>- Admin<br/>- Logistics Manager<br/>- Warehouse Manager]
        end
        
        subgraph "Organization 4: Logistics"
            Org4[Org4MSP<br/>Logistics Organization]
            CA4[CA4<br/>ca.org4.example.com]
            Peer4A[Peer0.org4.example.com<br/>Anchor Peer]
            Users4[Logistics Users<br/>- Admin<br/>- Delivery Manager<br/>- Tracking Manager]
        end
    end
    
    subgraph "Orderer Organization"
        OrdererOrg[OrdererMSP]
        Orderer1[orderer1.example.com]
        Orderer2[orderer2.example.com]
        Orderer3[orderer3.example.com]
    end
    
    Org1 --> CA1
    CA1 --> Peer1A
    CA1 --> Peer1B
    CA1 --> Users1
    
    Org2 --> CA2
    CA2 --> Peer2A
    CA2 --> Peer2B
    CA2 --> Users2
    
    Org3 --> CA3
    CA3 --> Peer3A
    CA3 --> Peer3B
    CA3 --> Users3
    
    Org4 --> CA4
    CA4 --> Peer4A
    CA4 --> Users4
    
    OrdererOrg --> Orderer1
    OrdererOrg --> Orderer2
    OrdererOrg --> Orderer3
    
    Peer1A -.->|Gossip| Peer2A
    Peer2A -.->|Gossip| Peer3A
    Peer3A -.->|Gossip| Peer4A
```

### Organization Roles and Responsibilities

| Organization | Role | Responsibilities | Access Rights |
|-------------|------|------------------|---------------|
| **Manufacturer** | Product Creation | Create products, Update product info, Verify quality | Create/Read Products, Create/Read Own Orders |
| **Retailer** | Product Sales | View verified products, Create orders, Manage inventory | Read Products, Create/Read Orders, Update Order State |
| **Distributor** | Product Distribution | Manage distribution, Update order states, Track shipments | Read Products, Read/Update Orders, Create/Update Tracks |
| **Logistics** | Delivery Management | Track deliveries, Update delivery status, Manage routes | Read Orders, Create/Update Tracks, Update Order State |
| **Admin** | System Administration | Verify products, View all transactions, Manage users | Full Access (All Read/Write Operations) |

---

## Orderer Configuration

### Orderer Types

#### 1. Solo Orderer (Current - Development)
- **Use Case**: Single orderer for development/testing
- **Consensus**: No consensus needed (single node)
- **Limitations**: Not fault-tolerant, single point of failure

#### 2. Raft Orderer (Production Recommended)
- **Use Case**: Production environments
- **Consensus**: Raft consensus algorithm
- **Benefits**: Fault-tolerant, crash-fault tolerant, no external dependencies

#### 3. Kafka Orderer (Legacy)
- **Use Case**: Older production deployments
- **Consensus**: Apache Kafka-based ordering
- **Note**: Deprecated in favor of Raft

### Orderer Architecture

```mermaid
graph TB
    subgraph "Client Applications"
        App1[Application 1]
        App2[Application 2]
        App3[Application 3]
    end
    
    subgraph "Ordering Service"
        subgraph "Raft Cluster"
            Orderer1[Orderer Node 1<br/>Leader]
            Orderer2[Orderer Node 2<br/>Follower]
            Orderer3[Orderer Node 3<br/>Follower]
            Orderer4[Orderer Node 4<br/>Follower]
            Orderer5[Orderer Node 5<br/>Follower]
        end
        
        Genesis[Genesis Block<br/>Network Configuration]
        Channel1[Channel: scm-channel]
        Channel2[Channel: private-channel]
    end
    
    subgraph "Peer Organizations"
        Peer1[Peer0.org1]
        Peer2[Peer0.org2]
        Peer3[Peer0.org3]
    end
    
    App1 -->|Propose Transaction| Peer1
    App2 -->|Propose Transaction| Peer2
    App3 -->|Propose Transaction| Peer3
    
    Peer1 -->|Endorsed Transaction| Orderer1
    Peer2 -->|Endorsed Transaction| Orderer1
    Peer3 -->|Endorsed Transaction| Orderer1
    
    Orderer1 -->|Consensus| Orderer2
    Orderer1 -->|Consensus| Orderer3
    Orderer1 -->|Consensus| Orderer4
    Orderer1 -->|Consensus| Orderer5
    
    Orderer1 -->|Block| Channel1
    Orderer1 -->|Block| Channel2
    
    Channel1 -->|Deliver Block| Peer1
    Channel1 -->|Deliver Block| Peer2
    Channel1 -->|Deliver Block| Peer3
```

### Orderer Configuration Parameters

```yaml
OrdererType: raft  # or solo/kafka
Addresses:
  - orderer1.example.com:7050
  - orderer2.example.com:7050
  - orderer3.example.com:7050

BatchTimeout: 2s  # Time to wait before creating a batch
BatchSize:
  MaxMessageCount: 10  # Max transactions per block
  AbsoluteMaxBytes: 99 MB  # Absolute max block size
  PreferredMaxBytes: 512 KB  # Preferred block size

Kafka:
  Brokers:
    - 127.0.0.1:9092
```

### Transaction Ordering Flow

```mermaid
sequenceDiagram
    participant Client
    participant Peer1 as Endorsing Peer 1
    participant Peer2 as Endorsing Peer 2
    participant Orderer as Orderer Service
    participant Peer3 as Committing Peer
    
    Client->>Peer1: Propose Transaction
    Peer1->>Peer1: Execute Chaincode
    Peer1->>Peer1: Simulate Transaction
    Peer1-->>Client: Endorsement (Read-Write Set)
    
    Client->>Peer2: Propose Transaction
    Peer2->>Peer2: Execute Chaincode
    Peer2->>Peer2: Simulate Transaction
    Peer2-->>Client: Endorsement (Read-Write Set)
    
    Client->>Orderer: Submit Transaction (with Endorsements)
    Orderer->>Orderer: Validate Endorsements
    Orderer->>Orderer: Order Transactions
    Orderer->>Orderer: Create Block
    
    Orderer->>Peer3: Deliver Block
    Peer3->>Peer3: Validate Block
    Peer3->>Peer3: Validate Transactions
    Peer3->>Peer3: Commit to Ledger
    Peer3-->>Client: Transaction Committed
```

---

## System Flow Diagrams

### 1. Product Lifecycle Flow

```mermaid
flowchart TD
    Start([Manufacturer Creates Product]) --> Create[Create Product Transaction]
    Create --> Pending{Product Status}
    Pending -->|Pending Verification| AdminReview[Admin Reviews Product]
    AdminReview --> Verify{Admin Decision}
    Verify -->|Approve| Verified[Product Verified = YES]
    Verify -->|Reject| Rejected[Product Rejected]
    Verified --> Available[Product Available for Sale]
    Available --> RetailerView[Retailer Views Product]
    RetailerView --> OrderCreated[Order Created]
    OrderCreated --> OrderProcessing[Order Processing]
    OrderProcessing --> Shipped[Order Shipped]
    Shipped --> InTransit[In Transit]
    InTransit --> Delivered[Delivered to Customer]
    Delivered --> End([End])
    Rejected --> End
```

### 2. Order Processing Flow

```mermaid
flowchart TD
    Start([Customer Places Order]) --> ValidateOrder{Validate Order}
    ValidateOrder -->|Invalid| Error[Return Error]
    ValidateOrder -->|Valid| CreateOrder[Create Order Transaction]
    CreateOrder --> OrderCreated[Order Created State]
    OrderCreated --> Payment{Payment Processed?}
    Payment -->|No| WaitPayment[Wait for Payment]
    WaitPayment --> Payment
    Payment -->|Yes| OrderConfirmed[Order Confirmed]
    OrderConfirmed --> InventoryCheck{Check Inventory}
    InventoryCheck -->|Out of Stock| BackOrder[Back Order]
    InventoryCheck -->|In Stock| PrepareOrder[Prepare Order]
    PrepareOrder --> OrderPacked[Order Packed]
    OrderPacked --> OrderShipped[Order Shipped]
    OrderShipped --> InTransit[In Transit]
    InTransit --> OutForDelivery[Out for Delivery]
    OutForDelivery --> Delivered[Delivered]
    Delivered --> OrderComplete[Order Complete]
    OrderComplete --> End([End])
    BackOrder --> Restock{Inventory Restocked?}
    Restock -->|Yes| PrepareOrder
    Restock -->|No| BackOrder
    Error --> End
```

### 3. User Registration and Authentication Flow

```mermaid
flowchart TD
    Start([User Registration Request]) --> ValidateInput{Validate Input}
    ValidateInput -->|Invalid| Error1[Return Validation Error]
    ValidateInput -->|Valid| CheckExists{User Exists?}
    CheckExists -->|Yes| Error2[Return User Exists Error]
    CheckExists -->|No| RegisterCA[Register with Fabric CA]
    RegisterCA --> GetSecret[Get Enrollment Secret]
    GetSecret --> EnrollCA[Enroll with CA]
    EnrollCA --> GetCert[Get X.509 Certificate]
    GetCert --> StoreWallet[Store in FileSystem Wallet]
    StoreWallet --> CreateUser[Create User on Ledger]
    CreateUser --> Success[Registration Success]
    Success --> End([End])
    Error1 --> End
    Error2 --> End
```

### 4. Product Verification Flow

```mermaid
flowchart TD
    Start([Manufacturer Creates Product]) --> CreateProduct[Create Product Transaction]
    CreateProduct --> SetPending[Set Verified = NO]
    SetPending --> NotifyAdmin[Notify Admin]
    NotifyAdmin --> AdminReview[Admin Reviews Product]
    AdminReview --> CheckDetails{Check Product Details}
    CheckDetails -->|Incomplete| RequestInfo[Request More Information]
    RequestInfo --> AdminReview
    CheckDetails -->|Complete| VerifyProduct[Verify Product]
    VerifyProduct --> UpdateStatus[Update Verified = YES]
    UpdateStatus --> ProductLive[Product Available for Sale]
    ProductLive --> End([End])
```

### 5. Tracking and Traceability Flow

```mermaid
flowchart TD
    Start([Order Created]) --> CreateTrack[Create Tracking Record]
    CreateTrack --> State1[State: Order Created]
    State1 --> Update1[Update Order State]
    Update1 --> State2[State: Processing]
    State2 --> Update2[Update Order State]
    Update2 --> State3[State: Packed]
    State3 --> Update3[Update Order State]
    Update3 --> State4[State: Shipped]
    State4 --> CreateTrackUpdate[Create Track Update]
    CreateTrackUpdate --> State5[State: In Transit]
    State5 --> Update4[Update Track State]
    Update4 --> State6[State: Out for Delivery]
    State6 --> Update5[Update Track State]
    Update5 --> State7[State: Delivered]
    State7 --> GetHistory[Get Complete History]
    GetHistory --> DisplayHistory[Display Full Audit Trail]
    DisplayHistory --> End([End])
```

---

## Sequence Diagrams

### 1. Product Creation and Verification Sequence

```mermaid
sequenceDiagram
    participant M as Manufacturer
    participant App as Web Application
    participant SDK as Fabric SDK
    participant Peer as Peer Node
    participant CC as Chaincode
    participant Orderer as Orderer
    participant Admin as Admin
    participant Ledger as Ledger
    
    M->>App: Create Product (Details)
    App->>SDK: Submit Transaction (createProduct)
    SDK->>Peer: Propose Transaction
    Peer->>CC: Execute createProduct()
    CC->>CC: Create Product (Verified=NO)
    CC-->>Peer: Endorsement Response
    Peer-->>SDK: Endorsement
    SDK->>Orderer: Submit Transaction
    Orderer->>Orderer: Order & Create Block
    Orderer->>Peer: Deliver Block
    Peer->>Ledger: Commit Transaction
    Ledger-->>Peer: Transaction Committed
    Peer-->>SDK: Transaction Success
    SDK-->>App: Product Created
    App-->>M: Product Created (Pending Verification)
    
    Note over App,Admin: Admin Verification Process
    App->>Admin: Notify: New Product Pending
    Admin->>App: Review Product
    App->>SDK: Submit Transaction (changeProductAdmin)
    SDK->>Peer: Propose Transaction
    Peer->>CC: Execute changeProductAdmin()
    CC->>CC: Update Verified=YES
    CC-->>Peer: Endorsement Response
    Peer-->>SDK: Endorsement
    SDK->>Orderer: Submit Transaction
    Orderer->>Orderer: Order & Create Block
    Orderer->>Peer: Deliver Block
    Peer->>Ledger: Commit Transaction
    Ledger-->>Peer: Transaction Committed
    Peer-->>SDK: Transaction Success
    SDK-->>App: Product Verified
    App-->>Admin: Verification Complete
    App-->>M: Product Verified & Live
```

### 2. Order Placement and Processing Sequence

```mermaid
sequenceDiagram
    participant C as Customer
    participant App as Web Application
    participant SDK as Fabric SDK
    participant Peer as Peer Node
    participant CC as Chaincode
    participant Orderer as Orderer
    participant R as Retailer
    participant L as Logistics
    participant Ledger as Ledger
    
    C->>App: Place Order (Product, Qty, Address)
    App->>SDK: Submit Transaction (createOrder)
    SDK->>Peer: Propose Transaction
    Peer->>CC: Execute createOrder()
    CC->>CC: Create Order (State: Created)
    CC-->>Peer: Endorsement Response
    Peer-->>SDK: Endorsement
    SDK->>Orderer: Submit Transaction
    Orderer->>Orderer: Order & Create Block
    Orderer->>Peer: Deliver Block
    Peer->>Ledger: Commit Transaction
    Ledger-->>Peer: Transaction Committed
    Peer-->>SDK: Transaction Success
    SDK-->>App: Order Created
    App-->>C: Order Confirmation
    
    Note over App,R: Retailer Processing
    R->>App: View New Orders
    App->>SDK: Query All Orders
    SDK->>Peer: Evaluate Transaction
    Peer->>CC: Execute queryAllOrder()
    CC->>Ledger: Query World State
    Ledger-->>CC: Order Data
    CC-->>Peer: Query Results
    Peer-->>SDK: Results
    SDK-->>App: Orders List
    App-->>R: Display Orders
    
    R->>App: Update Order State (Processing)
    App->>SDK: Submit Transaction (changeOrderState)
    SDK->>Peer: Propose Transaction
    Peer->>CC: Execute changeOrderState()
    CC->>CC: Update Order State
    CC-->>Peer: Endorsement Response
    Peer-->>SDK: Endorsement
    SDK->>Orderer: Submit Transaction
    Orderer->>Orderer: Order & Create Block
    Orderer->>Peer: Deliver Block
    Peer->>Ledger: Commit Transaction
    
    Note over App,L: Logistics Tracking
    L->>App: Create Tracking Record
    App->>SDK: Submit Transaction (createTrack)
    SDK->>Peer: Propose Transaction
    Peer->>CC: Execute createTrack()
    CC->>CC: Create Track Record
    CC-->>Peer: Endorsement Response
    Peer-->>SDK: Endorsement
    SDK->>Orderer: Submit Transaction
    Orderer->>Orderer: Order & Create Block
    Orderer->>Peer: Deliver Block
    Peer->>Ledger: Commit Transaction
    
    L->>App: Update Track State (In Transit)
    App->>SDK: Submit Transaction (changeTrackState)
    SDK->>Peer: Propose Transaction
    Peer->>CC: Execute changeTrackState()
    CC->>CC: Update Track State
    CC-->>Peer: Endorsement Response
    Peer-->>SDK: Endorsement
    SDK->>Orderer: Submit Transaction
    Orderer->>Orderer: Order & Create Block
    Orderer->>Peer: Deliver Block
    Peer->>Ledger: Commit Transaction
    
    C->>App: Track Order
    App->>SDK: Evaluate Transaction (getHistoryForTrack)
    SDK->>Peer: Evaluate Transaction
    Peer->>CC: Execute getHistoryForTrack()
    CC->>Ledger: Get History
    Ledger-->>CC: Complete History
    CC-->>Peer: History Data
    Peer-->>SDK: History
    SDK-->>App: Complete Audit Trail
    App-->>C: Display Tracking Information
```

### 3. User Registration and Enrollment Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant App as Web Application
    participant CA as Fabric CA
    participant Wallet as FileSystem Wallet
    participant SDK as Fabric SDK
    participant Peer as Peer Node
    participant CC as Chaincode
    participant Orderer as Orderer
    participant Ledger as Ledger
    
    U->>App: Register (Name, Email, Password, etc.)
    App->>App: Validate Input
    App->>App: Check if User Exists (Query Ledger)
    App->>SDK: Evaluate Transaction (querySingleUser)
    SDK->>Peer: Evaluate Transaction
    Peer->>CC: Execute querySingleUser()
    CC->>Ledger: Query World State
    Ledger-->>CC: User Data (or null)
    CC-->>Peer: Query Results
    Peer-->>SDK: Results
    SDK-->>App: User Check Results
    
    alt User Does Not Exist
        App->>CA: Register User (name, type, attributes)
        CA->>CA: Generate Enrollment Secret
        CA-->>App: Enrollment Secret
        
        App->>CA: Enroll User (name, secret)
        CA->>CA: Generate X.509 Certificate
        CA->>CA: Generate Private Key
        CA-->>App: Certificate + Private Key
        
        App->>Wallet: Import Identity (Cert + Key)
        Wallet-->>App: Identity Stored
        
        App->>SDK: Submit Transaction (createUser)
        SDK->>Wallet: Get Identity
        Wallet-->>SDK: User Identity
        SDK->>Peer: Propose Transaction (with Identity)
        Peer->>Peer: Validate Certificate
        Peer->>Peer: Check MSP Membership
        Peer->>CC: Execute createUser()
        CC->>CC: Create User Record
        CC-->>Peer: Endorsement Response
        Peer-->>SDK: Endorsement
        SDK->>Orderer: Submit Transaction
        Orderer->>Orderer: Order & Create Block
        Orderer->>Peer: Deliver Block
        Peer->>Ledger: Commit Transaction
        Ledger-->>Peer: Transaction Committed
        Peer-->>SDK: Transaction Success
        SDK-->>App: User Created
        App-->>U: Registration Success
    else User Exists
        App-->>U: Error: User Already Exists
    end
```

### 4. Multi-Organization Transaction Endorsement Sequence

```mermaid
sequenceDiagram
    participant App as Application
    participant SDK as Fabric SDK
    participant Peer1 as Peer0.org1<br/>Manufacturer
    participant Peer2 as Peer0.org2<br/>Retailer
    participant Peer3 as Peer0.org3<br/>Distributor
    participant CC as Chaincode
    participant Orderer as Orderer Service
    participant Ledger as Ledger
    
    Note over App,Ledger: Transaction Requires Endorsement from Multiple Orgs
    App->>SDK: Submit Transaction (createOrder)
    
    par Endorsement from Org1
        SDK->>Peer1: Propose Transaction
        Peer1->>Peer1: Validate Certificate
        Peer1->>CC: Execute createOrder()
        CC->>CC: Simulate Transaction
        CC-->>Peer1: Read-Write Set + Endorsement
        Peer1-->>SDK: Endorsement 1
    and Endorsement from Org2
        SDK->>Peer2: Propose Transaction
        Peer2->>Peer2: Validate Certificate
        Peer2->>CC: Execute createOrder()
        CC->>CC: Simulate Transaction
        CC-->>Peer2: Read-Write Set + Endorsement
        Peer2-->>SDK: Endorsement 2
    and Endorsement from Org3
        SDK->>Peer3: Propose Transaction
        Peer3->>Peer3: Validate Certificate
        Peer3->>CC: Execute createOrder()
        CC->>CC: Simulate Transaction
        CC-->>Peer3: Read-Write Set + Endorsement
        Peer3-->>SDK: Endorsement 3
    end
    
    SDK->>SDK: Collect All Endorsements
    SDK->>SDK: Validate Endorsement Policy
    
    SDK->>Orderer: Submit Transaction (with All Endorsements)
    Orderer->>Orderer: Validate Endorsements
    Orderer->>Orderer: Order Transactions
    Orderer->>Orderer: Create Block
    
    Orderer->>Peer1: Deliver Block
    Orderer->>Peer2: Deliver Block
    Orderer->>Peer3: Deliver Block
    
    par Validation and Commit at Org1
        Peer1->>Peer1: Validate Block
        Peer1->>Peer1: Validate Transactions
        Peer1->>Peer1: Check Read-Write Sets
        Peer1->>Ledger: Commit to Ledger
    and Validation and Commit at Org2
        Peer2->>Peer2: Validate Block
        Peer2->>Peer2: Validate Transactions
        Peer2->>Peer2: Check Read-Write Sets
        Peer2->>Ledger: Commit to Ledger
    and Validation and Commit at Org3
        Peer3->>Peer3: Validate Block
        Peer3->>Peer3: Validate Transactions
        Peer3->>Peer3: Check Read-Write Sets
        Peer3->>Ledger: Commit to Ledger
    end
    
    Ledger-->>Peer1: Transaction Committed
    Ledger-->>Peer2: Transaction Committed
    Ledger-->>Peer3: Transaction Committed
    
    Peer1-->>SDK: Transaction Success
    Peer2-->>SDK: Transaction Success
    Peer3-->>SDK: Transaction Success
    
    SDK-->>App: Transaction Committed
    App-->>App: Notify User
```

### 5. Channel Creation and Chaincode Deployment Sequence

```mermaid
sequenceDiagram
    participant Admin
    participant CLI as Fabric CLI
    participant ConfigTX as ConfigTXGen
    participant Orderer as Orderer
    participant Peer1 as Peer0.org1
    participant Peer2 as Peer0.org2
    participant CC as Chaincode
    
    Note over Admin,CC: Channel Creation
    Admin->>ConfigTX: Generate Channel TX (configtx.yaml)
    ConfigTX->>ConfigTX: Create Channel Configuration
    ConfigTX-->>Admin: channel.tx
    
    Admin->>CLI: Create Channel (channel.tx)
    CLI->>Orderer: Create Channel Request
    Orderer->>Orderer: Validate Configuration
    Orderer->>Orderer: Create Genesis Block
    Orderer-->>CLI: Channel Created
    
    Admin->>CLI: Join Channel (Org1)
    CLI->>Peer1: Join Channel Request
    Peer1->>Orderer: Request Genesis Block
    Orderer-->>Peer1: Genesis Block
    Peer1->>Peer1: Validate Genesis Block
    Peer1->>Peer1: Join Channel
    Peer1-->>CLI: Channel Joined
    
    Admin->>CLI: Join Channel (Org2)
    CLI->>Peer2: Join Channel Request
    Peer2->>Orderer: Request Genesis Block
    Orderer-->>Peer2: Genesis Block
    Peer2->>Peer2: Validate Genesis Block
    Peer2->>Peer2: Join Channel
    Peer2-->>CLI: Channel Joined
    
    Note over Admin,CC: Chaincode Installation
    Admin->>CLI: Install Chaincode (Org1)
    CLI->>Peer1: Install Chaincode Package
    Peer1->>Peer1: Install Chaincode
    Peer1-->>CLI: Chaincode Installed
    
    Admin->>CLI: Install Chaincode (Org2)
    CLI->>Peer2: Install Chaincode Package
    Peer2->>Peer2: Install Chaincode
    Peer2-->>CLI: Chaincode Installed
    
    Note over Admin,CC: Chaincode Instantiation
    Admin->>CLI: Instantiate Chaincode
    CLI->>Peer1: Instantiate Chaincode Request
    Peer1->>Peer1: Validate Instantiation Policy
    Peer1->>CC: Instantiate Chaincode
    CC->>CC: Execute Init()
    CC-->>Peer1: Init Complete
    Peer1->>Orderer: Create Chaincode Definition Transaction
    Orderer->>Orderer: Order Transaction
    Orderer->>Orderer: Create Block
    Orderer->>Peer1: Deliver Block
    Orderer->>Peer2: Deliver Block
    Peer1->>Peer1: Commit Chaincode Definition
    Peer2->>Peer2: Commit Chaincode Definition
    Peer1-->>CLI: Chaincode Instantiated
    Peer2-->>CLI: Chaincode Instantiated
    CLI-->>Admin: Chaincode Ready
```

---

## Data Model

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ DISCUSSION : creates
    USER ||--o{ QUERIES : submits
    USER ||--o{ CONTACT : sends
    
    MANUFACTURER ||--o{ PRODUCT : creates
    MANUFACTURER ||--o{ ORDER : fulfills
    
    PRODUCT ||--o{ ORDER : "ordered in"
    PRODUCT ||--o{ DISCUSSION : "discussed in"
    
    ORDER ||--|| TRACK : has
    ORDER }o--|| USER : "belongs to"
    
    TRACK ||--o{ TRACK_HISTORY : "has history"
    
    USER {
        string UserKey PK
        string Name
        string Email UK
        string Password
        string Image
        string Age
        string City
        string Country
        string Gender
        string Phone
        string Doctype
    }
    
    MANUFACTURER {
        string ManufacturerKey PK
        string Name
        string Email UK
        string Password
        string Phone
        string Address
        string Doctype
    }
    
    PRODUCT {
        string ProductKey PK
        string Manid FK
        string Imagepath
        string Imagepath2
        string Imagepath3
        string Title
        string Description
        int Price
        string Avail
        string Category
        string Featured
        string Verified
        string Date
        string Doctype
    }
    
    ORDER {
        string OrderKey PK
        string Userid FK
        string ItemName
        string ItemQty
        string Total
        string Address
        string Name
        string Delivery
        string State
        string Date
        string Doctype
    }
    
    TRACK {
        string TrackKey PK
        string Userid FK
        string Orderid FK
        string State
        string Doctype
    }
    
    DISCUSSION {
        string DiscussionKey PK
        string Proid FK
        string Userid FK
        string Discussion
        string Date
        string Doctype
    }
    
    QUERIES {
        string QueryKey PK
        string Email
        string Qmessage
        string Date
        string Doctype
    }
    
    CONTACT {
        string ContactKey PK
        string Name
        string Email
        string Message
        string Date
        string Doctype
    }
```

### Data Structures

#### User
```json
{
  "UserKey": "USER001",
  "Name": "John Doe",
  "Email": "john@example.com",
  "Password": "hashed_password",
  "Image": "path/to/image.jpg",
  "Age": "30",
  "City": "New York",
  "Country": "USA",
  "Gender": "Male",
  "Phone": "+1234567890",
  "Doctype": "users"
}
```

#### Manufacturer
```json
{
  "ManufacturerKey": "MAN001",
  "Name": "ABC Manufacturing",
  "Email": "contact@abc.com",
  "Password": "hashed_password",
  "Phone": "+1234567890",
  "Address": "123 Factory St, City, Country",
  "Doctype": "manufact"
}
```

#### Product
```json
{
  "ProductKey": "PROD001",
  "Manid": "MAN001",
  "Imagepath": "path/to/image1.jpg",
  "Imagepath2": "path/to/image2.jpg",
  "Imagepath3": "path/to/image3.jpg",
  "Title": "Product Name",
  "Description": "Product description",
  "Price": 99.99,
  "Avail": "YES",
  "Category": "Electronics",
  "Featured": "YES",
  "Verified": "YES",
  "Date": "2024-01-01T00:00:00Z",
  "Doctype": "products"
}
```

#### Order
```json
{
  "OrderKey": "ORD001",
  "Userid": "USER001",
  "ItemName": "Product Name",
  "ItemQty": "2",
  "Total": "199.98",
  "Address": "123 Main St, City, Country",
  "Name": "John Doe",
  "Delivery": "Standard",
  "State": "Created",
  "Date": "2024-01-01T00:00:00Z",
  "Doctype": "orders"
}
```

#### Track
```json
{
  "TrackKey": "TRACK001",
  "Userid": "USER001",
  "Orderid": "ORD001",
  "State": "In Transit",
  "Doctype": "tracking"
}
```

---

## Security & Access Control

### Access Control Model

```mermaid
graph TB
    subgraph "Identity Layer"
        CA[Fabric CA]
        Cert[X.509 Certificates]
        MSP[MSP - Membership Service Provider]
    end
    
    subgraph "Access Control"
        Roles[Role-Based Access Control]
        Policies[Endorsement Policies]
        ACL[Access Control Lists]
    end
    
    subgraph "Chaincode Level"
        CC[Chaincode Functions]
        Attr[Attributes]
        Checks[Permission Checks]
    end
    
    CA --> Cert
    Cert --> MSP
    MSP --> Roles
    Roles --> Policies
    Policies --> ACL
    ACL --> CC
    CC --> Attr
    Attr --> Checks
```

### Role-Based Access Control Matrix

| Role | Product Create | Product Read | Product Verify | Order Create | Order Read | Order Update | Track Create | Track Read | User Create | User Read |
|------|---------------|--------------|-----------------|--------------|------------|--------------|-------------|------------|-------------|-----------|
| **Manufacturer** | ✅ | ✅ | ❌ | ❌ | ✅ (Own) | ❌ | ❌ | ✅ (Own) | ❌ | ❌ |
| **Retailer** | ❌ | ✅ | ❌ | ✅ | ✅ (All) | ✅ (Own) | ❌ | ✅ (All) | ❌ | ❌ |
| **Distributor** | ❌ | ✅ | ❌ | ❌ | ✅ (All) | ✅ (Own) | ✅ | ✅ (All) | ❌ | ❌ |
| **Logistics** | ❌ | ❌ | ❌ | ❌ | ✅ (All) | ✅ (Own) | ✅ | ✅ (All) | ❌ | ❌ |
| **Customer** | ❌ | ✅ | ❌ | ✅ | ✅ (Own) | ❌ | ❌ | ✅ (Own) | ✅ | ❌ |
| **Admin** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

### Endorsement Policies

#### Product Creation Policy
```
AND('ManufacturerMSP.member', 'AdminMSP.member')
```
- Requires endorsement from both Manufacturer and Admin

#### Order Creation Policy
```
OR('RetailerMSP.member', 'CustomerMSP.member')
```
- Requires endorsement from either Retailer or Customer

#### Order Update Policy
```
AND('RetailerMSP.member', 'DistributorMSP.member')
```
- Requires endorsement from both Retailer and Distributor

#### Product Verification Policy
```
'AdminMSP.member'
```
- Requires endorsement only from Admin

---

## Industry-Standard SCM Enhancements

### Recommended Enhancements for Production

#### 1. Multi-Channel Architecture

```mermaid
graph TB
    subgraph "Public Channel: scm-public"
        PublicCC[Public Chaincode<br/>- Product Catalog<br/>- Public Queries]
        Org1[Org1]
        Org2[Org2]
        Org3[Org3]
    end
    
    subgraph "Private Channel: manufacturer-retailer"
        PrivateCC1[Private Chaincode<br/>- Pricing<br/>- Contracts<br/>- Negotiations]
        Org1P[Org1]
        Org2P[Org2]
    end
    
    subgraph "Private Channel: retailer-distributor"
        PrivateCC2[Private Chaincode<br/>- Logistics<br/>- Inventory]
        Org2D[Org2]
        Org3D[Org3]
    end
    
    PublicCC --> Org1
    PublicCC --> Org2
    PublicCC --> Org3
    
    PrivateCC1 --> Org1P
    PrivateCC1 --> Org2P
    
    PrivateCC2 --> Org2D
    PrivateCC2 --> Org3D
```

#### 2. Private Data Collections

```mermaid
graph TB
    subgraph "Public Data"
        Public[Product Info<br/>- Title<br/>- Description<br/>- Category<br/>- Verified Status]
    end
    
    subgraph "Private Collection: Manufacturer-Retailer"
        Private1[Pricing Data<br/>- Cost Price<br/>- Wholesale Price<br/>- Discount Terms<br/>- Payment Terms]
    end
    
    subgraph "Private Collection: Retailer-Customer"
        Private2[Customer Data<br/>- Payment Info<br/>- Delivery Address<br/>- Preferences]
    end
    
    Public --> Private1
    Public --> Private2
```

#### 3. Enhanced Tracking with IoT Integration

```mermaid
graph TB
    subgraph "Physical World"
        IoT[IoT Sensors<br/>- Temperature<br/>- Humidity<br/>- Location<br/>- Shock Detection]
        QR[QR Codes<br/>- Product Identification<br/>- Batch Numbers]
    end
    
    subgraph "Blockchain Layer"
        Events[Chaincode Events]
        SmartContract[Smart Contract<br/>- Record Sensor Data<br/>- Validate Conditions<br/>- Trigger Alerts]
    end
    
    subgraph "Application Layer"
        Dashboard[Real-time Dashboard<br/>- Live Tracking<br/>- Condition Monitoring<br/>- Alert System]
    end
    
    IoT --> Events
    QR --> Events
    Events --> SmartContract
    SmartContract --> Dashboard
```

#### 4. Supply Chain Finance Integration

```mermaid
graph TB
    subgraph "Order Processing"
        Order[Order Created]
        Invoice[Invoice Generated]
        Payment[Payment Processing]
    end
    
    subgraph "Blockchain"
        SmartContract[Smart Contract<br/>- Invoice Verification<br/>- Payment Tracking<br/>- Escrow Management]
    end
    
    subgraph "Financial Services"
        Bank[Banking System]
        Insurance[Insurance Provider]
        Credit[Credit Facility]
    end
    
    Order --> Invoice
    Invoice --> SmartContract
    SmartContract --> Payment
    Payment --> Bank
    SmartContract --> Insurance
    SmartContract --> Credit
```

#### 5. Quality Assurance and Compliance

```mermaid
graph TB
    subgraph "Quality Checks"
        QC1[Manufacturing QC]
        QC2[Warehouse QC]
        QC3[Delivery QC]
    end
    
    subgraph "Compliance"
        Cert1[ISO Certifications]
        Cert2[Regulatory Compliance]
        Cert3[Industry Standards]
    end
    
    subgraph "Blockchain"
        Record[Immutable Records<br/>- QC Results<br/>- Certifications<br/>- Compliance Status]
    end
    
    QC1 --> Record
    QC2 --> Record
    QC3 --> Record
    Cert1 --> Record
    Cert2 --> Record
    Cert3 --> Record
```

#### 6. Enhanced Network Topology (Production-Ready)

```mermaid
graph TB
    subgraph "Ordering Service - Raft"
        Orderer1[Orderer 1 - Leader]
        Orderer2[Orderer 2 - Follower]
        Orderer3[Orderer 3 - Follower]
        Orderer4[Orderer 4 - Follower]
        Orderer5[Orderer 5 - Follower]
    end
    
    subgraph "Organization 1 - Manufacturer"
        CA1[CA1]
        Peer1A[Peer0.org1 - Anchor]
        Peer1B[Peer1.org1]
        CouchDB1[(CouchDB1)]
    end
    
    subgraph "Organization 2 - Retailer"
        CA2[CA2]
        Peer2A[Peer0.org2 - Anchor]
        Peer2B[Peer1.org2]
        CouchDB2[(CouchDB2)]
    end
    
    subgraph "Organization 3 - Distributor"
        CA3[CA3]
        Peer3A[Peer0.org3 - Anchor]
        Peer3B[Peer1.org3]
        CouchDB3[(CouchDB3)]
    end
    
    Orderer1 --> Orderer2
    Orderer1 --> Orderer3
    Orderer1 --> Orderer4
    Orderer1 --> Orderer5
    
    Peer1A --> CouchDB1
    Peer1B --> CouchDB1
    Peer2A --> CouchDB2
    Peer2B --> CouchDB2
    Peer3A --> CouchDB3
    Peer3B --> CouchDB3
    
    Peer1A -.->|Gossip| Peer2A
    Peer2A -.->|Gossip| Peer3A
    Peer3A -.->|Gossip| Peer1A
```

### Performance Optimization

#### 1. CouchDB Indexing
```json
{
  "index": {
    "fields": ["Doctype", "Verified", "Category"]
  },
  "ddoc": "productIndex",
  "name": "productCategoryIndex",
  "type": "json"
}
```

#### 2. Batch Processing
- Batch multiple transactions to reduce network overhead
- Use transaction batching in orderer configuration

#### 3. Caching Strategy
- Cache frequently accessed data at application layer
- Implement Redis/Memcached for session management

#### 4. Load Balancing
- Deploy multiple application instances
- Use load balancer for peer connections

---

## Conclusion

This comprehensive system design document provides:

1. **Complete Architecture**: Network topology, components, and interactions
2. **Security Framework**: CA design, MSP, and access control
3. **Flow Diagrams**: End-to-end processes for all major operations
4. **Sequence Diagrams**: Detailed transaction flows
5. **Data Model**: Complete entity relationships and structures
6. **Industry Standards**: Production-ready enhancements and best practices

The system is designed to scale from a basic single-organization setup to a full multi-organization, multi-channel production environment with enhanced features like IoT integration, supply chain finance, and comprehensive quality assurance.

---

## Next Steps for Implementation

1. **Network Setup**: Deploy multi-org network with Raft ordering
2. **CA Configuration**: Set up hierarchical CA structure
3. **Channel Management**: Create public and private channels
4. **Chaincode Enhancement**: Implement endorsement policies and private data
5. **Application Development**: Build robust APIs and frontend
6. **Integration**: Connect IoT devices, payment systems, and external services
7. **Testing**: Comprehensive unit, integration, and performance testing
8. **Deployment**: Production deployment with monitoring and logging

---

*Document Version: 1.0*  
*Last Updated: 2024*  
*Author: BizBlock-SCM Development Team*

