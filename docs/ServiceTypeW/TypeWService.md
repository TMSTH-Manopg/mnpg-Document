# คู่มือ Process การทำงานระบบ Recovery Type W

**Programs:** `WCZGENRC0.p` → `WCZGENRC1.p` → `WCZGENRC2.p`  
**Interface:** SOAP API รับและส่งข้อมูล JSON ผ่าน `LONGCHAR`  
**Purpose:** รับข้อมูล Recovery จาก Lotus Notes/Webservice ตรวจสอบข้อมูล สร้าง Premium Transaction Type `W` และส่งผลลัพธ์กลับเป็น JSON

---

## 1. ขอบเขตของเอกสาร

เอกสารนี้อธิบาย Process ตั้งแต่ Service เรียก Program แรก จนถึงการส่ง Response กลับ โดยครอบคลุม:

1. `WCZGENRC0.p` รับ Request จาก SOAP API เชื่อมต่อฐานข้อมูล และเรียก Program ถัดไป
2. `WCZGENRC1.p` Parse JSON, Map ข้อมูลลง `ttClaim`, Validate Request และสร้าง Response
3. `WCZGENRC2.p` Validate ข้อมูลกับฐานข้อมูล Premium, สร้าง Transaction Type `W`, Update ตารางที่เกี่ยวข้อง และส่ง Document Number กลับ
4. Loop สำคัญ เงื่อนไข Success/Error ตารางที่อ่านและเขียน รวมถึงจุดเสี่ยงจากโค้ดปัจจุบัน

> เอกสารอธิบายตาม Source Code ที่ได้รับ หาก Definition บางส่วนอยู่ใน `{WCZ\WCZGENRC.i}` เอกสารจะอ้างอิงตามชื่อ Field และตัวแปรที่ถูกใช้จริงในทั้งสาม Program

---

# 2. Architecture และลำดับการเรียก Program

```text
SOAP API / Lotus Notes
        |
        | INPUT  json   AS LONGCHAR
        | OUTPUT jsonRS AS LONGCHAR
        v
+------------------------------+
| WCZGENRC0.p                   |
| 1. Disconnect DB เดิม        |
| 2. Connect Database          |
| 3. Log Input JSON            |
| 4. Call WCZGENRC1            |
| 5. Disconnect Database       |
+------------------------------+
        |
        | RUN WCZ\WCZGENRC1
        v
+------------------------------+
| WCZGENRC1.p                   |
| 1. Parse JSON                |
| 2. Map Header + recovery[]   |
| 3. Create ttClaim            |
| 4. Validate Request          |
| 5. Call WCZGENRC2            |
| 6. Build JSON Response       |
+------------------------------+
        |
        | RUN WCZ\WCZGENRC2
        v
+------------------------------+
| WCZGENRC2.p                   |
| 1. Validate Premium Data     |
| 2. Create wdata              |
| 3. Generate Document No.     |
| 4. Create Type W Transaction |
| 5. Update ttClaim Result     |
| 6. Export CSV                |
+------------------------------+
        |
        v
WCZGENRC1 สร้าง Response JSON
        |
        v
WCZGENRC0 ส่ง jsonRS กลับ SOAP API
```

---

# 3. Program ที่ 1: `WCZGENRC0.p`

## 3.1 หน้าที่

`WCZGENRC0.p` เป็น Entry Program ที่ SOAP API เรียกใช้งาน ทำหน้าที่รับ JSON, จัดการ Database Connection, บันทึก Input Log, เรียก `WCZGENRC1.p` และคืน JSON Response

## 3.2 Parameters

```abl
DEFINE INPUT  PARAMETER json   AS LONGCHAR.
DEFINE OUTPUT PARAMETER jsonRS AS LONGCHAR.
```

| Parameter | Direction | หน้าที่ |
|---|---|---|
| `json` | INPUT | JSON Request จาก SOAP API |
| `jsonRS` | OUTPUT | JSON Response ที่ส่งกลับ Service |

## 3.3 Process โดยละเอียด

### Step 1: กำหนด Environment

```abl
nv_ConnectDB = "CLAIM_PROD".
```

ตัวแปรนี้ใช้เป็น Prefix สำหรับ Procedure `CONDB` ใน Production Configuration

### Step 2: Disconnect Database เดิม

Program ตรวจและ Disconnect Connection ต่อไปนี้ก่อน:

- `sicuw`
- `siccl`
- `sicsyac`
- `stat`
- `gw_safe`
- `expiry`

`sicfn` ถูก Comment ไว้ใน Source Code

### Step 3: Connect Database

โค้ดปัจจุบันเชื่อมต่อ Development Server โดยตรง:

```abl
CONNECT sicsyac -H DEVSERVER -S 9010 ...
CONNECT siccl   -H DEVSERVER -S 9020 ...
CONNECT sicuw   -H DEVSERVER -S 9030 ...
CONNECT stat    -H DEVSERVER -S 9040 ...
CONNECT gw_safe -H DEVSERVER -S 10020 ...
```

Production Logic มี Procedure `CONDB` และเรียก `WRS\WRSCONCLM` แต่คำสั่ง `RUN CONDB` ถูก Comment ไว้

### Step 4: แสดงรายชื่อ Database

```abl
MESSAGE LDBNAME(1) ... LDBNAME(7) VIEW-AS ALERT-BOX.
```

ใช้แสดง Logical Database ที่เชื่อมต่ออยู่

> สำหรับ Service แบบ Batch/Unattended ไม่ควรใช้ `VIEW-AS ALERT-BOX` เพราะอาจหยุดรอ User กดปุ่มบน Server

### Step 5: ตรวจ Connection

Program จะทำงานต่อเมื่อเชื่อมต่อครบ:

