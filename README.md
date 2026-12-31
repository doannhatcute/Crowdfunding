# Crowdfunding Smart Contract

A project that implements a crowdfunding smart contract on Ethereum, with a funding goal and a deadline.

**Technologies:** Solidity 0.8.34, Remix IDE · **Source code:** [`Crowdfunding.sol`](Crowdfunding.sol)

## 1. Problem and Solution

Traditional crowdfunding requires contributors to trust an intermediary to hold their funds. A smart contract replaces this intermediary: funds are held in the contract and can only be withdrawn or refunded according to predefined programmed rules.

## 2. Roles and Permissions

| Role | Allowed Actions | Restricted Actions |
| --- | --- | --- |
| Project Owner | Withdraw funds when the campaign succeeds; cancel the campaign | Contribute using the deployment wallet |
| Contributor | Contribute funds; receive refunds | Withdraw campaign funds; cancel the campaign |

## 3. Business Rules

1. The funding goal and deadline are fixed at deployment; the goal must be greater than 0, and the maximum campaign duration is 365 days.
2. Contributions greater than 0 are accepted only before the deadline and while the campaign has not been cancelled.
3. The project owner can withdraw funds only once, after the deadline, if the funding goal has been reached and the campaign has not been cancelled.
4. The project owner can cancel the campaign only before the deadline and if the funding goal has not been reached.
5. Contributors can claim refunds if the campaign is cancelled, or if the deadline has passed without reaching the funding goal.

## 4. Workflow

```mermaid
stateDiagram-v2
    [*] --> DangGoiVon: Deployment
    DangGoiVon --> ThanhCong: Deadline reached, goal achieved
    DangGoiVon --> ThatBai: Deadline reached, goal not achieved
    DangGoiVon --> DaHuy: Campaign cancelled by owner
    ThanhCong --> DaRutQuy: withdraw()
    ThatBai --> HoanTien: refund()
    DaHuy --> HoanTien: refund()
```

## 5. Security Risk Analysis

| Risk | Potential Impact | Mitigation |
| --- | --- | --- |
| Reentrancy | Draining contract funds | Checks–Effects–Interactions pattern and `nonReentrant` |
| Unauthorized access | Unauthorized users withdraw funds or cancel the campaign | `onlyOwner` |
| Forced ETH transfer into the contract | Artificially making the funding goal appear achieved | Calculate progress using `totalRaised`, not the contract balance |
| Double withdrawal or refund | Loss of funds | `claimed` flag; set `contributions` to 0 before transferring funds |
| Project owner self-contribution | Manipulation of campaign results | Prevent the project owner's wallet from contributing |
| Contributions at invalid times | Inaccurate campaign results | Check `deadline` and `cancelled` |
| Excessively long campaign duration | Funds being locked for too long | `MAX_DURATION` = 365 days |
| Recipient contract requires more gas | Transfer failure | Use `.call` and check the result |

## 6. Testing

- **Functional Testing (Remix VM):** 29 test scenarios passed. These tests were conducted on the version before adding `nonReentrant`, the restriction on owner self-contributions, and `MAX_DURATION`. The testing scope covered successful campaigns, failed campaigns, cancellation, access control, and time constraints.
- **Security Testing (Ganache, Shanghai):** 10 tests passed on the current version.

| Representative Test Case | Result |
| --- | --- |
| Attacker contract attempts to re-enter `refund()` | Nested call blocked |
| Force 10 ETH into the contract | Does not cause the campaign to reach its funding goal |
| Unauthorized user calls `withdraw()` | Reverted |
| Project owner attempts to contribute | Reverted |
| Second withdrawal attempt | Reverted |
| Campaign duration exceeds 365 days | Deployment rejected |

## 7. Limitations and Future Development

**Limitations**

- The project owner can still use another wallet to contribute to their own campaign.
- ETH forcibly transferred into the contract may become permanently locked if the campaign fails or is cancelled.
- The deadline relies on `block.timestamp`, which may have minor timing inaccuracies.
- Each contract manages only one campaign.

**Future Development**

- Perform static analysis using Slither and add an automated testing suite.
- Deploy to the Sepolia testnet and verify the source code.
- Support multiple campaigns and develop a web-based user interface.
