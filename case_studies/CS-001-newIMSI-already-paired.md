# SCTASK0000001: SimChange Failed — newIMSI Already Paired With Another MSISDN


## Case ID
SCTASK0000001

## Case Title
SimChange Failed — newIMSI Already Paired With Another MSISDN

## Case Category
SIM Swap Investigation

## Collections Involved
- `provisioning_transactions` — Step 1
- `subscribers` — Step 2 and Step 3B
- `hlr_profiles` — Step 2B, Step 3A



## Customer Complaint

A customer walked into an MTN Connect store in Benin City requesting a SIM replacement. The dealer agent captured the customer's details, entered the old IMSI from the damaged SIM and scanned the new SIM card to retrieve the newIMSI. The swap request was submitted failed instantly.

A ticket was raised to the DCLM support team:


Ticket Reference : TXN-2025-00674
Customer MSISDN  : 08131000329
Request Type     : SIM Swap
Agent            : Segun Olatunji (AGT-10053)
Dealer           : 'DLR-KAN-004
Complaint        : SIM swap request failed.
                   Customer is present at dealer location.
                   Replacement SIM has been prepared.
                   Requesting urgent investigation.


---


## Investigation Overview

```
STEP 1 → Confirm the transaction was processed by the platform
          against the affected MSISDN

STEP 2 → Confirm the subscriber's account is Active and verify
          the oldIMSI submitted by the agent matches what is on
          the subscriber's HLR profile

STEP 3 → Since the oldIMSI matches confirming the agent correctly
          identified the subscriber's current SIM the investigation
          moves to verifying the newIMSI and who it belongs to

STEP 4 → Findings and resolution


---

## STEP 1: Confirm The Transaction Was Processed By The Platform

### Purpose

The first thing to confirm before anything else is whether the transaction actually reached the platform. The agent says the swap failed but the platform is the source of truth. If the transaction does not exist in provisioning_transactions it means the request never reached the platform at all which would be a completely different investigation. If it exists the platform tells us the exact state and the exact reason for the failure along with the IMSI values the agent submitted. Those IMSI values are what drive every step that follows.

### Query

db.provisioning_transactions.findOne(
  {
    msisdn: "08131000329",
    requestType: "SimChange",
    state: "Failed"
  },
  {
    _id: 0,
    transactionID: 1,
    msisdn: 1,
    requestType: 1,
    state: 1,
    Reason: 1,
    oldIMSI: 1,
    newIMSI: 1,
    initiatedAt: 1,
    completedAt: 1,
    updatedAt: 1,
    "agentDetails.agentID": 1,
    "agentDetails.agentName": 1,
    "agentDetails.channel": 1,
    "agentDetails.dealerID": 1
  }
)
```

### Output