```text
sicuw + siccl + sicsyac + stat + gw_safe
```

หากครบ:

1. กำหนด Codepage ของ `myLongchar` เป็น UTF-8
2. Copy `json` ไป `myLongchar`
3. บันทึก Input ลง `D:\WebOs\Log_WCZGENRC0.txt`
4. เรียก `WCZGENRC1.p`

```abl
RUN WCZ\WCZGENRC1 (
    INPUT  myLongchar,
    OUTPUT jsonRs
) NO-ERROR.
```

หาก Connection ไม่ครบ:

```json
[{"DateRs":"","TimeRs":"","ErrorRs":"Cannot connect to Database","Claim":""}]
```

### Step 6: Disconnect Database

หลัง Process เสร็จ Program Disconnect:

- `sicuw`
- `siccl`
- `sicsyac`
- `stat`
- `gw_safe`

## 3.4 Procedure `CONDB`

`CONDB` ทำ Loop สูงสุด 5 รอบ เพื่ออ่าน Parameter ของ Database:

```abl
REPEAT:
    nv_num = nv_num + 1.
    IF nv_num > 0 AND nv_num <= 5 THEN DO:
        nv_p01 = nv_ConnectDB + STRING(nv_num).
        RUN WRS\WRSCONCLM (...).
        CONNECT VALUE(nv_p00) NO-ERROR.
    END.
    ELSE LEAVE.
END.
```

### สิ่งที่เกิดขึ้นในแต่ละรอบ

1. สร้าง Parameter Name เช่น `CLAIM_PROD1` ถึง `CLAIM_PROD5`
2. เรียก `WRS\WRSCONCLM` เพื่อรับ Connection String และรายละเอียด DB
3. แยก User ID จาก `-U` และ `-P`
4. Disconnect Database เดิมหากเชื่อมต่ออยู่
5. Connect ด้วย `CONNECT VALUE(nv_p00)`
6. หากเชื่อมต่อไม่ได้ บันทึก `Log_LineOA_CONNECT-DATABASE-ERROR.LOG` แล้ว `RETURN`

## 3.5 Output ของ `WCZGENRC0.p`

| กรณี | Output |
|---|---|
| Database ครบและ Process สำเร็จ | `jsonRS` จาก `WCZGENRC1.p` |
| Database เชื่อมต่อไม่ครบ | JSON Error `Cannot connect to Database` |
| `WCZGENRC1.p` เกิด ABL Error | ปัจจุบันใช้ `NO-ERROR` แต่ยังไม่ได้รวม `ERROR-STATUS` ลง Response อย่างชัดเจน |

---

# 4. Program ที่ 2: `WCZGENRC1.p`

## 4.1 หน้าที่

`WCZGENRC1.p` เป็น Mapping และ Validation Layer ทำหน้าที่:

1. รับ JSON จาก `WCZGENRC0.p`
2. Parse Header, Finance Object และ `recovery` Array
3. สร้าง `ttClaim` หนึ่ง Record ต่อหนึ่ง Recovery Item
4. ตรวจ Mandatory Field และ Data Type
5. เรียก `WCZGENRC2.p` เมื่อ Request ผ่าน Validation
6. สร้าง Success หรือ Error JSON Response

## 4.2 Include File และ Temp-Tables

```abl
{WCZ\WCZGENRC.i}
```

Include นี้เป็น Shared Definition ของ `ttClaim`, `wdata`, Error Flags และตัวแปรร่วม

Temp-Table ที่ประกาศใน Program:

### `Response`

| Field | หน้าที่ |
|---|---|
| `dateResponse` | วันที่ส่ง Response |
| `timeResponse` | เวลาส่ง Response |
| `errorRs` | Error Code รวม |
| `ResClaim` | JSON Array ของผลแต่ละ Claim/Recovery Item |

### `ResClaim`

| Field | หน้าที่ |
|---|---|
| `claimNo` | Claim Number |
| `listNo` | Recovery List Number |
| `requestType` | Transaction Type เช่น `W` |
| `requestNo` | Document Number |
| `statusFlag` | `YES` หรือ `NO` |
| `ErrResul` | Error Result |

## 4.3 สร้าง Timestamp/UUID ภายใน Request

Program สร้าง `timestamp` จาก `NOW` โดยลบ `/`, `:`, `.`, และช่องว่าง:

```abl
timestamp = REPLACE(
              REPLACE(
                REPLACE(
                  REPLACE(SUBSTRING(STRING(NOW),1,23), "/", ""),
                ":", ""),
              ".", ""),
            " ", "").
```

ค่าดังกล่าวถูกใช้เป็น `ttClaim.keyID` และส่งเป็น `in_uuid` ไป `WCZGENRC2.p`

## 4.4 Parse JSON

### เตรียม JSON

```abl
json = TRIM(json).
json = REPLACE(json,"\","").
```

จากนั้น Parse เป็น `JsonObject` และดึง `recovery` เป็น `JsonArray`

```abl
JsonObj  = CAST(myParser:Parse(json), JsonObject).
jsonArray = CAST(
    myParser:Parse(JsonObj:GetJsonText("recovery")),
    JsonArray
).
```

> การลบ Backslash ทั้งหมดก่อน Parse อาจทำให้ JSON ที่มี Escape Character ถูกเปลี่ยนความหมาย เช่นข้อความที่ต้องการ `\`, `\"` หรือ Path

---

# 5. Loop Mapping `recovery[]` ใน `WCZGENRC1.p`

## 5.1 Loop หลัก

```abl
DO i = 1 TO jsonArray:Length:
    jsonElement = jsonArray:GetJsonObject(i).
    CREATE ttClaim.
    ttClaim.keyID = timestamp.
    ...
END.
```

