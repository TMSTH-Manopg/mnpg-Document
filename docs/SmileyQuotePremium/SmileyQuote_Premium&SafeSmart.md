# Premium SmileyQuote & SafeSmart
## End-to-End Process Flow & Loop Processing Documentation (Detailed + Mermaid)

**Environment:** DEV  
**Technology:** Progress OpenEdge ABL 12.8, Windows Batch, REST API  
**Queue:** `gw_safe.fcamp_fil`  
**API Endpoint:** http://tmwsapid01.tmith.net:8080/soap/wsdl?targetURI=urn:WSA-Safety:Smileyquote  
**Basis:** Source Code supplied by the user. This is a code-based flow, not a runtime test report.

---

## 1. System Overview

ระบบแบ่งเป็น 3 ช่วง:

1. **API Reception:** `SmileyQuote.p` รับ JSON, `WUWSMLCAM.p` สร้าง TXT และ Queue `STATUS=NEW`.
2. **Premium Processing:** Background Worker อ่าน Queue, Validate/Upload Campaign, ส่ง Premium Webhook แล้วเปลี่ยนเป็น `SAFEWAIT` หรือ `ERROR`.
3. **SafeSmart Processing:** Worker รับ `SAFEWAIT`, เตรียมข้อมูลและส่ง REST API แล้วเปลี่ยนเป็น `DONE` หรือ `ERROR`.

Premium Webhook แจ้งผลของ Premium เท่านั้น ไม่ใช่ผลสุดท้ายของ SafeSmart. ทั้งสอง Worker ใช้ Queue Record เดียวกันใน `gw_safe.fcamp_fil`.

## 2. Overall Flow

### 2.1 แผนภาพ End-to-End (Mermaid)

```mermaid
flowchart TD
    A([External System ส่ง Campaign JSON]) --> B[SmileyQuote.p: Parse / Save JSON]
    B --> C[WUWSMLCAM.p: JSON Array → TXT]
    C --> Q[(gw_safe.fcamp_fil: NEW)]
    B --> R[API Response: INPROGRESS]
    R --> T[runBG_Progress.bat]
    T --> U[smlcamcon.r: Connect DB]
    U --> P[WUWSMLPRM.p: Claim NEW → PROC]
    Q --> P
    P --> V{Validate & Upload Premium}
    V -->|Fail| E1[Premium Campaign Error]
    V -->|Pass| DB[(stat.campaign_fil / pmuwd132)]
    DB --> W[WUWSMLRES.p: Premium Webhook]
    E1 --> W
    W --> H{Premium success?}
    H -->|No| X[(Queue: ERROR)]
    H -->|Yes| S[(Queue: SAFEWAIT)]
    S --> BAT[runBG_Safesmart.bat]
    BAT --> WK[WUWSAFWORKER.p: SAFEWAIT → SAFEPROC]
    WK --> M[WUWSAFM.p: Prepare / Group / JSON / POST]
    M --> Z{All groups and parameter step successful?}
    Z -->|Yes| D[(Queue: DONE)]
    Z -->|No| X
    classDef premium fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef safe fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef error fill:#fee2e2,stroke:#dc2626,color:#111827
    class B,C,P,V,W,DB premium
    class WK,M,Z,S,D safe
    class X,E1 error
```

**การอ่านแผนภาพ:** สีน้ำเงิน = Premium, สีเขียว = SafeSmart, สีแดง = Error. เส้นเชื่อม API Response กับ Batch แสดงลำดับคำสั่งในโปรแกรม ไม่รับประกันว่า Client ได้รับ Response แล้วก่อน Batch เริ่ม.

### 2.2 Sequence Diagram: การเรียกข้ามโปรแกรม

```mermaid
sequenceDiagram
    autonumber
    participant Client as External API Client
    participant Entry as SmileyQuote.p
    participant File as WUWSMLCAM.p
    participant Queue as gw_safe.fcamp_fil
    participant Prem as WUWSMLPRM.p
    participant Hook as WUWSMLRES.p
    participant SafeW as WUWSAFWORKER.p
    participant Safe as WUWSAFM.p
    participant API as SafeSmart REST API
    Client->>Entry: JSON Request
    Entry->>File: PublishID + JSON
    File->>Queue: CREATE STATUS=NEW, FILE=...
    File-->>Entry: FileRef
    Entry-->>Client: INPROGRESS (API output)
    Note over Entry,Prem: Trigger runBG_Progress.bat / smlcamcon.r asynchronously
    Prem->>Queue: Claim NEW → PROC
    Prem->>Prem: Import TXT, validate, upload
    Prem->>Hook: Premium result + tFile
    Hook-->>Client: POST Premium Webhook (separate callback)
    alt Premium failed
        Prem->>Queue: PROC → ERROR
    else Premium succeeded
        Prem->>Queue: PROC → SAFEWAIT
        Note over Prem,SafeW: Trigger runBG_Safesmart.bat asynchronously
        SafeW->>Queue: Claim SAFEWAIT → SAFEPROC
        SafeW->>Safe: CampName + PublishID
        loop Each distinct KeyID
            Safe->>API: POST campaigndetail[]
            API-->>Safe: Status / Message / ErrorList
        end
        alt All SafeSmart steps succeeded
            SafeW->>Queue: SAFEPROC → DONE
        else Failure
            SafeW->>Queue: SAFEPROC → ERROR
        end
    end
```


