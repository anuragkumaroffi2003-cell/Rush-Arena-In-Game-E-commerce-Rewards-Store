# Rush Arena — Product Workflow

This workflow documents the proposed player journey through the Rush Arena game, rewards store and product redemption experience.

> **Prototype scope:** The game economy is fictional. PlayCoins, payment, delivery and order tracking are simulated in the prototype.

## End-to-end player journey

```mermaid
flowchart TD
    A([Open Rush Arena]) --> B[Game Home]
    B --> C{Choose an activity}
    C -->|Play a game| D[Play game]
    C -->|Daily challenge| E[Complete daily challenge]
    C -->|Weekly challenge| F[Complete weekly challenge]
    D --> G[Earn PlayCoins and XP]
    E --> G
    F --> G
    G --> H[Update coin balance and level progress]
    H --> I[View next reward on game home]
    I --> J[Open Rewards Store]

    J --> K{Browse catalogue}
    K --> L[Weekly drops]
    K --> M[Previous drops]
    K --> N[Always-available products]
    K --> O[Coming-soon / level-locked rewards]
    L --> P[Select a product]
    M --> P
    N --> P
    O --> Q{Level requirement met?}
    Q -->|No| R[Show locked state and level needed]
    R --> S[Return to game and progress]
    S --> C
    Q -->|Yes| P

    P --> T[View product details]
    T --> U{Enough PlayCoins and eligible?}
    U -->|No| V[Show coin or level shortfall]
    V --> W[Earn more coins or level up]
    W --> C
    U -->|Yes| X[Choose redemption]
    X --> Y[Calculate PlayCoin discount and cash balance]
    Y --> Z[Checkout and review delivery details]
    Z --> AA[Continue to simulated payment]
    AA --> AB[Confirm redemption]
    AB --> AC([Redemption success])
    AC --> AD[View order confirmation]
    AD --> AE[Track simulated order]
    AE --> AF[Return to game]
    AF --> B
```

## Key decision points

| Decision | Prototype behaviour |
|---|---|
| Product level eligibility | Some rewards remain locked until the required player level is reached. |
| PlayCoin balance | Product details show the player's balance and the required coins. |
| Redemption affordability | PlayCoins reduce the product price; any remaining amount is shown as cash due. |
| Payment | Payment methods are displayed, but the transaction is simulated and no real charge is made. |
| Order tracking | The confirmation and order screens show simulated delivery information. |

## Product logic represented

1. Gameplay and challenges are the earning loop for PlayCoins.
2. Player progression determines access to selected rewards.
3. The catalogue supports weekly drops, previous drops and always-available products.
4. The redemption journey connects product discovery, eligibility, coin discount, checkout and confirmation.
5. The store is intended to complement gameplay rather than replace it.

## Notes and assumptions

- PlayCoins and player progression use a fictional game economy.
- The workflow describes the concept represented by the prototype; it does not imply a production backend.
- Inventory, real payment processing, fulfilment and live shipment tracking are outside the current prototype scope.