หนึ่ง Element ใน `recovery[]` จะสร้าง `ttClaim` หนึ่ง Record

## 5.2 Mapping Header Fields

Header Fields ถูกอ่านจาก `JsonObj` ซ้ำในทุก Recovery Item:

| JSON Field | `ttClaim` Field | Validation/Error |
|---|---|---|
| `from` | `fromfile` | ว่าง: `errw1001` |
| `claimNo` | `claimNo` | ว่าง: `errw1002` |
| `notifyNo` | `notify` | ว่าง: `errw1003` |
| `policyNo` | `policyNo` | ว่าง: `errw1004` |
| `UserID_note` | `userName` | ไม่มี Validation ในโค้ดส่วนนี้ |

`ClaimRq` ถูกกำหนดจาก Header `claimNo` และใช้ส่งไป `WCZGENRC2.p`

## 5.3 Mapping Finance Object

อ่านจาก `JsonObj:GetJsonObject("finance")`

| JSON Field | `ttClaim` Field |
|---|---|
| `taxId` | `financeTaxId` |
| `taxBranch` | `financeTaxBranch` |
| `title` | `financeTitle` |
| `titleId` | `financeTitleId` |
| `addressLine1` | `financeAddressLine1` |
| `addressLine2` | `financeAddressLine2` |
| `addressLine3` | `financeAddressLine3` |
| `addressLine4` | `financeAddressLine4` |
| `postcode` | `financePostcode` |
| `subDistrictId` | `financeSubDistrictId` |
| `districtId` | `financeDistrictId` |
| `provinceId` | `financeProvinceId` |
| `paidBy` | `financePaidBy` |

## 5.4 Mapping Recovery Item

| JSON Field | `ttClaim` Field | Validation/Error |
|---|---|---|
| `listNo` | `listNo` | ต้องเป็น Integer; ปัจจุบันใช้ข้อความ `listNo As not Integer` |
| `claimantNo` | `claimantNo` | ต้องเป็น Integer; `errw2001` |
| `claimItemNo` | `claimItemNo` | ต้องเป็น Integer; `errw2002` |
| `nature` | `nature` | ต้องไม่ว่าง; `errw2003` |
| `action` | `action` | ต้องไม่ว่าง; `errw2004` |
| `insuranceCode` | `insuranceCode` | ต้องไม่ว่าง; `errw1005` |
| `receivedBy` | `receivedBy` | ต้องไม่ว่าง; `errw1006` |
| `recoveryStatus` | `recoveryStatus` | ต้องไม่ว่าง; `errw1007` |
| `receiptAmount` | `receiptAmount` | ต้องเป็น Decimal; `errw1008` |
| `bank` | `bank` | ไม่มี Validation |
| `chequeName` | `chequeName` | ไม่มี Validation |
| `no` | `noacc` | ไม่มี Validation |
| `paidAmount` | `paidAmount` | ต้องเป็น Decimal; `errw1008` |
| `receiveDate` | `receiveDate` | Convert เป็น DATE โดยตรง |
| `receiptCV` | `receiptCV` | ไม่มี Validation |
| `dueDate` | `dueDate` | Convert เป็น DATE โดยตรง |
| `recieptNo` | `recieptNo` | ไม่มี Validation |
| `rvNo` | `rvNo` | ไม่มี Validation |
| `jvNo` | `jvNo` | ไม่มี Validation |

> แม้ทดสอบด้วย `DECIMAL(...) NO-ERROR` แต่ตอน Assign `receiptAmount` และ `paidAmount` ใช้ `INTEGER(...)` ทำให้ค่าที่มีทศนิยมถูกแปลงเป็น Integer หรือเกิดผลไม่ตรงกับที่ Validation ระบุ

> `DATE(...)` ของ `receiveDate` และ `dueDate` ไม่มี `NO-ERROR` หากรูปแบบวันที่ผิด Program อาจหยุดก่อนสร้าง Error Response

---

# 6. การรวม Error ใน `WCZGENRC1.p`

## 6.1 รวม Error จาก Header และ `ttClaim`

```abl
ErrorMess = ErrorHead.

FOR EACH ttClaim WHERE ttClaim.ErrorMessage <> "":
    ErrorMess = ErrorMess + ttClaim.ErrorMessage.
END.
```

## 6.2 Loop ตัด Error ซ้ำ

เมื่อมี Comma Program จะ Loop ทุก Entry และสะสมเฉพาะ Error ที่ยังไม่มีใน `nv_char`

```abl
nv_count = NUM-ENTRIES(ErrorMess,",").
nv_num = 0.

REPEAT:
    nv_num = nv_num + 1.
    IF LOOKUP(ENTRY(nv_num,ErrorMess,","),nv_char) = 0 THEN ...
    IF nv_num = nv_count THEN LEAVE.
END.
```

Procedure ที่ใช้ Logic ลักษณะเดียวกัน:

- Main Validation Block
- `ResponseError`
- `chkError`

## 6.3 เงื่อนไขเรียก `WCZGENRC2.p`

```abl
IF ErrorMess = "" THEN DO:
    RUN WCZ\WCZGENRC2 (
        INPUT timestamp,
        INPUT ClaimRq,
        INPUT-OUTPUT TABLE ttClaim
    ).

    RUN chkError.

    IF TRIM(ErrorMess) = "" THEN
        RUN ResponseComplete.
    ELSE
        RUN ResponseError.
END.
ELSE RUN ResponseError.
```

ดังนั้น Request-Level Validation ต้องไม่มี Error ก่อนจึงเข้า Premium Processing

---

# 7. Program ที่ 3: `WCZGENRC2.p`

## 7.1 หน้าที่

`WCZGENRC2.p` เป็น Business และ Database Transaction Layer สำหรับ:

1. ตรวจข้อมูล Claim/Policy/Claim Item/Payee/User
2. ตรวจ Recovery ซ้ำ
3. สร้าง `wdata`
4. สร้าง Running Document Number Type `W`
5. Create/Update Premium Tables
6. Update ผลกลับใน `ttClaim`
7. Export Success CSV

## 7.2 Parameters

```abl
DEF INPUT PARAMETER in_uuid AS CHAR FORMAT "X(20)".
DEF INPUT PARAMETER claimrq AS CHAR FORMAT "X(20)".
DEF INPUT-OUTPUT PARAMETER TABLE FOR ttClaim.
```

> `timestamp` ที่สร้างจาก `NOW` อาจยาวเกิน `X(20)` ขึ้นอยู่กับรูปแบบ `STRING(NOW)` และค่าที่ตัดมา ควรตรวจ Length จริงเพื่อป้องกันการถูกตัดเมื่อส่งเข้า `in_uuid`

---

# 8. Process หลักของ `WCZGENRC2.p`

## 8.1 ล้าง `wdata`

```abl
RUN pd_clear_data.
```

`pd_clear_data` จะ Loop ลบทุก Record ใน `wdata`

## 8.2 Loop ตรวจสอบทุก `ttClaim`

```abl
FOR EACH ttClaim
    WHERE ttClaim.keyID = in_uuid
      AND ttClaim.ClaimNo = claimrq:

    RUN pd_checkdata.
END.
```

แต่ละ Record จะถูกตรวจสอบและถ้าผ่านจะสร้าง `wdata`

## 8.3 เงื่อนไขเริ่ม Generate

```abl
IF n_chkerr = NO THEN DO:
```

หาก Record ใดทำให้ `n_chkerr = YES` จะไม่ Generate `wdata` ทั้งชุด

## 8.4 สร้าง CSV Header

```abl
RUN pd_filegen.
```

## 8.5 Loop Generate ทุก `wdata`

```abl
FOR EACH wdata
    BREAK BY wdata.claimno
          BY wdata.clmant
          BY wdata.clitem
          BY wdata.rec_status DESC:
```

ลำดับในแต่ละรอบ:

1. Lock `siccl.clm100` ด้วย `EXCLUSIVE-LOCK NO-WAIT`
2. ตรวจ `clm100.policy = wdata.policy`
3. หา `ttClaim` รายการเดียวกันและ `cpc_cd = "ERC"`
4. เรียก `pd_tranrecov`
5. Release Records
6. หากไม่มี Error และมี `wdata.docno` ให้ Export CSV
7. Update `ttClaim` เป็น Success

```abl
ASSIGN
    ttClaim.entid  = wdata.entid
    ttClaim.trnty1 = wdata.trn_typ
    ttClaim.reqno  = wdata.docno
    ttClaim.flgsts = "YES".
```

## 8.6 Update Error กลับ `ttClaim`

```abl
IF TRIM(nv_err) <> "" THEN DO:
    FOR EACH ttClaim WHERE ttClaim.keyId = in_uuid:
        ASSIGN
            ttClaim.flgsts = "NO"
            ttClaim.ErrorMessage = ttClaim.ErrorMessage + TRIM(nv_err).
    END.
END.
```

Error ถูกส่งให้ทุก Record ที่มี UUID เดียวกัน ไม่ได้จำกัดด้วย Claim Number หรือ List Number

---

# 9. `pd_checkdata`: Database Validation

## 9.1 ตรวจ Claim และ Policy

ค้นหา `siccl.clm100` จาก `ttClaim.claimNo`

- ไม่พบ Claim: `errw1010`
- Policy ไม่ตรง: `errw1009`

เมื่อพบจะเตรียม Policy, Risk, Item และ Department

## 9.2 สร้าง `nv_paydet`

| `financePaidBy` | รูปแบบใน Validation |
|---|---|
| `CQ` | `bank:account receiveDate` |
| `CV` | `receiptCV dueDate` |
| `TR` | `bank/account:receiveDate` |
| `BL` | `bank/account:receiveDate` |
| `CD` | `bank receiveDate` |
| `ME` | `account receiveDate` |

กรณี `TR` และ `ME` จะตรวจ `sicsyac.xmm600.clicod` หากเป็น `TN` หรือ `TV` จะ Error "Payee Code มีการคำนวณ VAT"

## 9.3 อ่านข้อมูลธนาคาร

ค้นหา `sicfn.arm010` ด้วย `bankab = nv_bank` และเตรียม:

- `bankno`
- `bankab`
- `bankna`
- `banknat`

> `WCZGENRC0.p` ปัจจุบัน Comment การ Connect `sicfn` แต่ `WCZGENRC2.p` ใช้ `sicfn.arm010` จึงมีความเสี่ยง Runtime Error หาก Database `sicfn` ไม่ได้เชื่อมผ่าน Startup Parameter หรือ Connection อื่น

## 9.4 ตรวจ Claim Item

ค้นหา `siccl.clm120` ล่าสุดจาก Claim, Claimant และ Claim Item

ถ้าไม่พบ: `errw1010`

## 9.5 ตรวจรายการซ้ำกรณี Final

หาก `clm120.styp20 = "F"`:

1. Loop `bclm120` ของ Claim และ Claimant
2. หา `clm130` ที่ `cpc_cd = "ERC"`
3. เปรียบเทียบยอดติดลบและ `paydet`
4. พบรายการซ้ำ: `errw1012`

## 9.6 ตรวจ Counter Service ซ้ำ

หา `clm130` ที่:

- Claim/Claimant เดียวกัน
- `cpc_cd = "ERC"`
- `trnty1 = "W"`
- `paydet = nv_paydet`