```text
External JSON Request
  -> SmileyQuote.p
  -> WUWSMLCAM.p: JSON -> TXT; fcamp_fil STATUS=NEW
  -> API response INPROGRESS; trigger runBG_Progress.bat (NO-WAIT)
  -> smlcamcon.r: connect databases; run WUWSMLPRM.p
  -> Premium Queue: NEW -> PROC
     -> ProcessCampaignFile: import TXT; PdChkDataFile
        -> Validation error: PdOutputErrFile; Premium FAILED
        -> Valid: PdUploadFile -> campaign_fil / pmuwd132 / caccount / cmodel_fil
     -> WUWSMLRES.p: Premium Webhook (SUCCESS / FAILED)
     -> Premium error: ERROR
     -> Premium success: SAFEWAIT; trigger runBG_Safesmart.bat
  -> WUWSAFWORKER.r: SAFEWAIT -> SAFEPROC
     -> WUWSAFM.p
        -> stat.campaign_fil -> ctxstat.motcamp
        -> stat.pmuwd132 -> ctxstat.pmuwd132
        -> clear and rebuild wsvint.motcamp
        -> unique KeyIDs -> JSON campaigndetail[] -> SafeSmart REST API
        -> all successful: PDSetCampaign -> ctxstat.poltyp_fil
     -> SafeSmart success: DONE; failure: ERROR
```

> `SmileyQuote.p` constructs its response before issuing `OS-COMMAND NO-WAIT`, but this does not guarantee that the client has already received the response before the BAT starts.

## 3. Program Inventory

| Area | Program | Purpose |
|---|---|---|
| API | `SmileyQuote.p` | API entry, JSON/log, response, background trigger |
| API | `WUWSMLCAM.p` | JSON detail mapping, TXT export, queue creation |
| Premium | `runBG_Progress.bat` | Launch OpenEdge batch `smlcamcon.r` |
| Premium | `smlcamcon.p` | Database connections and call `WUWSMLPRM.p` |
| Premium | `WUWSMLPRM.p` | Queue claim, file validation, database upload, handover |
| Premium | `WUWSMLPRM.i` | `tFile` temp-table and shared variables |
| Premium | `WUWSMLRES.p` | Premium result webhook |
| SafeSmart | `runBG_Safesmart.bat` | Launch `WUWSAFWORKER.r` |
| SafeSmart | `WUWSAFWORKER.p` | Queue claim, SafeSmart call, final status |
| SafeSmart | `WUWSAFM.p` | Data preparation, grouping, JSON and API |
| Legacy | `WUWTSAFM.p` | Alternative older SafeSmart transfer flow; not called by current worker |

---

# PART A: PREMIUM PROCESSING

## 4. `SmileyQuote.p`: API Entry

**Input:** LONGCHAR `json`. **Output:** LONGCHAR `jsonRS`.

1. Parse `publishCampaignID` and `publishCampaignRefer`.
2. Save original JSON in `D:\smileyquote\Log\API_Premium_Json\` and write API log.
3. Connect `gw_safe` and call `WUW\WUWSMLCAM.p` with PublishID and JSON.
4. Construct response `Status=INPROGRESS` and `FileRef`, or `ERROR` on connection failure.
5. Disconnect, trigger `D:\smileyquote\Batch\runBG_Progress.bat` with `OS-COMMAND NO-WAIT`, and log trigger.

**Loop:** None. **Caveat:** Batch is triggered even after database connection failure because trigger is outside the connection branch. A response of `INPROGRESS` does not prove file creation succeeded.

## 5. `WUWSMLCAM.p`: JSON to TXT and Queue

**Input:** `publishID`, `ipJson`; **Output:** `outFile`.

1. Parse root metadata and `CampaignDetail` array.
2. `DO i = 1 TO oArray:Length`: create one `ttSmileyRequestList` record per JSON item and map Campaign fields.
3. Create `D:\smileyquote\YYYY\MM\` directory.
4. `FOR EACH ttSmileyRequestList`: export pipe-delimited TXT, one row per record.
5. Create **one** `gw_safe.fcamp_fil` queue record with `Remark1=FILE=<full path>`, `Remark3=STATUS=NEW`, `Remark4=PROC=CAMPAIGN`, `Remark5=<CampaignRefer>`.

**Important:** `CampName` is set from `nv_CampaignCode`, which is overwritten on each JSON iteration, so it represents the last mapped CampaignCode. `ListNo = INT(oItem)` is a potential conversion error. No active duplicate Queue check is present.

## 6. `runBG_Progress.bat` and `smlcamcon.p`

The BAT launches `D:\DLC128\bin\_progres.exe -b` with `PROGR128.ini`, `WSdmy.pf`, and startup `WUW\smlcamcon.r`. It has no loop. It logs start/end and captures `%ERRORLEVEL%`.

`smlcamcon.p` connects `sicsyac`, `siccl`, `sicuw`, `stat`, `gw_safe`, `ctxstat`, and `wsvint`, then checks only the first five as required. If those five are connected, it runs `WUW\WUWSMLPRM.p NO-ERROR`; otherwise it logs connection failure and exits after disconnecting. There is no retry loop in the connector.

**BAT issue:** `runBG_Progress.bat` has a final command continuation followed by `D:\smileyquote\Log\smlcamcon.log 2>&1` without a `>` or `>>` redirect operator. Check/fix stdout redirection. The SafeSmart BAT uses `>` and may overwrite its initial log lines; use `>>` if cumulative logging is desired.

## 7. `WUWSMLPRM.p`: Premium Background Worker

### 7.0 Premium Worker Decision Flow

```mermaid
flowchart TD
    A([FOR EACH Queue: NEW / CAMPAIGN]) --> B{EXCLUSIVE-LOCK obtained and still NEW?}
    B -->|No| SKIP[Log SKIP / NEXT Queue]
    B -->|Yes| C[Set PROC]
    C --> D{Remark1 has FILE path and file exists?}
    D -->|No| ERR[Set lCampaignError]
    D -->|Yes| F[ProcessCampaignFile]
    F --> G{Import / validation / upload success?}
    G -->|No| ERR
    G -->|Yes| OK[Campaign success]
    ERR --> WEB[WUWSMLRES.p: FAILED callback]
    OK --> WEBS[WUWSMLRES.p: SUCCESS callback]
    WEB --> E[(STATUS=ERROR)]
    WEBS --> H[(STATUS=SAFEWAIT)]
    H --> I[StartSafeSmartWorker: NO-WAIT]
    I --> NEXT([Next Queue])
    E --> NEXT
    SKIP --> NEXT
