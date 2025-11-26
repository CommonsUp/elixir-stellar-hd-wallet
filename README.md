# Elixir Stellar HD Wallet

**Elixir Stellar HD Wallet** is a lightweight and secure Elixir library for creating and managing **Hierarchical Deterministic (HD) wallets** compatible with the **Stellar network**.

It enables developers to generate mnemonic phrases, derive master and child keys using **BIP-39**, **BIP-44**, and **Stellar SEP-0005**, and produce valid Stellar keypairs and addresses — all in pure Elixir.

---

## ✨ Features

- 🔐 Deterministic wallet generation using a single seed
- 🧩 BIP-39 mnemonic phrase generation (12, 18, or 24 words)
- 🔑 BIP-44 account derivation (`m/44'/148'/n'`)
- 🌟 SEP-0005 compatibility for Stellar accounts
- 🚀 Ideal for Elixir / Phoenix blockchain applications

---

## 📌 Standards Implemented

| Standard   | Purpose |
|-----------|---------|
| BIP-39    | Mnemonic generation |
| BIP-44    | Path-based HD wallet derivation |
| SEP-0005  | Stellar HD wallet compatibility |

---

## 🧪 Example Usage

```elixir
# Generate a new mnemonic
mnemonic = StellarHDWallet.generate_mnemonic()

# Derive the first Stellar account (index 0)
account = StellarHDWallet.derive_account(mnemonic, 0)

IO.inspect(account)
# => %{public_key: "...", secret_key: "..."}
```

## 🏗️ Inspiration

This library is inspired by

➡️ https://github.com/chatch/stellar-hd-wallet

and re-imagined for the Elixir ecosystem.