กรณี `financePaidBy = "CV"` และพบซ้ำ: `errw1014`

## 9.7 ตรวจ Nature และ Claimant

- `clm120.loss <> ttClaim.nature`: `errw2006`
- `clm120.clmant < 2`: `errw2007`

## 9.8 ตรวจ Payee

1. หาใน `sicsyac.xtm600`
2. ไม่พบ: `errw2008`
3. ถ้า `n_chkerr = YES` จะหาใน `sicsyac.xmm600`
4. ไม่พบใน `xmm600`: `errw2009`

> Fallback ไป `xmm600` ใช้ `n_chkerr = YES` ซึ่งอาจมาจาก Error อื่น ไม่ได้หมายถึงไม่พบ `xtm600` เท่านั้น

## 9.9 ตรวจ Title และแยกชื่อ

ค้นหา `stat.titlemaster` จาก `nv_titel` แล้วแยก `ttClaim.chequeName` เป็น Prefix, First Name และ Last Name ด้วยช่องว่าง

> หากชื่อไม่มีช่องว่าง `INDEX` คืน 0 แต่โค้ดเรียก `SUBSTRING(..., i - 1)` ก่อนตรวจ `i = 0` จึงมีโอกาสเกิด Runtime Error

## 9.10 สร้าง `wdata`

ถ้า `n_chkerr = NO`:

```abl
RUN pd_create_wdata.
```

---

# 10. `pd_create_wdata`: เตรียม Work Record

## 10.1 ป้องกัน `wdata` ซ้ำ

ใช้ Key ประกอบ:

- Claim
- Claimant
- Claim Item
- List Number
- Nature
- Amount
- UUID

## 10.2 Loop หา Premium User

```abl
FOR EACH sicsyac.xzm027 NO-LOCK
    WHERE xzm027.usrname = ttClaim.username:
```

รับเฉพาะ `usrid` ที่ขึ้นต้นด้วย:

- `cn`
- `cq`
- `cl`

ไม่พบ User: `errw1018`

เมื่อพบจะกำหนด:

- `wdata.entid`
- `wdata.branch`

## 10.3 เตรียมยอด Recovery

ยอดถูกเปลี่ยนเป็นค่าติดลบ:

```abl
wdata.p_Atype  = ttClaim.receiptAmount * (-1)
wdata.p_local  = ttClaim.receiptAmount * (-1)
wdata.p_tbank  = ttClaim.receiptAmount * (-1)
wdata.p_tlocal = ttClaim.receiptAmount * (-1)
```

## 10.4 ข้อมูลหลักใน `wdata`

- UUID, Claim, Notify, Policy, Risk, Item
- Claimant, Claim Item, Nature
- Payee Code/Name/Address
- Transaction Type = `W`
- Currency = `BHT`
- Payment Method, Bank, Account, Counter
- Recovery Status
- Premium User/Branch
- Receipt, RV และ JV Number

---

# 11. `pd_tranrecov`: สร้าง Premium Type W

## 11.1 เริ่มต้น

1. เรียก `pd_chkdocno`
2. ล้าง `tclm120`
3. หา `clm120` ล่าสุด
4. แบ่ง Process ตาม `clm120.styp20`

## 11.2 กรณี `styp20 = "F"`

เมื่อ Claim Item เดิมเป็น Final:

1. ตรวจ `clm130` ซ้ำ
2. Copy `clm120` ล่าสุดเข้า `tclm120`
3. เพิ่ม `clitem + 1`
4. สร้าง `clm120` ใหม่
5. เรียก `pd_createclm131`
6. สร้าง `clm200`
7. สร้าง `clm130`
8. ผูก Claim ให้ `clmreq1`
9. สร้าง `clm106`
10. Update `clm100`

พบ `clm130` ซ้ำ: `errw1013`

## 11.3 กรณี `styp20 <> "F"`

1. ตรวจ `clm200` ด้วย Type และ Document Number
2. ตรวจ `clm130`
3. เรียก `pd_createclm131`
4. สร้าง `clm200`
5. สร้าง `clm130`
6. Update `clmreq1`
7. สร้าง `clm106`
8. Update `clm120.styp20`
9. Update `clm100`

พบ `clm130` ซ้ำ: `errw1016`

## 11.4 การ Update Recovery Status

```abl
IF wdata.rec_status = "P" THEN
    clm120.styp20 = "".
ELSE
    clm120.styp20 = wdata.rec_status.
```

## 11.5 การสร้าง `clm130.paydet`

| Paid By | รูปแบบตอนบันทึก `clm130` |
|---|---|
| `CV` | `Counter bankdate` |
| `TR` | `bank/account:bankdate` |
| `BL` | `bank/Counter:bankdate` |
| `ME` | `account bankdate` |
| `CD` | `bank/Counter bankdate` |
| `CQ` | `bank:cheqname/bankdate` |

รูปแบบบางประเภทไม่ตรงกับ `nv_paydet` ใน `pd_checkdata` โดยเฉพาะ `CQ`, `BL`, `CD` และการเลือก Date จึงอาจตรวจ Duplicate ไม่พบ

---

# 12. ตาราง Premium ที่ถูกอ่าน/สร้าง/Update