```

**ข้อควรจำ:** การส่ง Webhook ล้มเหลวไม่เปลี่ยนผล `lCampaignError` โดยตรง ดังนั้นเส้นทาง Campaign success ยังสามารถไป `SAFEWAIT` ได้.



**Main queue loop:**

```progress
FOR EACH bfQueueLoop
  WHERE bfQueueLoop.Remark3 = "STATUS=NEW"
    AND bfQueueLoop.Remark4 = "PROC=CAMPAIGN" NO-LOCK:
```

For each queue record:

1. Reset campaign variables and `EMPTY TEMP-TABLE tFile`.
2. Claim by `RECID` with `EXCLUSIVE-LOCK NO-WAIT`, recheck `NEW`, then commit `STATUS=PROC`. If claim fails, `NEXT` queue.
3. Extract TXT path from `Remark1`, verify file exists.
4. Call `ProcessCampaignFile`; catch Campaign processing errors.
5. Call `WUWSMLRES.p` **before** SafeSmart processing, passing `tFile` and Campaign error flag.
6. Change queue from `PROC` to `ERROR` on Campaign failure, otherwise `SAFEWAIT`, regardless of webhook failure.
7. If `SAFEWAIT`, call `StartSafeSmartWorker` to launch `runBG_Safesmart.bat` asynchronously.
8. On unexpected error after claim, attempt to update `STATUS=ERROR`.

### 7.1 `ProcessCampaignFile`: TXT import loop

```progress
REPEAT ON ENDKEY UNDO, LEAVE ON ERROR UNDO, THROW:
  CREATE tFile.
  IMPORT STREAM nfile DELIMITER "|" tFile.
  /* normalize discount values and vehicle measurements */
  RUN PdChkDataFile.
  IF TRIM(tFile.remark) <> "" THEN DO:
    plError = TRUE.
    LEAVE.
  END.
END.
IF NOT plError THEN RUN PdUploadFile.
```

Reads one TXT row into `tFile` per iteration. **Validation stops on the first invalid row**; it does not collect all file errors. Review EOF/import behavior, because `CREATE tFile` precedes `IMPORT`.

### 7.2 `PdChkDataFile`: Validation

Checks vehicle usage not blank, DriverName/DriverNo consistency, CCTV discount >= 5%, nonblank Pack+Sclass, and M.V.31 Garage condition when applicable. Invalid records populate `tFile.remark` and call `PdOutputErrFile`, writing an error TXT.

### 7.3 `PdUploadFile`: Upload loop

```progress
FOR EACH tFile WHERE tFile.polmst <> "" NO-LOCK:
  RUN ResetCampaignRecordVariables.
  RUN PdAddCampaign.
  RUN PdAddCampAccount.
  RUN PdAddCampModel.
END.
```

| Procedure | Database target | Behavior |
|---|---|---|
| `PdAddCampaign` / `PdUpdCampiagn` | `stat.campaign_fil` | Find matching campaign; create or update fields |
| `PdAddPmuwd132` -> `PdCParaUwd132` -> `PdCGenpmUwd132` -> `PdCpmUwd13202` | `stat.pmuwd132` | Generate conditional premium components; create missing item rows |
| `PdAddCampAccount` | `caccount` | Create/update ALL account |
| `PdAddCampModel` | `cmodel_fil` | Create make/model row if missing |

Premium components include BASE, USE, ENG, driver, year, SI, BI/PD, PA 411-414, medical, bail, deductibles, FLET, NCB, DSPC, staff, claim load, EV charger/battery and dealer garage 31. `PdCGenpmUwd132` is a sequence of conditional procedure calls rather than an explicit record loop. `PdCpmUwd13202` does **not** update existing `stat.pmuwd132` items.

### 7.4 `WUWSMLPRM.i`

Defines the `tFile` structure for Campaign import, validation, upload and webhook; also declares numerous shared premium calculation variables. It has **no processing loop**. Resetting shared values between records is important to avoid cross-record contamination.

## 8. `WUWSMLRES.p`: Premium Webhook

1. Load `API_URL`, `API_ENDPOINT`, `API_KEY` via `AppSetting\appConfig.p`.
2. Validate numeric `publishKeyID`.
3. Build JSON `{publishKeyID, CampaignRefer, Status, items}`. On success: `Status=SUCCESS`, `items=[]`. On failure: `Status=FAILED`, loop through `tFile` rows with nonblank `remark` to add error items.
4. Save webhook JSON and POST using `System.Net.WebClient`, UTF-8, TLS 1.2, APIM subscription key.
5. Retry up to **3** attempts with 2-second pauses between failed attempts; log request/response/errors.

HTTP transport success is treated as webhook success without requiring a business-success response field. Webhook failure does not automatically prevent Premium queue handover to `SAFEWAIT`.

---

# PART B: SAFESMART PROCESSING

## 9. `runBG_Safesmart.bat` and `WUWSAFWORKER.p`

The BAT launches `D:\DLC128\bin\_progres.exe -b` with startup `WUW\WUWSAFWORKER.r`. It has no loop; the worker performs queue iteration.

**Worker queue loop:**

```progress
FOR EACH bfSafeLoop
  WHERE bfSafeLoop.Remark3 = "STATUS=SAFEWAIT"
    AND bfSafeLoop.Remark4 = "PROC=CAMPAIGN" NO-LOCK:
```

For each record:

1. Claim with `EXCLUSIVE-LOCK NO-WAIT`, recheck state, update `SAFEWAIT -> SAFEPROC`.
2. Read and validate `CampCode` (PublishID) and `CampName` (Campaign Code).
3. Call `WUW\WUWSAFM.p(CampName, PublishID, OUTPUT success, OUTPUT message)`.
4. Commit `SAFEPROC -> DONE` if success, otherwise `SAFEPROC -> ERROR`.
5. On unexpected error after claim, attempt `STATUS=ERROR` without overwriting a status already changed by another worker.

**Dependency:** `WUWSAFWORKER.p` checks that `gw_safe` is already connected but does not connect it itself. Required database connections must be supplied by startup parameters/session configuration.

## 10. `WUWSAFM.p`: Main SafeSmart Flow

### 10.0 SafeSmart Data Pipeline (Mermaid)

```mermaid
flowchart TD
    A[(stat.campaign_fil)] --> B[Step 0: PDAssignMotCmp01]
    B --> C[(ctxstat.motcamp)]
    P[(stat.pmuwd132)] --> CP[PDpmuwd132New]
    CP --> D[(ctxstat.pmuwd132)]
    C --> E[Step 1: Clear old wsvint rows]
    E --> F[Step 2: Transfer by covcod]
    F --> G{covcod = 1?}
    G -->|Yes| H[Create one-to-one policy]
    G -->|No| I[Find group duplicate]
    I -->|Not found| J[Create group row]
    I -->|Found| K[Update existing group row]
    H --> W[(wsvint.motcamp)]
    J --> W
    K --> W
    W --> L[Step 3: Unique ttSafeSmartKey]
    L --> M[Step 4: FOR EACH KeyID]
    M --> N[PDBuildSafeSmartJson]
    N --> O[PDPostSafeSmartRestAPI]
    O --> Q{Any errors?}
    Q -->|Yes| X[Return failure]
    Q -->|No; at least one success| R[PDSetCampaign]
    R --> S[(ctxstat.poltyp_fil)]
    S --> T[Return success if no detected error]
```



```text
Step 0: stat.campaign_fil -> ctxstat.motcamp
        + stat.pmuwd132 -> ctxstat.pmuwd132
Step 1: delete existing wsvint.motcamp for Campaign
Step 2: ctxstat.motcamp -> wsvint.motcamp (coverage grouping)
Step 3: collect distinct KeyIDs into ttSafeSmartKey
Step 4: for each KeyID build JSON and POST SafeSmart REST API
Final: if all batches succeeded, PDSetCampaign
```

### 10.1 Step 0: Prepare `ctxstat.motcamp`

`FOR EACH stat.campaign_fil WHERE camcod = pcCampCode NO-LOCK`:

- Find `ctxstat.motcamp` by PolicyMaster and Campaign Code, using `EXCLUSIVE-LOCK NO-WAIT`.
- Create if absent; otherwise update. Locked records are logged and set preparation error.
- Run `PDAssignMotCmp01`, `PDAssignUseAttachCCTV`, `PDpmuwd132New`.
- Generate KeyID prefix: normalized Campaign Code + date + PublishID + `_`, followed by group number.
- Advance group number after **300** source records (according to `n_cnt`).

`PDAssignMotCmp01` maps Campaign, vehicle, coverage, driver, premium, discount, EV and dates from `stat.campaign_fil` to `ctxstat.motcamp`. It converts zero coverages to display strings such as `ไม่คุ้มครอง` or `-`, computes discount totals, and sets SafeSmart `effectivedate` to processing date and `expirydate` to `99990101`.

`PDAssignUseAttachCCTV` enriches vehicle-use Thai/English labels, attachment text, CCTV description and discount text using master tables.

`PDpmuwd132New` deletes existing `ctxstat.pmuwd132` for the current Campaign+Policy and copies matching `stat.pmuwd132` records, extracting benefit `31` premium/rate values.

### 10.2 Step 1: Clear transfer staging

`FOR EACH wsvint.motcamp WHERE camcod = pcCampCode: DELETE ... END.`

Removes all existing staging records for that Campaign before rebuilding. A later failure can leave staging incomplete; there is no explicit whole-process rollback spanning the API call.

### 10.3 Step 2: Transfer and group

`FOR EACH ctxstat.motcamp WHERE camcod = pcCampCode AND keyid BEGINS cBatchPrefix NO-LOCK`:

- **`covcod = "1"`:** create one `wsvint.motcamp` row for each source PolicyMaster.
- **Other coverage:** group using Campaign Code, Sclass, MakeYear, Min/Max SI and Min/Max CST. Create if absent; **update existing group** if duplicate, clearing Make/Model in either case.
- `AssignWsvintFromCtxstat` performs common field mapping, including premium sign changes for selected discounts.

Group duplicate updates may overwrite earlier group data, including its KeyID.

### 10.4 Step 3: Unique KeyID collection

`FOR EACH wsvint.motcamp` with matching Campaign and nonblank KeyID; insert into unique-indexed `ttSafeSmartKey` only if not already present.

### 10.5 Step 4: KeyID API loop

```progress
FOR EACH ttSafeSmartKey NO-LOCK:
  RUN PDBuildSafeSmartJson(...).
  IF build failed OR record count = 0 THEN DO:
    iSendError = iSendError + 1.
    NEXT.
  END.
  RUN PDPostSafeSmartRestAPI(...).
  IF API success THEN iSendSuccess = iSendSuccess + 1.
  ELSE iSendError = iSendError + 1.
