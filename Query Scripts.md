#SCTASK0000001 Query Scripts — SimChange Failed: newIMSI Already Paired With Another MSISDN

These are the MongoDB query scripts used to investigate the SCTASK0000001 case study step by step. Each script targets a specific collection and answers a specific question in the investigation workflow.

---

## Investigation Workflow

```
STEP 1 → provisioning_transactions  Confirm transaction and get failure reason
STEP 2 → subscribers                Confirm subscriber account status
         hlr_profiles               Verify oldIMSI matches HLR
STEP 3 → hlr_profiles               Find owner of conflicting newIMSI
         subscribers                Confirm newIMSI owner is Active
STEP 4 → provisioning_transactions  Post-fix validation after retry
         hlr_profiles               Confirm HLR updated with new IMSI
         subscribers                Confirm subscriber record is intact


## STEP 1: Confirm The Transaction Was Processed By The Platform

### Purpose
Confirm the transaction reached the platform, retrieve the failure state and reason and obtain the oldIMSI and newIMSI values that drive the rest of the investigation.

### Collection
`provisioning_transactions`

### Script

db.provisioning_transactions.findOne(
  {
    msisdn: "08051000002",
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


## STEP 2A: Confirm Subscriber Account Status

### Purpose
Confirm the subscriber's account is Active and note any secondary concerns that could affect future operations even if they did not cause this specific failure.

### Collection
`subscribers`

### Script

db.subscribers.findOne(
  { msisdn: "08051000002" },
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


## STEP 2B: Verify oldIMSI Against HLR

### Purpose
Verify that the oldIMSI the agent submitted matches the IMSI currently registered on the subscriber's HLR profile. This is the critical check that determines whether the investigation continues as CS-001 or branches into CS-004.

### Collection
`hlr_profiles`

### Script

db.hlr_profiles.findOne(
  { msisdn: "08051000002" },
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


## STEP 3A: Find The Owner of The Conflicting newIMSI

### Purpose
Search hlr_profiles using the newIMSI value to find which subscriber the conflicting SIM card belongs to. This query works backwards from the IMSI to find the owner rather than searching by MSISDN.

### Collection
`hlr_profiles`

### Script

db.hlr_profiles.findOne(
  { "hlr.imsi": "6213017509480" },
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


## STEP 3B: Confirm The newIMSI Owner Is Active

### Purpose
Confirm that the subscriber who owns the conflicting newIMSI is an active subscriber on the platform. Combined with Step 3A this determines whether the IMSI pairing is legitimate or orphaned.

### Collection
`subscribers`

### Script


db.subscribers.findOne(
  { msisdn: "08071000087" },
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


### What To Look For


status            Active confirms the subscriber is legitimate.

                  Combined verdict:
                  hlr.state CONNECTED from Step 3A
                  AND status Active from Step 3B
                  = newIMSI is LEGITIMATELY IN USE
                  = Agent must use a different SIM card
               



## Script Reference Summary


STEP     PURPOSE                          COLLECTION                    METHOD
──────   ──────────────────────────────   ───────────────────────────   ─────────
1        Confirm transaction              provisioning_transactions      findOne
2A       Check subscriber status         subscribers                    findOne
2B       Verify oldIMSI against HLR      hlr_profiles                  findOne
3A       Find newIMSI owner              hlr_profiles                  findOne
3B       Confirm newIMSI owner Active    subscribers                    findOne
4A       Confirm successful retry        provisioning_transactions      findOne
4B       Confirm HLR updated             hlr_profiles                  findOne
4C       Confirm subscriber intact       subscribers                    findOne