| Table | Operation | หน้าที่ |
|---|---|---|
| `siccl.clm100` | READ/UPDATE | Claim Header และ Recovery Status |
| `siccl.clm120` | READ/CREATE/UPDATE | Claim Item และ Final Status |
| `siccl.clm130` | READ/CREATE | Recovery Transaction Detail |
| `siccl.clm131` | READ/CREATE/UPDATE/DELETE | Recovery Reserve Movement |
| `siccl.clm200` | READ/CREATE | Transaction Header |
| `siccl.clm106` | READ/CREATE | Document Reference |
| `stat.clmreq1` | READ/CREATE/UPDATE | Running Document Number และ Claim Reference |
| `stat.titlemaster` | READ | Title Mapping |
| `sicsyac.xtm600` | READ | Payee Master |
| `sicsyac.xmm600` | READ | Alternative Payee/VAT Information |
| `sicsyac.xzm027` | READ | Premium User Mapping |
| `sicsyac.xmm079` | READ | Old/New Document Sequence Setting |
| `sicfn.arm010` | READ | Bank Master |

---

# 13. `pd_createclm131`: Reserve Movement

ค้นหา `clm131` ของ Claim/Claimant/Claim Item/CPC `ERC` และวันที่ปัจจุบัน

หากพบ:

```abl
clm131.res = clm131.res + (wdata.amount * (-1)).
```

หากไม่พบ:

1. สร้าง `clm131`
2. กำหนด `res = amount * (-1)`
3. บันทึก Entry Date/Time/User
4. หา Record ที่ `res = 0` และลบ

---

# 14. `pd_chkdocno`: Running Document Number

## 14.1 Process

1. กำหนด `n_trn_typ = "W"`
2. อ่าน `xmm079.oldnew`
3. สร้าง `n_seqtyp`
4. หา `clmreq1` ล่าสุดของ Branch/Type
5. แปลงเลขเดิมเป็น Integer และบวก 1
6. Format เป็น 10 หลัก
7. สร้าง `clmreq1`
8. กำหนด `wdata.docno`
9. Log ลง `D:\WebOs\03Log_WCZGENRC_DocnoYYYY.txt`

## 14.2 จุดเสี่ยง

- อ่านเลขล่าสุดด้วย `NO-LOCK` ทำให้ Concurrent Request สองรายการอาจได้เลขเดียวกัน
- กรณีไม่พบ `clmreq1` ใช้ `n_docno1` โดยยังไม่เห็น Initial Value ใน Procedure
- เงื่อนไข `clmreq1.docno < "2"` เป็น String Comparison ควรยืนยันว่าตรงกับรูปแบบเลขเอกสารจริง

---

# 15. CSV Export

## 15.1 `pd_filegen`

สร้าง Folder:

```text
D:\TEMP\WSD_TranTypeW\
```

สร้างไฟล์:

```text
Gen_TypeW_WSDYYYYMMDDHHMM_SUCCESS.csv
Gen_TypeW_WSDYYYYMMDDHHMM_ERROR.csv
```

แล้วเขียน Report Header และ Column Header

## 15.2 `pd_export`

Export หนึ่งแถวต่อ `wdata` ที่สำเร็จ โดยมี:

- Document Number
- Claim/Notify/Policy
- Payee Code/Name
- Nature
- Claimant/Item
- Amount
- Action/Paid By/Status
- Receive Date/Document Date
- UUID/List Number

## 15.3 ปัญหาสำคัญ

`pd_export` เปิดไฟล์ด้วย:

```abl
OUTPUT TO VALUE(nn_complete) NO-ECHO.
```

จึงเขียนทับ Header และรายการก่อนหน้า ควรเป็น:

```abl
OUTPUT TO VALUE(nn_complete) APPEND NO-ECHO.
```

และควรใช้ชื่อไฟล์ที่สร้างจาก `pd_filegen` โดยตรง แทนการคำนวณเวลาใหม่ใน `pd_export` เพราะหากข้ามนาทีอาจเขียนคนละไฟล์

---

# 16. การสร้าง Response ใน `WCZGENRC1.p`

## 16.1 Success: `ResponseComplete`

Loop `ttClaim` ตาม Timestamp และ Claim:

```abl
FOR EACH ttClaim
    WHERE ttClaim.KeyID = timestamp
      AND ttClaim.claimNo = ClaimRq NO-LOCK:
```

สร้าง `ResClaim` ต่อหนึ่งรายการ โดยกำหนด:

- Claim Number
- List Number
- Request Type
- Request Number
- Status Flag
- Error Result

จากนั้น Serialize `ResClaim` เป็น JSON Array แล้วฝังใน `Response.ResClaim`

### รูปแบบเชิงตรรกะ

```json
{
  "dateResponse": "DDMMYYYY",
  "timeResponse": "HH:MM:SS",
  "errorRs": "",
  "ResClaim": [
    {
      "claimNo": "...",
      "listNo": 1,
      "requestType": "W",
      "requestNo": "0000000001",
      "statusFlag": "YES",
      "ErrResul": ""
    }
  ]
}
```

## 16.2 Error: `ResponseError`

1. ตัด Error ซ้ำ
2. สร้าง `Response`
3. กำหนด `ErrorRs = nv_char`
4. กำหนด `ResClaim = ""`
5. Serialize เป็น JSON

### รูปแบบเชิงตรรกะ

```json
{
  "dateResponse": "DDMMYYYY",
  "timeResponse": "HH:MM:SS",
  "errorRs": "errw1002,errw2001",
  "ResClaim": ""
}
```

---

# 17. End-to-End Success Flow

```text
1. SOAP API ส่ง JSON เข้า WCZGENRC0
2. WCZGENRC0 Connect DB ครบ
3. WCZGENRC0 Log Input
4. WCZGENRC0 เรียก WCZGENRC1
5. WCZGENRC1 Parse JSON สำเร็จ
6. Loop recovery[] และสร้าง ttClaim
7. Header/Finance/Recovery Validation ผ่าน
8. WCZGENRC1 เรียก WCZGENRC2
9. WCZGENRC2 ตรวจ Premium Data ผ่าน
10. สร้าง wdata
11. Generate Document Number Type W
12. Create/Update clm120, clm131, clm200, clm130, clm106, clmreq1, clm100
13. Update ttClaim.flgsts = YES และ reqno
14. Export Success CSV
15. WCZGENRC1 สร้าง ResClaim[]
16. WCZGENRC1 ส่ง jsonRS กลับ WCZGENRC0
17. WCZGENRC0 Disconnect DB
18. SOAP API ได้ Success Response
```

