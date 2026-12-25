# Ledger Trigger

On-chain orders that buy automatically when the price is right. Four order types and a receipt for every fill, running on a local test chain.

![The web page, with the four kinds of order](docs/img/web-page-overview.png)

_The web page on a local test chain: the four kinds of order._

## What it does

Ledger Trigger is a course project: orders on the chain that buy ETH with USDC when the price is right.

There are four kinds: a plain limit order; a dormant limit order, which sleeps until the price first rises to an activation price and is woken up; a `Dca` order (dollar-cost averaging), which buys a set amount once in every period; and a `Ladder` order, which buys tier by tier as the price falls.

Placing an order moves no money. A small program on the user's computer, the keeper, wakes up dormant orders and asks the contract to fill orders once the price is right; the contract then checks the price, the caller and the money itself, takes only this fill's USDC from the user's wallet, swaps it for ETH and sends the ETH to the address in the order. Each fill also gets the user a receipt from a second contract: a token that records the fill and can never be transferred.

The contracts are written in Solidity, and the tests, the keeper, the scripts and the web page in TypeScript, with Hardhat 3 and viem. The tests run on a local Hardhat chain and need no network and no key.

## What the system guarantees

The contracts `LedgerTrigger` and `FillReceipt` promise five things. [docs/contract-spec.md](docs/contract-spec.md) explains each one, and how the code keeps it.

1. **Seven functions change state: four that place an order (`createOrder`, `createDormantOrder`, `createDcaOrder`, `createLadderOrder`), `activateOrder`, `fillOrder` and `cancelOrder`.**
2. **Three roles: owner, executor and recipient. There is no admin.**
3. **Every fill gives two hard guarantees: the price paid is never above this fill's price cap, and the ETH received is never less than the price feed's price gives, minus the allowed slippage.**
4. **An order is stored as `Dormant`, `Open`, `PartiallyFilled`, `Filled` or `Cancelled`. `Expired` is never stored; it is worked out from the time.**
5. **The contracts keep no money, and each receipt stands for one fill.**

[The five promises in full](docs/operating-guide.md#what-the-system-guarantees).

## Where it stands

- Everything in this repository is built and runs on a local Hardhat chain: the two contracts and their tests, the keeper, a demo of thirteen scenarios, the deployment and operation scripts, and a web page. `npm run check` runs every check.
- **Nothing has been deployed to a public network yet.** The scripts can deploy to the Sepolia test network, and [docs/testnet-guide.md](docs/testnet-guide.md) gives the steps, but that needs a wallet with test ETH and a node service, and it has not been done.
- The code is released under the MIT License (see "License" below).

## Quick start

Requirements:

- Node.js 22.18 or newer, which can run TypeScript files directly. Only Node.js 25.9 has been tested.
- npm (comes with Node.js).
- Git.

```sh
git clone https://github.com/Zhen131/ZHENNs_Ledger_Trigger.git ledger-trigger
cd ledger-trigger
npm ci
npm run check
npm run demo
```

`npm ci` installs the exact package versions recorded in `package-lock.json`. What each step does: [Set up from scratch](docs/operating-guide.md#set-up-from-scratch), [Run the checks](docs/operating-guide.md#run-the-checks) and [Run the demo](docs/operating-guide.md#run-the-demo).

## Operate it yourself

- [Deploy and operate on a local chain](docs/operating-guide.md#deploy-and-operate-on-a-local-chain)
- [Settings](docs/operating-guide.md#settings): the environment variables of the deployment and operation scripts
- [Run the keeper](docs/operating-guide.md#run-the-keeper)
- [Run the web page](docs/operating-guide.md#run-the-web-page)

## The confirmation sentence

On a chain that is not Hardhat's local chain, a script that sends transactions sends nothing and exits with 1, unless `TRIGGER_CONFIRM_PUBLIC_NETWORK` holds exactly this sentence:

```text
I am sending real transactions to a public network
```

Which scripts go ahead even then: [The confirmation gate](docs/operating-guide.md#the-confirmation-gate).

## Documents

- [docs/operating-guide.md](docs/operating-guide.md): the files in this repository and how to run them: the checks, the demo, deployment, settings, the keeper, the web page and the Sepolia network.
- [docs/project-specification.md](docs/project-specification.md): the project for a first-time reader: the problem and the design, then roles, functions, data structures, security rules, the state machine, the test scenarios, where to look for each grading point, and how to run it.
- [docs/demo-script.md](docs/demo-script.md): a live demonstration planned for ten minutes on a local chain, with the web page and a terminal: what to do, what you should see and what to do if it goes wrong, step by step.
- [docs/contract-spec.md](docs/contract-spec.md): what the two contracts guarantee and how: roles and permissions, functions, data structures, security rules, the state machine and the test scenarios, then the steps of a fill and of an activation, the parts around the contracts and the design choices.
- [docs/test-matrix.md](docs/test-matrix.md): which tests cover each of the 60 test scenarios, and other important tests.
- [docs/testnet-guide.md](docs/testnet-guide.md): how to deploy on the Sepolia test network, place an order and let the keeper fill it.

## Not in this version

- Selling ETH, stop-loss orders, leverage, and any token other than USDC and ETH.
- Running unattended around the clock: orders are woken up and filled only while the keeper runs on the user's computer.
- Third-party automation services that fill orders on the user's behalf, and a tip for whoever fills an order: the keeper is the user's own program and pays its own gas.
- Orders signed off the chain: every order is placed with a transaction from its owner.
- Real money: the project is meant for a local chain and a test network.
- Pictures or other metadata for the receipts: a receipt records its fill on the chain, and its `tokenURI` is empty.

## License

Ledger Trigger is released under the MIT License. See [LICENSE](LICENSE).