END.
```

One KeyID produces one logical JSON request, potentially retried by the HTTP procedure. Source group size is 300, but actual payload record counts can differ after grouping.

**Result conditions:** zero successes -> error; any failed group -> error; at least one success and zero failures -> call `PDSetCampaign`. A successful `PDSetCampaign` call as judged by `NO-ERROR` yields overall `plSuccess=TRUE`. Some internal business failures may only be logged, so a `DONE` queue status does not prove downstream business completion.

## 11. `PDBuildSafeSmartJson`

Loops through `wsvint.motcamp` rows for `pcCampCode + pcKeyId`, maps each to one JSON object and builds:

```json
{
  "campaigndetail": [
    {
      "Statusdata": "Add",
      "CampaignCode": "EXAMPLE_CAMPAIGN",
      "PolicyMaster": "EXAMPLE_POLICY",
      "CoverTypeCode": "1"
    }
  ]
}
```

*Example values and abbreviated fields are illustrative.* Full mapping includes vehicle, coverage, driver, PA, premiums, discounts, plan/promotion, effective/expiry, EV charger/battery and benefit 31. Returns error if no records, otherwise saves a JSON file in `D:\smileyquote\Log\API_Safesmart_Json\` and returns status/record count.

## 12. `PDPostSafeSmartRestAPI`

Uses `System.Net.WebClient` POST with JSON UTF-8 and TLS 1.2. `DO iRetry = 1 TO 3` creates a new WebClient per attempt:

- JSON response `Status=SUCCESS`: success and leave retry loop.
- Business error response: log `Status`, `Message` and each `ErrorList` item; stop retrying.
- HTTP/runtime error: log, wait 2 seconds before the next attempt.
- Invalid JSON response: error, no further attempt in the current logic.

The final generic error message may say “failed after 3 retries” even when the loop exited earlier on a business error. Retry after a network timeout can duplicate a request if the remote system processed the first attempt.

## 13. `PDSetCampaign`

Iterates `ctxstat.poltyp_fil` to determine the next numeric `poltyp`, then creates or updates Campaign parameter fields (`poldes`, `pode_t`, `ptsoft`, `cdmon`, `dept`). The maximum-plus-one pattern is susceptible to concurrent allocation races. Some branches log a business failure without raising an ABL error.

---

# PART C: SHARED STATUS, DATA AND OPERATIONS

## 14. Queue Status Transitions

### 14.1 State Diagram

```mermaid
stateDiagram-v2
    [*] --> NEW: WUWSMLCAM creates queue
    NEW --> PROC: Premium claim succeeds
    NEW --> NEW: Claim skipped / locked
    PROC --> ERROR: Premium error
    PROC --> SAFEWAIT: Premium success
    SAFEWAIT --> SAFEPROC: SafeSmart claim succeeds
    SAFEWAIT --> SAFEWAIT: Claim skipped / locked
    SAFEPROC --> DONE: SafeSmart success
    SAFEPROC --> ERROR: SafeSmart error
    DONE --> [*]
    ERROR --> [*]
    note right of PROC
      May remain stuck if worker crashes
    end note
    note right of SAFEPROC
      May remain stuck if worker crashes
    end note
