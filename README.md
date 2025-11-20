# BizBlock-SCM

A Blockchain-based Supply Chain Management System using Hyperledger Fabric and Node.js.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (Version 8.x or compatible 10.x/12.x - *Note: Fabric 1.4 SDKs often require older Node versions, or use nvm to switch*)
- **Docker** (Latest version)
- **Docker Compose** (Latest version)
- **VS Code** (Recommended for editing)

## Getting Started

Follow these steps to set up the network and run the application.

### 1. Install Dependencies

Navigate to the application directory and install the Node.js dependencies.

```bash
cd application/javascript
npm install
```

### 2. Start the Network & Initialize Ledger

Return to the root directory and run the startup script. This script will:
- Tear down any existing Fabric network.
- Start a new Fabric network (Peers, Orderers, CA, CouchDB).
- Install and instantiate the `bebshabazar` chaincode.
- Enroll the Admin and Register a User (`user1`).
- Populate the ledger with initial data.

```bash
# From the project root
./run.sh
```

> **Note:** If you encounter permission errors, you may need to run `chmod +x run.sh` and `chmod +x application/startFabric.sh`.

### 3. Start the Application Server

Once the network is up and the scripts have finished (you should see query results in the terminal), start the web server.

```bash
cd application/javascript
node app.js
```

### 4. Access the UI

Open your browser and navigate to:

[http://localhost:8000](http://localhost:8000)

## Architecture

The system consists of a Node.js Web Application (Express) interacting with a Hyperledger Fabric Network via the Fabric SDK.

```mermaid
graph TD
    User[User / Browser] -->|HTTP Requests| WebApp[Node.js Web App]
    WebApp -->|Fabric SDK| Gateway[Fabric Gateway]
    Gateway -->|gRPC| Peer[Peer Node]
    Peer -->|Execute| CC[Chaincode (Smart Contract)]
    CC -->|Read/Write| Ledger[Ledger (World State + Blockchain)]
    Peer -->|Events| WebApp
    
    subgraph "Hyperledger Fabric Network"
    Peer
    Orderer[Orderer Node]
    CA[Certificate Authority]
    CouchDB[(CouchDB)]
    end
    
    Peer --- CouchDB
```

## Sequence Diagram: User Registration

This diagram illustrates the flow when a new user signs up.

```mermaid
sequenceDiagram
    participant User
    participant WebApp as Node.js App
    participant CA as Fabric CA
    participant Wallet as FileSystem Wallet
    participant Ledger as Fabric Ledger

    User->>WebApp: POST /signup (Email, Name, etc.)
    WebApp->>WebApp: Check if User exists in DB/Ledger
    WebApp->>CA: Register User (Secret)
    CA-->>WebApp: Enrollment Secret
    WebApp->>CA: Enroll User (using Secret)
    CA-->>WebApp: X.509 Certificate & Key
    WebApp->>Wallet: Import Identity (Cert + Key)
    WebApp->>Ledger: Submit Transaction (CreateUser)
    Ledger-->>WebApp: Transaction Success
    WebApp-->>User: Redirect to Login
```

## Documentation

This project includes comprehensive system design documentation:

- **[SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md)**: Complete system design with flow diagrams, sequence diagrams, architecture, and industry-standard enhancements
- **[ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)**: Quick reference guide for network topology, components, and data flows
- **[CA_AND_ORGANIZATION_GUIDE.md](./CA_AND_ORGANIZATION_GUIDE.md)**: Detailed guide on Certificate Authority setup, organization structure, and MSP configuration
- **[IMPLEMENTATION_ROADMAP.md](./IMPLEMENTATION_ROADMAP.md)**: Step-by-step roadmap for implementing production-ready features

### Key Documentation Highlights

#### System Architecture
- Hyperledger Fabric network architecture
- Multi-organization setup
- Certificate Authority (CA) design
- Orderer configuration (Solo/Raft)
- Channel and chaincode deployment

#### Flow Diagrams
- Product lifecycle flow
- Order processing flow
- User registration and authentication
- Product verification workflow
- Tracking and traceability

#### Sequence Diagrams
- Product creation and verification
- Order placement and processing
- User registration and enrollment
- Multi-organization transaction endorsement
- Channel creation and chaincode deployment

#### Industry-Standard Features
- Multi-channel architecture
- Private data collections
- IoT integration
- Supply chain finance
- Quality assurance and compliance

## Project Structure

- **`network/`**: Contains Fabric network configuration (Docker Compose, crypto-config, etc.).
- **`chaincode/`**: Contains the smart contract (Go/Node.js).
- **`application/javascript/`**: The Node.js backend and frontend code.
    - **`app.js`**: Main server entry point.
    - **`routes/`**: Express routes for different actors.
    - **`views/`**: Handlebars templates for the UI.
    - **`public/`**: Static assets (CSS, JS, Images).
- **`SYSTEM_DESIGN.md`**: Comprehensive system design documentation
- **`ARCHITECTURE_OVERVIEW.md`**: Architecture quick reference
- **`CA_AND_ORGANIZATION_GUIDE.md`**: CA and organization configuration guide
- **`IMPLEMENTATION_ROADMAP.md`**: Implementation roadmap and best practices
