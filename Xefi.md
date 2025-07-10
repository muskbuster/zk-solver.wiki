graph TB
    %% User Interface Layer
    User[User] -->|1. Natural Language Request| Agent
    User -->|2. Deposit Tokens| Pool
    
    %% Core Contracts
    Agent[Agent Contract<br/>Parse prompts<br/>Manage requests]
    Pool[Pool Contract<br/>Hold deposits<br/>Execute swaps]
    Privacy[Privacy Router<br/>Manage stealth balances<br/>Handle withdrawals]
    
    %% TEE Environment
    subgraph TEE[Trusted Execution Environment]
        TEEAgent[TEE Agent<br/>Store address mappings<br/>Process privately]
        Queuer[Queuer Module<br/>Match internal swaps<br/>Optimize routing]
    end
    
    %% External DEXs
    subgraph DEXs[External DEXs]
        DEX1[DEX A]
        DEX2[DEX B]
        DEX3[DEX C]
    end
    
    %% Stealth Addresses
    subgraph Stealth[Stealth Addresses]
        SA1[Stealth Address 1]
        SA2[Stealth Address 2]
        SA3[Stealth Address 3]
    end
    
    %% Flow Connections
    Agent -->|3. Process Request| TEEAgent
    TEEAgent -->|Generate Stealth| Stealth
    
    Agent -->|4. Execute Swap| Queuer
    Queuer -->|Check Internal Matches| Pool
    Queuer -->|Route to DEXs| DEXs
    
    Pool -->|Transfer Tokens| Privacy
    Privacy -->|Distribute| Stealth
    
    %% TEE Internal Flows
    TEEAgent -.->|Secure Communication| Queuer
    
    %% Withdrawal Flow
    Stealth -->|Sign Withdrawal| Privacy
    Privacy -->|Verify TEE Signature| TEEAgent
    Privacy -->|Transfer to User| User
    
    %% DEX Integration
    DEXs -->|Liquidity Data| Queuer
    Pool -->|Execute Swaps| DEXs
    
    %% Styling
    classDef userClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef contractClass fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef teeClass fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef dexClass fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef stealthClass fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    
    class User userClass
    class Agent,Pool,Privacy contractClass
    class TEEAgent,Queuer teeClass
    class DEX1,DEX2,DEX3 dexClass
    class SA1,SA2,SA3 stealthClass