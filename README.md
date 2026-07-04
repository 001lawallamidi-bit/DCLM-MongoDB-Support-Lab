# DCLM Support Operations Lab — MongoDB


## Overview

The DCLM platform manages the full lifecycle of MTN Nigeria subscribers — from SIM activation and KYC registration to plan migrations, SIM swaps, number portability and service barring.

When a subscriber operation fails, gets stuck or produces unexpected results, the DCLM support engineer queries the underlying MongoDB database to determine the exact state, reason and resolution path.

This project is a MongoDB-based simulation of MTN Nigeria's Digital Customer Lifecycle Manager platform which is the platform the DCLM support team uses to investigate subscriber issues, trace provisioning transactions and resolve failed operations.


---

## Demo Video

A full walkthrough of the project including data simulation explanation and live case study investigation is available here:

Watch on YouTube - https://youtu.be/NpOAM86FuXQ?si=7lK5wwrcA9DtUqYk

---

## Database Structure

**Database name:** dclm_db_test

### Collections

**subscribers**
Master subscriber records including identity, compliance status, balance and service class. The msisdn field is the primary key linking all nine collections together.

**provisioning_transactions**
All subscriber operation records including SIM Swap, Activation, Plan Change, Port-In, KYC Update, Offer Provisioning and Barring Update. Contains transaction state, failure reason and agent details for every operation submitted on the platform.

**kyc_records**
KYC and NIN verification records including biometric image scores, eyeballing compliance status and agent registration details.

**hlr_profiles**
Home Location Register profiles including network connection state, IMSI, authentication status, service barring flags and service codes. The network-level source of truth for every subscriber.

**dedicated_accounts**
Subscriber dedicated accounts including Main Account balance, data dedicated accounts and balance details per account type.

**accumulators**
Usage accumulators tracking subscriber consumption counters per active offer or bundle.

**offers**
Active offers and bundles on subscriber lines including blocking offers, data bundles, bonus offers, suspension offers and regulatory blocks.

**offerings**
Product and contract details for each subscriber including device information, VIP status and customer pool assignment.

**subscription_history**
Historical record of subscriber plan changes, activations and modifications including the agent or system that made each change.

### Key Relationships


subscribers (msisdn)
  ├── provisioning_transactions (msisdn)
  ├── kyc_records (msisdn)
  ├── hlr_profiles (msisdn)
  ├── dedicated_accounts (msisdn)
  ├── accumulators (msisdn)
  ├── offers (msisdn)
  ├── offerings (msisdn)
  └── subscription_history (msisdn)


The msisdn field is the primary linking key across all collections.
The customerID field links subscribers, offerings and subscription_history.
The transactionID field links provisioning_transactions and kyc_records where applicable.

---

## Dataset Summary

- Total subscribers: 500
- Failed transactions: 399
- Pending and stuck transactions: 299
- Non-compliant subscribers: 93
- Unverified KYC records: 189
- Active blocking offers: 250
- Subscribers with rejected swaps: 387

---

## Transaction Types Covered

- SimChange — SIM swap operations
- Activation — New line or SIM activation
- PlanChange — Tariff plan migration
- PortIn — Number portability into MTN
- KYCUpdate — NIN and biometric verification updates
- OfferProvisioning — Data bundle and offer assignment
- BarringUpdate — Service barring and unbarring

---

## Transaction States

- Success — Operation completed successfully
- Failed — Operation failed with a recorded reason
- Pending — Operation submitted but not yet processed
- InProgress — Operation currently being processed

---

## Failure Reasons Covered

**SIM Swap Failures**
- Request failed newIMSI is already paired with another msisdn
- Duplicate SimChange request detected
- Old IMSI does not match current record
- Subscriber not eligible for SimChange - active suspension

**KYC and NIN Failures**
- KYC verification required before Activation - NIN not verified
- NIN already linked to another MSISDN
- NIN facial verification failed - image score below threshold
- NIMC service unavailable - retry later
- SIM Registration non-compliant - action blocked

**Plan and Offer Failures**
- Offer already active on subscriber
- Offer not compatible with current service class
- Plan not available for subscriber segment
- Insufficient balance for plan change

**Port-In Failures**
- Donor network rejection - subscriber has active contract
- Donor network rejection - subscriber has pending bill payment

**Network and System Failures**
- HLR update failed - connection timeout
- Awaiting backend confirmation from IN platform

**Regulatory and Compliance Failures**
- NCC Regulatory block active - operation denied
- Outstanding balance must be cleared first
- SIM card not found in inventory

---

## Offer Categories Covered

- Blocking — Offers that restrict specific services such as data access
- Bonus — Promotional bonus offers
- Data Bundle — Standard data allocation offers
- Social Bundle — Platform-specific social media data offers
- Regulatory Block — NCC-mandated blocking offers
- SIM Registration Block — Offers blocking service due to registration non-compliance
- Suspension — Soft and Hard suspension offers
- Consent — Offers tied to subscriber consent agreements
- System — Internal system-managed offers

---


## Current case studies:**

SCTASK0000001 — SimChange failed: newIMSI already paired with another msisdn

---

## Security and Data Governance

All MSISDNs, customer names, NIN values, agent details and dealer information in this project are fully simulated. No real MTN Nigeria subscriber data has been used at any point.

The DCLM Support Operations Lab is a self-initiated project built entirely on my own working knowledge of the DCLM platform. It was created to demonstrate working knowledge of MongoDB core skills through realistic support investigation scenarios. The simulation does not reflect the real production DCLM database in any way, and no real MTN Nigeria subscriber data was used. All data shown is fully simulated.


## Author

Built by a MTN Nigeria End User Support Engineer interested in transitioning to the DCLM Support Team.

This project demonstrates practical MongoDB skills applied directly to the DCLM platform support context: transaction tracing, failure investigation, compliance checking, network state verification and operational pattern monitoring.