# 18. End-to-End Error Flow

## 18.1 Database Connection Error

```text
WCZGENRC0 Connect DB ไม่ครบ
→ ไม่เรียก WCZGENRC1
→ ส่ง Cannot connect to Database
```

## 18.2 JSON/Request Validation Error

```text
WCZGENRC1 Parse/Map Recovery
→ พบ Mandatory/Data Type Error
→ ไม่เรียก WCZGENRC2
→ ResponseError
```

## 18.3 Premium Validation Error

```text
WCZGENRC2 pd_checkdata
→ พบ Claim/Policy/Item/Payee/User/Duplicate Error
→ Update ttClaim.ErrorMessage
→ กลับ WCZGENRC1
→ chkError
→ ResponseError
```

## 18.4 Generate Transaction Error

```text
WCZGENRC2 pd_tranrecov
→ พบ Duplicate/Lock/Reference Error
→ n_chkerrgen = YES
→ ไม่กำหนด Success ให้ ttClaim
→ ErrorMessage ส่งกลับ
→ WCZGENRC1 ResponseError
```

---

# 19. Error Code Summary

| Error | แหล่งที่เกิด | ความหมาย |
|---|---|---|
| `errw1001` | `WCZGENRC1` | ไม่มี `from` |
| `errw1002` | `WCZGENRC1` | ไม่มี `claimNo` |
| `errw1003` | `WCZGENRC1` | ไม่มี `notifyNo` |
| `errw1004` | `WCZGENRC1` | ไม่มี `policyNo` |
| `errw1005` | `WCZGENRC1` | ไม่มี `insuranceCode` |
| `errw1006` | `WCZGENRC1` | ไม่มี `receivedBy` |
| `errw1007` | `WCZGENRC1` | ไม่มี `recoveryStatus` |
| `errw1008` | `WCZGENRC1` | Amount ไม่ถูกต้อง |
| `errw1009` | `WCZGENRC2` | Policy ไม่ตรงกับ Claim |
| `errw1010` | `WCZGENRC2` | ไม่พบ Claim หรือ Claim Item |
| `errw1012` | `WCZGENRC2` | Recovery ซ้ำใน Final Item |
| `errw1013` | `WCZGENRC2` | `clm130` ซ้ำกรณี Final |
| `errw1014` | `WCZGENRC2` | Counter Service ซ้ำ |
| `errw1016` | `WCZGENRC2` | `clm130` ซ้ำกรณีไม่ Final |
| `errw1017` | `WCZGENRC2` | พบ `clm106` อยู่แล้ว |
| `errw1018` | `WCZGENRC2` | ไม่พบ Premium User ID |
| `errw2001` | `WCZGENRC1` | `claimantNo` ไม่ถูกต้อง |
| `errw2002` | `WCZGENRC1` | `claimItemNo` ไม่ถูกต้อง |
| `errw2003` | `WCZGENRC1` | ไม่มี `nature` |
| `errw2004` | `WCZGENRC1` | ไม่มี `action` |
| `errw2006` | `WCZGENRC2` | Nature ไม่ตรงกับ `clm120.loss` |
| `errw2007` | `WCZGENRC2` | Claimant Number น้อยกว่า 2 |
| `errw2008` | `WCZGENRC2` | ไม่พบ Payee ใน `xtm600` |
| `errw2009` | `WCZGENRC2` | ไม่พบ Payee ใน `xmm600` |
| `errw2010` | `WCZGENRC2` | `clm200` ถูก Lock |
| `errw2011` | `WCZGENRC2` | `clm130` ถูก Lock |
| `errw2012` | `WCZGENRC2` | `clm106` ถูก Lock |

---

# 20. จุดเสี่ยงที่ควรแก้ก่อน Production

## Critical

1. **`sicfn` Connection ไม่สอดคล้องกับการใช้งาน**  
   `WCZGENRC2` อ่าน `sicfn.arm010` แต่ `WCZGENRC0` Comment Connection และไม่ได้ตรวจ `CONNECTED("sicfn")`

2. **ไม่มี Transaction ครอบการสร้างชุดข้อมูล**  
   `clm120`, `clm131`, `clm200`, `clm130`, `clm106`, `clmreq1` และ `clm100` อาจสำเร็จเพียงบางส่วน

3. **Running Document Number Race Condition**  
   `FIND LAST ... NO-LOCK` แล้ว `CREATE` ไม่ป้องกัน Concurrent SOAP Requests

4. **CSV Success ถูกเขียนทับ**  
   `pd_export` ไม่มี `APPEND`

5. **Date Conversion ไม่มี Error Handling**  
   `DATE(...)` ใน `WCZGENRC1` อาจหยุด Program ก่อนสร้าง Response

6. **Decimal ถูก Assign ด้วย INTEGER**  
   `receiptAmount` และ `paidAmount` ตรวจด้วย Decimal แต่ Assign ด้วย Integer

## High

7. **`paydet` Validation กับ Storage ไม่ตรงกัน**  
   ทำให้ Duplicate Check ผิดพลาด

8. **Error ถูกกระจายทั้ง UUID**  
   Error รายการเดียวทำให้ทุก `ttClaim` ใน Timestamp เดียวกันเป็น `NO`

9. **`NO-ERROR` ไม่ได้อ่าน `ERROR-STATUS`**  
   โดยเฉพาะ Call จาก `WCZGENRC0` ไป `WCZGENRC1`

