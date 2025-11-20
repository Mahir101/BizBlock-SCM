# BizBlock-SCM: Architecture Quick Reference

## Network Topology

```
┌─────────────────────────────────────────────────────────────────┐
│                    Hyperledger Fabric Network                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────┐         ┌──────────────────┐              │
│  │  Ordering Service│         │  Certificate     │              │
│  │  (Raft Cluster)  │         │  Authority (CA)  │              │
│  │                  │         │                  │              │
│  │  Orderer1        │         │  Root CA         │              │
│  │  Orderer2        │         │  ├─ Org1 CA      │              │
│  │  Orderer3        │         │  ├─ Org2 CA      │              │
│  │  Orderer4        │         │  ├─ Org3 CA      │              │
│  │  Orderer5        │         │  └─ Orderer CA   │              │
│  └──────────────────┘         └──────────────────┘              │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │              Channel: scm-channel                        │    │
│  ├──────────────────────────────────────────────────────────┤    │
│  │                                                           │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │    │
│  │  │   Org1       │  │   Org2       │  │   Org3       │  │    │
│  │  │ Manufacturer │  │   Retailer   │  │ Distributor  │  │    │
│  │  ├──────────────┤  ├──────────────┤  ├──────────────┤  │    │
│  │  │ CA1          │  │ CA2          │  │ CA3          │  │    │
│  │  │ Peer0 (A)    │  │ Peer0 (A)    │  │ Peer0 (A)    │  │    │
│  │  │ Peer1        │  │ Peer1        │  │ Peer1        │  │    │
│  │  │ CouchDB      │  │ CouchDB      │  │ CouchDB      │  │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │    │
│  │                                                           │    │
│  │  ┌──────────────────────────────────────────────────┐    │    │
│  │  │         Chaincode: bebshabazar                    │    │    │
│  │  │  - Product Management                            │    │    │
│  │  │  - Order Processing                              │    │    │
│  │  │  - Tracking & Traceability                       │    │    │
│  │  │  - User & Manufacturer Management                │    │    │
│  │  └──────────────────────────────────────────────────┘    │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
         │
         │ gRPC / Fabric SDK
         │
┌────────▼──────────────────────────────────────────────────────┐
│              Application Layer (Node.js)                        │
├────────────────────────────────────────────────────────────────┤
│  - Express.js Web Server                                       │
│  - Fabric SDK Integration                                      │
│  - RESTful APIs                                                │
│  - Handlebars Templates (Frontend)                             │
│  - FileSystem Wallet (Identity Management)                     │
└────────────────────────────────────────────────────────────────┘
         │
         │ HTTP/HTTPS
         │
┌────────▼──────────────────────────────────────────────────────┐
│                    Client Layer                                │
├────────────────────────────────────────────────────────────────┤
│  - Web Browser                                                │
│  - Mobile Applications                                         │
│  - API Clients                                                │
└────────────────────────────────────────────────────────────────┘
```

## Component Communication Flow

```
Client Request
    │
    ▼
Web Application (Express.js)
    │
    ▼
Fabric SDK (Node.js)
    │
    ├──► Certificate Validation
    │    └──► FileSystem Wallet
    │
    ├──► Transaction Proposal
    │    └──► Peer Nodes (Endorsement)
    │
    ├──► Transaction Submission
    │    └──► Orderer Service
    │
    └──► Event Listening
         └──► Peer Event Service
```

## Transaction Lifecycle

```
1. PROPOSE
   └─► Client sends transaction proposal to endorsing peers
   
2. ENDORSE
   └─► Peers execute chaincode and return endorsement
   
3. SUBMIT
   └─► Client submits endorsed transaction to orderer
   
4. ORDER
   └─► Orderer orders transactions and creates block
   
5. VALIDATE
   └─► Peers validate transactions in block
   
6. COMMIT
   └─► Peers commit valid transactions to ledger
```

## Key Ports and Endpoints

| Component | Port | Protocol | Purpose |
|-----------|------|----------|---------|
| Orderer | 7050 | gRPC | Ordering service |
| Peer (gRPC) | 7051 | gRPC | Peer communication |
| Peer (Events) | 7053 | gRPC | Event service |
| Fabric CA | 7054 | HTTP/HTTPS | Certificate authority |
| CouchDB | 5984 | HTTP | State database |
| Web App | 8000 | HTTP | Application server |