```



| Current | Event | Next | Owner |
|---|---|---|---|
| NEW | Premium claim succeeds | PROC | `WUWSMLPRM.p` |
| NEW | Claim fails | NEW | `WUWSMLPRM.p` |
| PROC | Premium processing fails | ERROR | `WUWSMLPRM.p` |
| PROC | Premium processing succeeds | SAFEWAIT | `WUWSMLPRM.p` |
| SAFEWAIT | SafeSmart claim succeeds | SAFEPROC | `WUWSAFWORKER.p` |
| SAFEWAIT | Claim fails | SAFEWAIT | `WUWSAFWORKER.p` |
| SAFEPROC | SafeSmart succeeds | DONE | `WUWSAFWORKER.p` |
| SAFEPROC | SafeSmart fails | ERROR | `WUWSAFWORKER.p` |

**Queue fields:** `Remark1=FILE=<path>`, `Remark3=STATUS=<state>`, `Remark4=PROC=CAMPAIGN`, `Remark5=<CampaignRefer>`. There is no dedicated recovery loop for jobs stuck in `PROC` or `SAFEPROC`.

## 15. Database Flow

| Stage | Source | Destination | Operation |
|---|---|---|---|
| API intake | JSON CampaignDetail | TXT + `gw_safe.fcamp_fil` | Export + queue create |
| Premium upload | TXT / `tFile` | `stat.campaign_fil` | Create/update |
| Premium detail | Premium components | `stat.pmuwd132` | Create if absent |
| Premium account/model | `tFile` | `caccount`, `cmodel_fil` | Create/update as coded |
| SafeSmart preparation | `stat.campaign_fil` | `ctxstat.motcamp` | Create/update |
| SafeSmart detail | `stat.pmuwd132` | `ctxstat.pmuwd132` | Delete/recreate |
| SafeSmart transfer | `ctxstat.motcamp` | `wsvint.motcamp` | Delete/rebuild/group |
| SafeSmart API | `wsvint.motcamp` | REST API | JSON POST by KeyID |
| Campaign parameter | SafeSmart success | `ctxstat.poltyp_fil` | Create/update |

## 16. Loop Processing Matrix

| Program / Procedure | Loop | Purpose |
|---|---|---|
| `WUWSMLCAM.p` | `DO i = 1 TO oArray:Length` | JSON detail mapping |
| `WUWSMLCAM.p` | `FOR EACH ttSmileyRequestList` | TXT export |
| `WUWSMLPRM.p` | `FOR EACH bfQueueLoop` | Premium queue |
| `ProcessCampaignFile` | `REPEAT` | TXT import and validation |
| `PdUploadFile` | `FOR EACH tFile` | Campaign upload |
| `PdCGenpmUwd132` | Conditional calls | Premium components |
| `WUWSMLRES.p` | `FOR EACH tFile` | Webhook error items |
| `WUWSMLRES.p` | `DO iRetry = 1 TO 3` | Webhook retry |
| `WUWSAFWORKER.p` | `FOR EACH bfSafeLoop` | SafeSmart queue |
| `WUWSAFM.p` Step 0 | `FOR EACH stat.campaign_fil` | Prepare ctxstat |
| `PDpmuwd132New` | Two `FOR EACH` loops | Delete/copy premium detail |
| `WUWSAFM.p` Step 1 | `FOR EACH wsvint.motcamp` | Clear staging |
| `WUWSAFM.p` Step 2 | `FOR EACH ctxstat.motcamp` | Transfer/group |
| `WUWSAFM.p` Step 3 | `FOR EACH wsvint.motcamp` | Unique KeyID collection |
| `WUWSAFM.p` Step 4 | `FOR EACH ttSafeSmartKey` | JSON + API per group |
| `PDBuildSafeSmartJson` | `FOR EACH wsvint.motcamp` | JSON detail items |
| `PDPostSafeSmartRestAPI` | Retry 1..3 | HTTP retry |
| `PDPostSafeSmartRestAPI` | ErrorList 1..Length | Error logging |
| `PDSetCampaign` | `FOR EACH ctxstat.poltyp_fil` | Next parameter number |

## 17. Error Handling and Risks

| Risk | Current behavior / impact |
|---|---|
| API DB failure | Error response but background BAT still triggered |
| Duplicate request | `WUWSMLCAM.p` creates a queue record without active duplicate check |
| First validation error | Stops TXT import; later invalid rows not reported |
| Premium upload partial failure | Multi-table writes require careful transaction review |
| Webhook failure | Logged, but successful Premium can still move to SAFEWAIT |
| Multiple workers | Exclusive locks and state rechecks protect individual queue claims |
| Worker crash after claim | Queue may remain PROC/SAFEPROC; no stale-job recovery shown |
| SafeSmart staging delete | Failure after delete may leave incomplete transfer data |
| Group duplicates | Current flow updates existing group, unlike legacy skip |
| Partial SafeSmart API success | Entire SafeSmart job marked ERROR despite successful groups |
| Per-KeyID persistence | Current `WUWSAFM.p` does not persist API success to `wsvint.TransFlag` |
| Retry duplication | A timeout can cause a previously processed request to be resent |
| Parameter allocation | `MAX+1` approach may race between workers |
| Batch logs | Premium redirect syntax issue; SafeSmart `>` overwrites prior log content |

## 18. Legacy Alternative: `WUWTSAFM.p`

This source is **not on the current `WUWSAFWORKER.p -> WUWSAFM.p` call path**. It uses a different approach:

- Prepares `ctxstat.motcamp` primarily for new records rather than updating matching ones.
- Advances KeyID after **more than 500** records (not 300).
- For duplicate grouped policies, **skips** the later record instead of updating the group.
- Sends SafeSmart per `wsvint.motcamp` row through `PDSendSafeSmartAPIFromWsvint` and tracks `TransFlag` per row.
- The called `PDSendSafeSmartAPIFromWsvint` implementation was not provided; its exact retry behavior is not verified.

Do not combine Legacy and Current behavior into a single runtime flow without confirming which startup program is deployed.

## 19. Worked Example

Assume one request contains 750 valid CampaignDetail rows, all pass validation and there are no grouped duplicates:

1. `WUWSMLCAM.p`: 750 temp-table rows, 750 TXT lines, one queue record `NEW`.
2. Premium worker: claim `PROC`, import/validate 750 rows, upload eligible `polmst` records, send one Premium Webhook, set `SAFEWAIT`.
3. SafeSmart worker: claim `SAFEPROC`, prepare 750 source rows, group into KeyID batches of 300/300/150.
4. Build/send up to three distinct KeyID requests in this simplified no-duplicate case.
5. If all API groups and `PDSetCampaign` succeed, queue becomes `DONE`; otherwise `ERROR`.

**Example is illustrative, not a runtime count:** actual transfer rows and KeyID count depend on the database records and grouping conditions.

## 20. Final Summary

- **Premium scope:** API JSON -> Campaign TXT -> `gw_safe` queue -> validation -> `stat` premium data -> webhook -> `SAFEWAIT`/`ERROR`.
- **SafeSmart scope:** `SAFEWAIT` queue -> `ctxstat` preparation -> `wsvint` grouping -> JSON by KeyID -> REST API -> parameter -> `DONE`/`ERROR`.
- **Key distinction:** Premium `SUCCESS` webhook does not mean SafeSmart `DONE`. The final queue status represents the worker's recorded result, not an independent verification of all downstream business effects.

---

*Document generated from the supplied Source Code. No runtime execution, database inspection or API integration test was performed.*


# PART D: OPERATIONAL REFERENCE & DETAILED WALKTHROUGH

## 21. Program Call Tree แบบแยก Premium และ SafeSmart

### 21.1 Premium

```text
SmileyQuote.p
├── WUW/WUWSMLCAM.p
│   ├── DO CampaignDetail[] -> ttSmileyRequestList
│   ├── FOR EACH ttSmileyRequestList -> TXT
│   └── CREATE gw_safe.fcamp_fil (NEW)
└── OS-COMMAND NO-WAIT runBG_Progress.bat
    └── _progres.exe -p smlcamcon.r
        └── smlcamcon.p
            └── WUW/WUWSMLPRM.p
                ├── FOR EACH fcamp_fil NEW
                ├── ProcessCampaignFile
                │   ├── REPEAT IMPORT tFile
                │   ├── PdChkDataFile -> PdOutputErrFile (on error)
                │   └── PdUploadFile
                │       ├── PdAddCampaign -> PdUpdCampiagn
                │       │   └── PdAddPmuwd132
                │       │       ├── PdCParaUwd132
                │       │       │   ├── PDGenCodeDriver
                │       │       │   └── PdC01ParaUwd132
                │       │       └── PdCGenpmUwd132 -> PdCpmUwd13202 (repeated)
                │       ├── PdAddCampAccount
                │       └── PdAddCampModel
                ├── WUW/WUWSMLRES.p -> publishpremium_Response (retry 3)
                └── StartSafeSmartWorker (if SAFEWAIT)