10. **`VIEW-AS ALERT-BOX` ใน Service Program**  
    อาจ Block Agent/Server Session

11. **ลบ Backslash ทั้ง JSON**  
    อาจทำลาย JSON Escape และข้อมูล Address/Name

12. **แยกชื่อด้วย `SUBSTRING` ก่อนตรวจ Index**  
    ชื่อคำเดียวอาจทำให้ Runtime Error

## Medium

13. `ErrorHead` ใช้ Assignment ทำให้ Error Header ก่อนหน้าอาจถูกเขียนทับ ควรใช้ Concatenation
14. ชื่อ CSV มีความละเอียดถึงนาที ทำให้ Request หลายครั้งได้ชื่อซ้ำ
15. `pd_filegen` สร้าง `nn_err` แต่ยังไม่ Export Error CSV
16. `Response.ResClaim` เก็บ JSON Array เป็น Character แล้ว Replace Quote ภายหลัง มีความเปราะบาง
17. `timestamp` ควรใช้ GUID หรือค่าที่รับประกัน Unique แทน String ของ `NOW`

---

# 21. Recommended Transaction Boundary

Transaction ควรอยู่ระดับหนึ่ง `wdata` เพื่อให้แต่ละ Recovery Item สำเร็จหรือ Rollback เป็นชุด:

```abl
DO TRANSACTION ON ERROR UNDO, THROW:
    RUN pd_chkdocno.
    RUN pd_createclm131.
    /* CREATE/UPDATE clm120 */
    /* CREATE clm200 */
    /* CREATE clm130 */
    /* CREATE clm106 */
    /* UPDATE clmreq1 */
    /* UPDATE clm100 */
END.
```

หาก OpenEdge Version ไม่รองรับ `THROW` ตามรูปแบบที่ใช้ ให้ใช้ `ON ERROR UNDO, LEAVE` พร้อมตรวจ `ERROR-STATUS` และกำหนด Error Code หลังออกจาก Transaction Block

---

# 22. Checklist ทดสอบ End-to-End

## Connection

- [ ] SOAP Agent เชื่อม `sicuw`, `siccl`, `sicsyac`, `stat`, `gw_safe` ครบ
- [ ] `sicfn` เชื่อมก่อนอ่าน `arm010`
- [ ] Production ใช้ `CONDB`/`WRSCONCLM` ไม่ใช้ `DEVSERVER`
- [ ] ไม่มี `ALERT-BOX` บน Service Runtime

## JSON Mapping

- [ ] JSON มี Header ครบ
- [ ] มี `finance` Object
- [ ] `recovery` เป็น Array และมีอย่างน้อย 1 Element
- [ ] Amount รองรับ Decimal
- [ ] Date ผิดรูปแบบถูกส่งเป็น Error Response ไม่ทำให้ Session หลุด
- [ ] Backslash/Escape Character ไม่เสียหาย

## Premium Validation

- [ ] Claim/Policy ตรงกัน
- [ ] Claimant/Claim Item มีอยู่
- [ ] Nature ตรงกับ `clm120.loss`
- [ ] Payee พบใน Master
- [ ] User พบใน `xzm027`
- [ ] Duplicate Check ใช้ `paydet` รูปแบบเดียวกับข้อมูลที่บันทึก

## Transaction

- [ ] Document Number ไม่ซ้ำเมื่อยิงพร้อมกัน
- [ ] Error กลาง Process Rollback ทุก Table ของ Item นั้น
- [ ] `clm120`, `clm130`, `clm131`, `clm200`, `clm106`, `clmreq1`, `clm100` สอดคล้องกัน
- [ ] `ttClaim.reqno` ตรงกับ `clm200.docno`

## Response

- [ ] Success มี `requestType = W`
- [ ] Success มี `requestNo`
- [ ] Success มี `statusFlag = YES`
- [ ] Error Code ไม่ซ้ำ
- [ ] Error ระบุได้ถึง List Number ที่มีปัญหา
- [ ] Response JSON เป็น JSON Object/Array จริง ไม่ต้องแก้ด้วย String Replace

## Files and Logs

- [ ] Service Account เขียน `D:\WebOs` ได้
- [ ] Service Account เขียน `D:\TEMP\WSD_TranTypeW` ได้
- [ ] CSV ใช้ `APPEND`
- [ ] File Name ไม่ชนกันเมื่อยิงหลาย Request
- [ ] Input Log ไม่บันทึกข้อมูลอ่อนไหวเกินความจำเป็น เช่น Tax ID หรือ Account Number แบบเต็ม

---

# 23. สรุป Process

ระบบนี้แบ่งหน้าที่ออกเป็นสามชั้นชัดเจน:

- `WCZGENRC0.p` เป็น Integration Entry Point สำหรับ SOAP API และ Database Connection
- `WCZGENRC1.p` เป็น JSON Mapping, Request Validation และ Response Builder
- `WCZGENRC2.p` เป็น Premium Business Process สำหรับสร้าง Recovery Transaction Type `W`

เส้นทางสำเร็จคือ SOAP Request → Connect DB → Parse JSON → Map `recovery[]` เป็น `ttClaim` → Validate → สร้าง `wdata` → Generate Document Number → Create/Update Premium Tables → Update `ttClaim` → สร้าง Success JSON → ส่งกลับ SOAP API

ก่อน Production ควรแก้ Critical Issues ได้แก่ `sicfn` Connection, Transaction Boundary, Concurrent Document Number, CSV Append, Date Error Handling และ Decimal Assignment เพื่อป้องกัน Runtime Error, Document Number ซ้ำ และข้อมูล Premium ถูกสร้างไม่ครบชุด