## Data Flow: Product Creation to Delivery

```
Manufacturer
    │
    ├─► Create Product (Verified=NO)
    │   └─► Ledger: Product Record Created
    │
    ├─► Admin Reviews Product
    │   └─► Update Verified=YES
    │
    └─► Product Available
        │
        ▼
Retailer
    │
    ├─► View Verified Products
    │
    ├─► Customer Places Order
    │   └─► Ledger: Order Created
    │
    └─► Process Order
        │
        ▼
Distributor
    │
    ├─► Receive Order
    │
    ├─► Create Tracking Record
    │   └─► Ledger: Track Created
    │
    └─► Update Order State
        │
        ▼
Logistics
    │
    ├─► Ship Order
    │   └─► Update Track State: "Shipped"
    │
    ├─► In Transit
    │   └─► Update Track State: "In Transit"
    │
    └─► Delivered
        └─► Update Track State: "Delivered"
            └─► Ledger: Complete History Available
```

## Security Layers

```
Layer 1: Network Security
    └─► TLS/SSL Encryption
    └─► Firewall Rules
    └─► Network Segmentation

Layer 2: Identity Management
    └─► X.509 Certificates
    └─► Fabric CA Enrollment
    └─► MSP (Membership Service Provider)

Layer 3: Access Control
    └─► Endorsement Policies
    └─► Chaincode-Level Permissions
    └─► Role-Based Access Control

Layer 4: Data Security
    └─► Private Data Collections
    └─► Encryption at Rest
    └─► Audit Logging
```

## Chaincode Functions Overview

### Product Management
- `createProduct` - Create new product
- `queryAllProduct` - Query all verified products
- `querySingleProduct` - Query product by manufacturer
- `querySingleProductID` - Query product by ID
- `queryProductCategory` - Query products by category
- `queryProductRange` - Query products by price range
- `queryProductSearch` - Search products by title
- `queryProductAdmin` - Query all products (admin)
- `changeProductAdmin` - Verify product (admin)
- `changeProductState` - Update product details

### Order Management
- `createOrder` - Create new order
- `queryAllOrder` - Query all orders (admin)
- `querySingleOrder` - Query orders by user
- `querySingleOrderID` - Query order by ID
- `changeOrderState` - Update order state

### Tracking
- `createTrack` - Create tracking record
- `queryAllTrack` - Query all tracking records
- `querySingleTrack` - Query track by key
- `changeTrackState` - Update track state
- `getHistoryForTrack` - Get complete history

### User Management
- `createUser` - Create user account
- `querySingleUser` - Query user by email
- `changeUserState` - Update user profile

### Manufacturer Management
- `createManufacturer` - Register manufacturer
- `querySingleManufacturer` - Query by email

### Discussion & Support
- `createDiscussion` - Create product discussion
- `querySingleDiscussion` - Query discussions by product
- `createQueries` - Submit query
- `queryAllQueries` - Query all queries (admin)
- `createContact` - Submit contact form
- `queryAllContact` - Query all contacts (admin)

## Deployment Architecture

### Development Environment
```
Single Organization
├─ Solo Orderer
├─ Single Peer
├─ Single CA
└─ CouchDB
```

### Production Environment
```
Multi-Organization
├─ Raft Orderer Cluster (5 nodes)
├─ Multiple Peers per Org (2+ peers)
├─ Hierarchical CA Structure
├─ Load Balanced Application Servers
└─ High Availability CouchDB
```

## Monitoring and Observability

```
Application Metrics
├─ Transaction Throughput
├─ Response Times
├─ Error Rates
└─ Active Users

Network Metrics
├─ Block Creation Rate
├─ Transaction Latency
├─ Peer Health
└─ Orderer Consensus Status

Infrastructure Metrics
├─ CPU/Memory Usage
├─ Network Bandwidth
├─ Storage Utilization
└─ Container Health
```

## Backup and Recovery

```
Backup Strategy
├─ Ledger Snapshots
├─ World State Backups
├─ CA Database Backups
└─ Configuration Backups

Recovery Procedures
├─ Peer Recovery
├─ Orderer Recovery
├─ CA Recovery
└─ Full Network Recovery
```

---

*Quick Reference Guide v1.0*

