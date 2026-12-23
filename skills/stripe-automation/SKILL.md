---
name: stripe-automation
description: "Stripe payment automation ka gated summary — customers, charges, subscriptions, refunds jaise paise wale kaam sirf owner approval ke baad."
risk: critical
source: "Adapted summary of sickn33/agentic-awesome-skills skills/stripe-automation (Apache-2.0), full text upstream par hai"
license: Apache-2.0
---

> ## ⚠️ DISCLAIMER — RISKY SKILL (Critical)
> Ye skill **risky/critical** category me hai. **Bina owner ki saaf permission ke use mat karo.**
> - Sirf apne khud ke project/account par, ya jahan likhit permission ho, wahi use karo.
> - Password, API key, bank/payment details kabhi chat ya code me mat daalo.
> - Delete, publish, deploy, paisa/payment, email/post ya account-change se pehle owner se approval lo.
> - Pehle backup rakho, chhota test karo, phir aage badho.
> - Is skill ke istemal se hone wale nuksan ki zimmedari istemal karne wale ki hai. Repo owner koi guarantee nahi deta.

# Stripe Automation (Gated Summary)

Ye asal upstream skill ka chhota, surakshit summary hai. Poori skill: https://github.com/sickn33/agentic-awesome-skills/tree/main/skills/stripe-automation

## Kab use karein
Sirf tab, jab account owner khud bole aur kaam usi ke apne Stripe account ka ho.

## Permission gate (har baar)
1. Kaam kya hai, kitne paise ka hai, kis customer par asar padega — pehle likh kar owner ko dikhao.
2. Owner ki saaf haa ke bina charge, refund, subscription cancel ya price change bilkul mat karo.
3. Pehle test mode me check karo; live mode alag se approval maango.
4. API key kabhi chat/code/repo me mat daalo; secret manager/env me rakho.
5. Har action ka record (date, amount, reason, approval) rakho taaki galti ho to wapas ja sakte ho.

## Mana hai
- Dusre ke account par bina likhit permission kaam.
- Chhupa hua charge, galat refund, ya customer ko bina bataye subscription badalna.