```

### 21.2 SafeSmart

```text
runBG_Safesmart.bat
└── _progres.exe -p WUWSAFWORKER.r
    └── WUWSAFWORKER.p
        └── FOR EACH fcamp_fil SAFEWAIT
            └── WUW/WUWSAFM.p
                ├── FOR EACH stat.campaign_fil
                │   ├── PDAssignMotCmp01
                │   ├── PDAssignUseAttachCCTV
                │   └── PDpmuwd132New
                ├── FOR EACH wsvint.motcamp -> DELETE
                ├── FOR EACH ctxstat.motcamp
                │   └── AssignWsvintFromCtxstat (create/update group)
                ├── FOR EACH wsvint.motcamp -> unique ttSafeSmartKey
                ├── FOR EACH ttSafeSmartKey
                │   ├── PDBuildSafeSmartJson
                │   └── PDPostSafeSmartRestAPI (retry 3)
                └── PDSetCampaign (all KeyIDs successful)
```

## 22. Loop Card: Input, Exit, ผลข้างเคียง

| Loop | เริ่มจาก | จบรอบเมื่อ | Side effect / Output |
|---|---|---|---|
| JSON detail | `CampaignDetail[]` | ครบ array | `ttSmileyRequestList` เพิ่มหนึ่งแถวต่อ item |
| TXT export | `ttSmileyRequestList` | ครบ temp-table | TXT เพิ่มหนึ่งบรรทัดต่อแถว |
| Premium Queue | `fcamp_fil NEW` | หมดรายการที่อ่านได้ | Claim, Upload, Webhook, handover |
| TXT import | TXT input stream | EOF หรือ Validation Error | `tFile` และ error TXT |
| Premium Upload | `tFile` with `polmst <> ""` | ครบแถวที่เข้าเงื่อนไข | `stat` / account / model writes |
| Premium Webhook retry | POST callback | HTTP success หรือครบ 3 attempts | Webhook logs and output success flag |
| SafeSmart Queue | `fcamp_fil SAFEWAIT` | หมดรายการที่อ่านได้ | Claim and final status |
| ctxstat preparation | `stat.campaign_fil` for Campaign | ครบ source rows | `ctxstat.motcamp` and detail |
| staging clear | `wsvint.motcamp` for Campaign | ครบ existing rows | Delete staging |
| staging transfer | `ctxstat.motcamp` matching batch prefix | ครบ source rows | Create/update `wsvint.motcamp` |
| unique key | `wsvint.motcamp` for Campaign | ครบ staging rows | `ttSafeSmartKey` |
| KeyID API | `ttSafeSmartKey` | ครบ keys | Build/POST and success/error counters |
| JSON detail | `wsvint.motcamp` for KeyID | ครบ rows | `campaigndetail[]` |
| REST retry | POST SafeSmart | Success, business error, invalid JSON or max attempts | HTTP result / ErrorList logs |

## 23. Payload และ File Lineage

```mermaid
flowchart LR
    J[Inbound JSON] --> JLOG[Original JSON log]
    J --> TT[ttSmileyRequestList]
    TT --> TXT[CampaignID_...txt]
    TXT --> TF[tFile]
    TF --> ST[(stat.campaign_fil)]
    TF --> EH[Webhook error items]
    EH --> HJSON[Webhook JSON log]
    ST --> CT[(ctxstat.motcamp)]
    CT --> WS[(wsvint.motcamp)]
    WS --> SJ[SafeSmart JSON per KeyID]
    SJ --> API[SafeSmart REST API]
    API --> SR[SafeSmart response JSON log]
