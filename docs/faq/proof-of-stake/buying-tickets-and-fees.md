# ![](../../img/dcr-icons/BuyTicket.svg){ .dcr-icon } Buying Tickets and Fees

---

#### 1. Is there a way to see tickets purchased by a local wallet?

Use the `gettickets` command to show all of your tickets.
The mandatory boolean parameter specifies whether to include immature tickets.

```no-highlight
dcrctl --wallet gettickets true
```

---

#### 2. Do I pay a transaction fee for the ssgen transaction?

No, ssgen transactions do not impose a fee (unlike the original ticket purchase transactions which are competing for limited space in each block). They are effectively like proof-of-work coinbase transactions in this regard.

---

#### 3. How do I manually buy tickets?

```no-highlight
dcrctl --wallet purchaseticket <fromaccount> <minconf> <numtickets>
```

Where:

Option        | Explanation
---           | ---
`fromaccount` | Usually "default" (unless you have created a different one).
`minconf`     | Optional. Minimum number of confirmations required for the funds being spent (default 1).
`numtickets`  | Optional. The number of tickets to purchase (default 1).

Tickets are bought at the current ticket price.