{
  transactionID: 'TXN-2025-00674',
  msisdn: '08131000329',
  requestType: 'SimChange',
  state: 'Failed',
  Reason: 'Request failed newIMSI is already paired with another msisdn',
  agentDetails: {
    agentID: 'AGT-10053',
    agentName: 'Segun Olatunji',
    dealerID: 'DLR-KAN-004',
    channel: 'POS'
  },
  initiatedAt: 2026-04-10T17:36:34.939Z,
  completedAt: null,
  updatedAt: 2026-04-10T17:36:39.939Z,
  oldIMSI: '6213031000329',
  newIMSI: '6213028379022'

### Findings

transactionID: "TXN-2025-00674"
Transaction exists and has a reference number.
The request reached the platform.
Rules out any connectivity issue on the agent side.

state: "Failed"
The platform received and processed the request
and actively rejected it based on a business rule.

Reason: "Request failed newIMSI is already paired with another msisdn"
This is the root cause as recorded by the platform.
The new SIM card the agent scanned already belongs
to another subscriber on the platform.

oldIMSI: "6213031000329"
This is what the agent submitted as the subscriber's
current SIM. This value will be verified against
the HLR in Step 2.

newIMSI: "6213028379022"
This is the SIM card that caused the conflict.
This value will be investigated in Step 3.

completedAt: null
The transaction never completed.
No changes were made to the subscriber's SIM record.
The subscriber's current SIM is still intact.


## STEP 2: Confirm Subscriber Account Status and Verify oldIMSI Against HLR

### Purpose

Now that the transaction is confirmed the next thing is to understand the subscriber behind the MSISDN and verify that the oldIMSI the agent submitted actually matches what the HLR says the subscriber currently has. This step involves two queries run together. The subscribers collection tells us the account-level state and the hlr_profiles collection tells us the network-level state. If the oldIMSI matches the HLR record it confirms the agent correctly identified the subscriber's current SIM and the investigation moves to the newIMSI. If it does not match that becomes a different case entirely — CS-004 Old IMSI Mismatch — with a completely different resolution path. While the primary focus is the SIM swap failure there are other things in the subscriber profile worth noting even if they did not cause this specific failure.

### Query 2A: Subscriber Profile

db.subscribers.findOne(
  { msisdn: "08131000329" },
  {
    _id: 0,
    msisdn: 1,
    customerID: 1,
    accountType: 1,
    status: 1,
    ninStatus: 1,
    eyeballingStatus: 1,
    rejectedSwaps: 1,
    serviceClass: 1,
    region: 1,
    activationDate: 1,
    availableBalance: 1
  }
)


### Output 2A

{
  msisdn: '08131000329',
  customerID: 'DCP100000328',
  accountType: 'MTN GSM PREPAID',
  status: 'Active',
  ninStatus: 'Pending Verification',
  eyeballingStatus: 'COMPLIANT',
  rejectedSwaps: 2,
  activationDate: 2025-02-25T23:00:00.000Z,
  availableBalance: 4896.51,
  serviceClass: '70_MTN SmartRecharge',
  region: 'Benin City'
}

### Query 2B: HLR Profile

db.hlr_profiles.findOne(
  { msisdn: "08131000329" },
  {
    _id: 0,
    msisdn: 1,
    "hlr.imsi": 1,
    "hlr.state": 1,
    "hlr.authD": 1,
    "hlr.hlrNode": 1,
    "hlr.networkAccessMode": 1
  }
)


### Output 2B

{
  msisdn: '08131000329',
  hlr: {
    hlrNode: 'UDC_HLR',
    state: 'CONNECTED',
    authD: 'AVAILABLE',
    networkAccessMode: 'GSM_GPRS',
    imsi: '6213031000329'
  }
}

### Findings

```
status: "Active"
The subscriber's account is not suspended or terminated.
The failure was not caused by account status.

ninStatus: "NIN Not Verified"
This did not cause the current failure but it is a
secondary concern that must be captured in the ticket.
Even after the IMSI conflict is resolved this could
surface as the next barrier if NIN verification is
required to complete the SimChange.

eyeballingStatus: "COMPLIANT"

rejectedSwaps: 2
This subscriber has two previously rejected swap
on their account. This is not their first swap failure.


IMSI Comparison — The Critical Check:

oldIMSI from Step 1   →  6213031000329
HLR current IMSI      →  6213031000329
Result                →  They match

The agent correctly identified the subscriber's current
SIM card. The oldIMSI is not the problem. The HLR also
shows the subscriber is CONNECTED and AVAILABLE on the
network confirming their current SIM is functional.
Since the oldIMSI is confirmed correct the investigation
now moves to the newIMSI.



## STEP 3: Verify The newIMSI and Who It Belongs To

### Purpose

Since the oldIMSI matches the HLR record confirming the agent correctly identified the subscriber's current SIM the investigation now focuses entirely on the newIMSI. The platform said newIMSI 6213017509480 is already paired to another subscriber. The job now is to find out who that subscriber is and confirm whether the IMSI is actually live on the network or an orphaned ghost record. This distinction determines the entire resolution path.

### Query 3A: Find The Owner of The Conflicting newIMSI

db.hlr_profiles.findOne(
  { "hlr.imsi": "6213028379022" },
  {
    _id: 0,
    msisdn: 1,
    "hlr.imsi": 1,
    "hlr.state": 1,
    "hlr.authD": 1,
    "hlr.hlrNode": 1,
    "hlr.networkAccessMode": 1
  }
)


### Output 3A

{
  msisdn: '08061000023',
  hlr: {
    hlrNode: 'UDC_HLR',
    state: 'CONNECTED',
    authD: 'AVAILABLE',
    networkAccessMode: 'GSM_GPRS',
    imsi: '6213028379022'
  }
}

### Findings From 3A

msisdn: "08061000023"
The conflicting newIMSI belongs to this subscriber.
This MSISDN will be checked in Query 3B.

hlr.state: "CONNECTED"
The IMSI is currently live and connected on the network.
First strong indicator the pairing is legitimate
and not orphaned.

hlr.authD: "AVAILABLE"
Authentication is available for this IMSI.
Second strong indicator of legitimate active use.
```

### Query 3B: Confirm The newIMSI Owner Is Active

db.subscribers.findOne(
  { msisdn: "08061000023" },
  {
    _id: 0,
    msisdn: 1,
    customerID: 1,
    status: 1,
    ninStatus: 1,
    eyeballingStatus: 1,
    accountType: 1,
    serviceClass: 1,
    activationDate: 1,
    region: 1
  }
)


### Output 3B
{
  msisdn: '08061000023',
  customerID: 'DCP100000022',
  accountType: 'MTN GSM PREPAID',
  status: 'Active',
  ninStatus: 'Biometric Verified',
  eyeballingStatus: 'COMPLIANT',
  activationDate: 2024-05-18T23:00:00.000Z,
  serviceClass: '37_MTN XtraTime',
  region: 'Enugu'
}


### Findings From 3B

```
status: "Active"
The subscriber who owns the conflicting IMSI is
an active subscriber on the platform.

ninStatus: "Biometric Verified"
eyeballingStatus: "COMPLIANT"
Fully verified and compliant subscriber in good standing.
No reason to suspect their IMSI should be released
or reallocated.

Combined Verdict:

hlr.state: "CONNECTED"    from Query 3A  ✅
status: "Active"          from Query 3B  ✅

The newIMSI 6213028379022 is confirmed as legitimately
in use by an active MTN subscriber



## STEP 4: Findings and Resolution


### Summary of All Findings

STEP 1
Transaction TXN-2025-00674 confirmed as Failed.
Failure reason: newIMSI already paired to another subscriber.
Conflicting newIMSI: 6213028379022
No changes were made to the subscriber's account.

STEP 2
Subscriber account is Active.
oldIMSI submitted by agent matches HLR record.
Agent correctly identified the subscriber's current SIM.
Secondary concerns noted:
NIN Not Verified and Eyeballing PENDING.

STEP 3
Conflicting newIMSI belongs to MSISDN 08061000023.
That subscriber is Active and COMPLIANT.
HLR shows CONNECTED and AVAILABLE.
IMSI is confirmed legitimately in use.


### Root Cause

The physical SIM card handed to agent Segun Olatunji
with newIMSI 6213028379022 is
already registered to and actively in use by another
MTN subscriber (MSISDN 08061000023).


### Resolution

PRIMARY:
Agent must select a completely different
unregistered SIM card from the dealer inventory and
resubmit the SimChange request.
The agent must not retry with newIMSI 6213028379022
under any circumstances.

SECONDARY:
The subscriber must be advised to complete NIN
verification to prevent the NIN Not Verified status
from becoming the next barrier after the swap retry.