```

### File และ Log Paths ที่ใช้จริง

| Source | Path / Pattern | ความหมาย |
|---|---|---|
| `SmileyQuote.p` | `D:\smileyquote\Log\API_Premium_Json\JsonID_<PublishID>_...json` | Original inbound JSON |
| `WUWSMLCAM.p` | `D:\smileyquote\YYYY\MM\CampaignID_<PublishID>_...txt` | Premium TXT |
| `WUWSMLPRM.p` | `D:\smileyquote\Log\03_Process_WUWSMLPRM\...log` | Premium worker step logs |
| `WUWSMLRES.p` | `D:\smileyquote\Log\API_WebHook_Json\...json` | Premium webhook payload |
| `WUWSMLRES.p` | `D:\smileyquote\Log\05_Process_APIHook\05_WebHOOK_ERROR.log` | Webhook errors |
| `WUWSAFWORKER.p` | `D:\smileyquote\Log\04_Process_WUWSAFWORKER\...log` | SafeSmart queue logs |
| `WUWSAFM.p` | `D:\smileyquote\Log\04_Process_WUWSAFM\...log` | SafeSmart process logs |
| `WUWSAFM.p` | `D:\smileyquote\Log\API_Safesmart_Json\<PublishID>_<KeyID>_Tranfer.json` | SafeSmart outbound JSON |
| `WUWSAFM.p` | `D:\smileyquote\Log\API_Safesmart_Json\<PublishID>_<KeyID>_Response.json` | SafeSmart API response |

## 24. Operational Troubleshooting: ตรวจตามสถานะ

| Queue Remark3 | จุดตรวจสอบแรก | สิ่งที่ต้องแยกให้ออก |
|---|---|---|
| `STATUS=NEW` | `smlcamcon.log`, connection log, `WUWSMLPRM` log | Batch ไม่เริ่ม, DB ไม่ครบ, Queue ถูก lock หรือยังไม่ได้ claim |
| `STATUS=PROC` | Premium worker log + TXT path in `Remark1` | Worker กำลังทำงานจริง หรือค้างหลัง crash |
| `STATUS=ERROR` | Premium/SafeSmart logs และ last successful stage | Error มาจาก Phase ไหน เพราะใช้ status เดียวกัน |
| `STATUS=SAFEWAIT` | `runBG_Safesmart.bat`, `WUWSAFWORKER.log` | Worker ไม่เริ่ม, DB ไม่ connected หรือ claim ถูกข้าม |
| `STATUS=SAFEPROC` | SafeSmart worker + `WUWSAFM` logs | กำลัง POST หรือค้างหลัง worker crash |
| `STATUS=DONE` | SafeSmart success logs + parameter `ctxstat.poltyp_fil` | Worker reported success; ตรวจปลายทางเพิ่มเติมหากต้องการยืนยัน business outcome |

### Recommended correlation keys

- **PublishID:** `fcamp_fil.CampCode`, webhook `publishKeyID`, SafeSmart file names.
- **Campaign Code:** `fcamp_fil.CampName`, `stat.campaign_fil.camcod`, SafeSmart `pcCampCode`.
- **CampaignRefer:** `fcamp_fil.Remark5`, webhook `CampaignRefer`.
- **KeyID:** SafeSmart staging, request JSON file and API log.
- **Queue RECID:** used to claim/update the same queue record within a worker session; not a durable cross-system identifier.

## 25. Detailed Failure Scenarios

### 25.1 Validation Error in a 500-line TXT

1. Rows 1–19 pass and are held in `tFile`.
2. Row 20 fails `PdChkDataFile`; error row is written by `PdOutputErrFile`.
3. `ProcessCampaignFile` sets `plError=TRUE` and `LEAVE`; rows 21–500 are not validated in this run.
4. `PdUploadFile` is not called; `WUWSMLRES.p` sends `FAILED` with available error items.
5. Queue becomes `STATUS=ERROR` if status update succeeds.

### 25.2 Premium succeeds but Webhook fails

1. Campaign upload succeeds.
2. `WUWSMLRES.p` exhausts webhook attempts; `lWebhookError=TRUE`.
3. `WUWSMLPRM.p` still chooses `STATUS=SAFEWAIT` based on `lCampaignError=FALSE`.
4. SafeSmart may continue, although the external callback failed. Investigate webhook separately.

### 25.3 SafeSmart partially succeeds

1. Unique KeyIDs are generated.
2. Some KeyIDs return `SUCCESS`; another returns `ERROR`.
3. `iSendSuccess>0`, `iSendError>0`.
4. `WUWSAFM.p` returns failure; worker updates `STATUS=ERROR`.
5. Earlier successful remote API groups may already exist; blindly retrying the entire Campaign can cause duplicates without downstream idempotency.

## 26. Priority Review Checklist

- [ ] Fix `runBG_Progress.bat` output redirection and verify startup `.r` version.
- [ ] Verify SafeSmart BAT `WSdmy.pf` includes all needed logical database connections.
- [ ] Confirm API response is not treated as proof of `WUWSMLCAM.p` file/queue success.
- [ ] Add request idempotency/duplicate protection for `fcamp_fil` creation.
- [ ] Validate TXT import field order against `WUWSMLPRM.i`, especially changes to exported fields.
- [ ] Decide whether validation should collect all row errors rather than stop at first.
- [ ] Review transaction boundaries across `stat.campaign_fil`, `stat.pmuwd132`, account and model.
- [ ] Add monitoring/recovery policy for stale `PROC` and `SAFEPROC` records.
- [ ] Persist SafeSmart per-KeyID results if selective retry is required.
- [ ] Ensure SafeSmart API supports idempotency for timeout/retry cases.
- [ ] Verify `PDSetCampaign` business outcome, not just `ERROR-STATUS`.
- [ ] Review secrets embedded in source/BAT configuration and move credentials to protected configuration.

## 27. Reading Guide

- **Developer:** Start at Sections 21–22 (call tree and loop matrix), then read Sections 7 and 10.
- **Operations:** Start at Sections 14, 23–25 (status, files, troubleshooting and failures).
- **Integration/API:** Start at Sections 2, 8, 11–12 (sequence, webhook and SafeSmart API).
- **Change review:** Start at Sections 17, 18 and 26 (risks, legacy differences, checklist).

> **Source fidelity:** Mermaid charts describe the intended control flow in the supplied source. They simplify exception-handler details and do not represent runtime-tested behavior.
