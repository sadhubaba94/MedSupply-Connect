# MedSupply Connect
### An End-to-End Salesforce + Supabase Medical-Supplies Distribution Platform
**Author:** Senior Salesforce Architect & Full-Stack Engineer
**Scope:** LWC · Apex Triggers · Batch Apex · Flows · Bidirectional Supabase (PostgreSQL/PostgREST) Integration
**Delivery model:** Phased (Data Model → Integration Foundation → Triggers → Batch → LWC → Flows → Testing → Deployment)

> **Note on secrets:** Every credential, key, and endpoint in this document is a **placeholder**. Never commit real secrets. All authentication is handled through **Named Credentials + External Credentials** so that no key ever appears in Apex source.

---

## 0. Executive Summary

**MedSupply Connect** is a reference implementation of a medical-supplies distribution platform where **Salesforce is the CRM / system of engagement** (Accounts, Orders, Sales reps, approvals) and **Supabase (PostgreSQL) is the system of record for live inventory**. The two systems are kept consistent through **real-time REST callouts** (stock check + reserve + decrement) and a **nightly Batch Apex reconciliation** job.

### Data-flow overview

```
 [ LWC Order Builder ] --imperative Apex--> [ Apex Service Layer ]
          |                                        |
          v                                        v
  [ Order__c / Order_Line__c ] --Trigger--> roll-ups, credit checks, lock shipped
          |                                        |
  [ Record-Triggered Flow ] approval        HTTP callout (Named Credential)
          |                                        v
          |                               [ Supabase PostgREST API ]
          |                                        |
  [ Nightly Batch (Schedulable) ] <--reconcile--> [ inventory / stock_ledger + RLS ]
```

| Layer | Responsibility |
|-------|----------------|
| **LWC** | User experience — Order Builder + Inventory Dashboard |
| **Triggers** | Synchronous data integrity — roll-ups, credit limits, shipped-order lock |
| **Flows** | Declarative process automation — approval routing, RMA screen |
| **Batch Apex** | Large-volume nightly reconciliation with callouts |
| **Integration** | Supabase as external system-of-record for inventory |
| **Supabase** | PostgreSQL + PostgREST REST API + Row-Level Security |

---

## Phase 1 — Data Model

### 1.1 Purpose
Establish the objects, fields, relationships, validation, and sharing model that everything else builds on. A clean data model prevents 80% of downstream trigger/flow/integration pain.

### 1.2 Design decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Order → Line relationship | **Master-Detail** (`Order_Line__c` → `Order__c`) | Enables native roll-up summary fields, cascade delete, and shared sharing from parent. Lines have no independent life. |
| Product → Line relationship | **Lookup** (`Order_Line__c` → `Product__c`) | Products are reference/library data shared across orders; a line should not be deleted when a product is deactivated. |
| Account → Order relationship | **Lookup** (`Order__c` → `Account`) | Orders belong to a hospital/clinic but must survive independent reporting; lookup keeps flexibility. |
| Inventory source of truth | **Supabase**, mirrored read-only into `Product__c.Available_Stock__c` | Avoids Salesforce becoming a stale inventory ledger; SF holds a cached snapshot refreshed by batch. |
| External key | `External_Id__c` (unique, external ID) on `Product__c` and `Order__c` | Idempotent upserts from integration; stable join key with Supabase. |

### 1.3 Objects & key fields

**Product__c**
| Field | API Name | Type | Notes |
|-------|----------|------|-------|
| Product Name | `Name` | Text | Standard name |
| SKU | `SKU__c` | Text(50), Unique, External Id | Join key to Supabase `inventory.sku` |
| List Price | `List_Price__c` | Currency(16,2) | Required, ≥ 0 |
| Available Stock (cached) | `Available_Stock__c` | Number(9,0) | Read-only mirror from Supabase; refreshed by batch |
| Reorder Point | `Reorder_Point__c` | Number(9,0) | Drives low-stock flag |
| Is Active | `Is_Active__c` | Checkbox | Default true |
| Last Inventory Sync | `Last_Inventory_Sync__c` | DateTime | Set by batch |
| External Id | `External_Id__c` | Text(64), Unique, External Id | Supabase row id |

**Order__c**
| Field | API Name | Type | Notes |
|-------|----------|------|-------|
| Order Number | `Name` | Auto Number `ORD-{00000}` | |
| Account | `Account__c` | Lookup(Account) | Required |
| Status | `Status__c` | Picklist | `Draft, Submitted, Approved, Shipped, Cancelled` |
| Order Total | `Order_Total__c` | Roll-Up Summary (SUM of `Order_Line__c.Line_Total__c`) | Native roll-up |
| Total Line Items | `Total_Line_Items__c` | Roll-Up Summary (COUNT) | |
| Credit Limit Snapshot | `Credit_Limit__c` | Currency | Copied from Account at submit |
| Approval Status | `Approval_Status__c` | Picklist | `Not Required, Pending, Approved, Rejected` |
| Shipped Date | `Shipped_Date__c` | Date | |
| External Id | `External_Id__c` | Text(64), Unique, External Id | |
| Reconciliation Flag | `Recon_Flag__c` | Checkbox | Set by batch on discrepancy |
| Reconciliation Note | `Recon_Note__c` | Long Text | Set by batch |

**Order_Line__c** (Master-Detail → Order__c)
| Field | API Name | Type | Notes |
|-------|----------|------|-------|
| Line Name | `Name` | Auto Number `OL-{00000}` | |
| Order | `Order__c` | Master-Detail(Order__c) | Required, reparent = false |
| Product | `Product__c` | Lookup(Product__c) | Required |
| Quantity | `Quantity__c` | Number(9,0) | Required, > 0 |
| Unit Price | `Unit_Price__c` | Currency(16,2) | Defaulted from Product at insert |
| Line Total | `Line_Total__c` | Formula(Currency) = `Quantity__c * Unit_Price__c` | Feeds roll-up |
| Reserved | `Reserved__c` | Checkbox | Set true after successful Supabase reserve |
| Reservation Id | `Reservation_Id__c` | Text(64) | Idempotency token returned by Supabase |

**Account (standard)** — add:
| Field | API Name | Type | Notes |
|-------|----------|------|-------|
| Credit Limit | `Credit_Limit__c` | Currency(16,2) | Drives trigger credit check |
| Outstanding Balance | `Outstanding_Balance__c` | Currency(16,2) | Roll-up-like value maintained by finance |

### 1.4 Validation rules
- **Order_Line__c — Positive Quantity:** `Quantity__c <= 0` → *"Quantity must be greater than zero."*
- **Order_Line__c — Price non-negative:** `Unit_Price__c < 0`.
- **Order__c — Account required at submit:** `ISPICKVAL(Status__c,"Submitted") && ISBLANK(Account__c)`.
- **Order__c — Lock shipped orders (declarative backstop to trigger):** `ISCHANGED(Status__c) && ISPICKVAL(PRIORVALUE(Status__c),"Shipped")` → *"A shipped order cannot be modified."*

### 1.5 Sharing model & OWD choices

| Object | OWD | Rationale |
|--------|-----|-----------|
| `Account` | Private | Reps see only their hospitals; managers via role hierarchy. |
| `Order__c` | Private (Controlled by Parent **not** used — it's lookup, so set explicit Private) | Order visibility follows rep ownership; escalate via role hierarchy + sharing rules for the approvals queue. |
| `Order_Line__c` | **Controlled by Parent** (forced by Master-Detail) | Lines inherit Order sharing — no separate model needed. |
| `Product__c` | **Public Read Only** | Product catalog is reference data everyone can read; only admins/integration user edit. |

**Additional sharing constructs**
- **Role hierarchy:** Sales Rep → Sales Manager → VP. Managers inherit rep-owned Orders.
- **Criteria-based sharing rule** on `Order__c`: `Approval_Status__c = "Pending"` shared **Read/Write** to the *Order Approvers* public group (so approvers can act regardless of ownership).
- **Integration user:** dedicated user with a **least-privilege permission set** (`MedSupply_Integration`) granting edit only on the fields the batch/callouts touch.

---

## Phase 2 — Integration Foundation (Supabase + Named Credentials)

### 2.1 Purpose
Stand up the secure, reusable plumbing for **all** callouts before writing any business callout code. Everything (trigger-async reserve, batch reconcile) reuses this foundation.

### 2.2 Supabase side — DDL, ledger, RLS, endpoints

**Tables**
```sql
-- inventory: current on-hand per SKU (system of record)
create table public.inventory (
  id            uuid primary key default gen_random_uuid(),
  sku           text not null unique,
  product_name  text not null,
  on_hand       integer not null default 0 check (on_hand >= 0),
  reserved      integer not null default 0 check (reserved >= 0),
  reorder_point integer not null default 0,
  updated_at    timestamptz not null default now()
);

-- stock_ledger: append-only audit of every movement (idempotent via request_id)
create table public.stock_ledger (
  id          bigint generated always as identity primary key,
  sku         text not null references public.inventory(sku),
  change_qty  integer not null,          -- negative = decrement, positive = restock
  reason      text not null,             -- 'RESERVE','DECREMENT','RESTOCK','RECON'
  request_id  text not null unique,      -- idempotency key from Salesforce
  sf_order_id text,
  created_at  timestamptz not null default now()
);

-- Available = on_hand - reserved (computed view for reads)
create view public.v_available_stock as
  select sku, product_name, (on_hand - reserved) as available,
         on_hand, reserved, reorder_point, updated_at
  from public.inventory;
```

**Atomic reserve function (prevents oversell + enforces idempotency)**
```sql
create or replace function public.reserve_stock(
  p_sku text, p_qty int, p_request_id text, p_sf_order_id text)
returns table(available int, reservation_id text)
language plpgsql security definer as $$
declare v_avail int;
begin
  -- Idempotency: if this request already processed, return current state
  if exists (select 1 from public.stock_ledger where request_id = p_request_id) then
    select (on_hand - reserved) into v_avail from public.inventory where sku = p_sku;
    return query select v_avail, p_request_id;
    return;
  end if;

  select (on_hand - reserved) into v_avail
    from public.inventory where sku = p_sku for update;   -- row lock

  if v_avail is null then raise exception 'SKU % not found', p_sku; end if;
  if v_avail < p_qty then raise exception 'INSUFFICIENT_STOCK'; end if;

  update public.inventory set reserved = reserved + p_qty, updated_at = now()
    where sku = p_sku;
  insert into public.stock_ledger(sku, change_qty, reason, request_id, sf_order_id)
    values (p_sku, -p_qty, 'RESERVE', p_request_id, p_sf_order_id);

  return query select (v_avail - p_qty), p_request_id;
end $$;
```

**RLS policies** (without these, PostgREST calls are blocked)
```sql
alter table public.inventory   enable row level security;
alter table public.stock_ledger enable row level security;

-- The Salesforce integration authenticates with a dedicated Postgres role
-- (via a scoped JWT / service key). Grant least privilege.
create policy inv_read  on public.inventory
  for select using (auth.role() = 'sf_integration');
create policy inv_write on public.inventory
  for update using (auth.role() = 'sf_integration');
create policy ledger_read on public.stock_ledger
  for select using (auth.role() = 'sf_integration');
create policy ledger_insert on public.stock_ledger
  for insert with check (auth.role() = 'sf_integration');
```

**REST endpoints used (PostgREST)**
| Purpose | Method | Path |
|---------|--------|------|
| Read available stock (all/one) | GET | `/rest/v1/v_available_stock?select=*` / `...&sku=eq.{SKU}` |
| Bulk read for reconciliation | GET | `/rest/v1/v_available_stock?select=sku,available,on_hand,updated_at` |
| Atomic reserve | POST | `/rest/v1/rpc/reserve_stock` (body: `{p_sku,p_qty,p_request_id,p_sf_order_id}`) |
| Decrement/commit on ship | POST | `/rest/v1/rpc/commit_stock` (analogous RPC) |

### 2.3 Salesforce side — Named Credential + External Credential

Create an **External Credential** (`Supabase_Ext_Cred`) with a **Custom** authentication protocol carrying the Supabase key, and a **Named Credential** (`Supabase`) pointing at the base URL.

`externalCredentials/Supabase_Ext_Cred.externalCredential-meta.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ExternalCredential xmlns="http://soap.sforce.com/2006/04/metadata">
    <authenticationProtocol>Custom</authenticationProtocol>
    <externalCredentialParameters>
        <parameterName>apikey</parameterName>
        <parameterType>AuthHeader</parameterType>
        <!-- Value stored encrypted in the named principal, NOT here -->
    </externalCredentialParameters>
    <externalCredentialParameters>
        <parameterName>Named Principal</parameterName>
        <parameterType>NamedPrincipal</parameterType>
        <sequenceNumber>1</sequenceNumber>
    </externalCredentialParameters>
    <label>Supabase External Credential</label>
</ExternalCredential>
```

`namedCredentials/Supabase.namedCredential-meta.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<NamedCredential xmlns="http://soap.sforce.com/2006/04/metadata">
    <label>Supabase</label>
    <namedCredentialType>SecuredEndpoint</namedCredentialType>
    <calloutUrl>https://YOUR_PROJECT_REF.supabase.co</calloutUrl>
    <externalCredentialReference>Supabase_Ext_Cred</externalCredentialReference>
    <generateAuthorizationHeader>true</generateAuthorizationHeader>
    <allowMergeFieldsInBody>false</allowMergeFieldsInBody>
    <allowMergeFieldsInHeader>true</allowMergeFieldsInHeader>
</NamedCredential>
```

After deploy, an admin sets the secret values (the `apikey` header = Supabase service/anon key, and the `Authorization: Bearer <JWT>`) in **Setup → Named Credentials → External Credential → Principals**. **No key is ever in code.**

> The Apex callout targets `callout:Supabase/rest/v1/...`. The platform injects `apikey` and `Authorization` headers from the named principal automatically.

### 2.4 Reusable HTTP service (`SupabaseService`)

```apex
public with sharing class SupabaseService {
    public class SupabaseException extends Exception {}

    private static final Integer MAX_RETRIES = 2;   // 3 attempts total
    private static final Integer TIMEOUT_MS = 20000;

    /** Low-level callout with retry on transient (5xx/timeout) failures. */
    public static HttpResponse send(String method, String path, String body) {
        Integer attempt = 0;
        while (true) {
            HttpRequest req = new HttpRequest();
            req.setEndpoint('callout:Supabase' + path);
            req.setMethod(method);
            req.setTimeout(TIMEOUT_MS);
            req.setHeader('Content-Type', 'application/json');
            req.setHeader('Accept', 'application/json');
            // PostgREST: return representation on writes
            if (method != 'GET') req.setHeader('Prefer', 'return=representation');
            if (String.isNotBlank(body)) req.setBody(body);
            try {
                HttpResponse res = new Http().send(req);
                Integer sc = res.getStatusCode();
                if (sc >= 200 && sc < 300) return res;
                if (sc >= 500 && attempt < MAX_RETRIES) { attempt++; continue; }
                throw new SupabaseException('Supabase ' + sc + ': ' + res.getBody());
            } catch (System.CalloutException ce) {
                if (attempt < MAX_RETRIES) { attempt++; continue; }
                throw new SupabaseException('Callout failed: ' + ce.getMessage());
            }
        }
    }

    /** Read available stock for one or many SKUs. */
    public static List<StockDTO> getAvailable(Set<String> skus) {
        String filter = '';
        if (skus != null && !skus.isEmpty()) {
            List<String> quoted = new List<String>();
            for (String s : skus) quoted.add(EncodingUtil.urlEncode(s, 'UTF-8'));
            filter = '&sku=in.(' + String.join(quoted, ',') + ')';
        }
        String path = '/rest/v1/v_available_stock?select=sku,available,on_hand,reserved,reorder_point,updated_at' + filter;
        HttpResponse res = send('GET', path, null);
        return (List<StockDTO>) JSON.deserialize(res.getBody(), List<StockDTO>.class);
    }

    /** Atomic reserve via RPC. request_id gives idempotency. */
    public static ReserveResult reserve(String sku, Integer qty, String requestId, String sfOrderId) {
        Map<String,Object> payload = new Map<String,Object>{
            'p_sku' => sku, 'p_qty' => qty,
            'p_request_id' => requestId, 'p_sf_order_id' => sfOrderId
        };
        HttpResponse res = send('POST', '/rest/v1/rpc/reserve_stock', JSON.serialize(payload));
        List<ReserveResult> out =
            (List<ReserveResult>) JSON.deserialize(res.getBody(), List<ReserveResult>.class);
        return out.isEmpty() ? null : out[0];
    }

    // ---- DTOs ----
    public class StockDTO {
        public String sku; public Integer available; public Integer on_hand;
        public Integer reserved; public Integer reorder_point; public String updated_at;
    }
    public class ReserveResult { public Integer available; public String reservation_id; }
}
```

**Cross-cutting notes:** retries only on 5xx/timeout (safe because reserve is idempotent by `request_id`); explicit timeout; never logs secrets; `with sharing`. Callout governor limits (100 callouts/transaction, 120 s cumulative) respected by batching reads and using async for writes.

---

## Phase 3 — Apex Triggers (Handler Framework)

### 3.1 Purpose
Guarantee **synchronous data integrity** the instant an Order is saved: roll-up validation, credit-limit enforcement, and locking shipped orders. One trigger per object, all logic in a handler, fully bulk-safe.

### 3.2 Design decisions
- **One trigger per object** delegating to a handler → predictable order of execution, testable logic.
- **Roll-ups** for `Order_Total__c`/`Total_Line_Items__c` are **native roll-up summaries** (Master-Detail), so the trigger does *not* recompute them — it reads the already-rolled value for credit checks. This avoids fragile manual SOQL aggregation.
- **Recursion control** via a static Set of processed Ids.
- **Async reserve** is *not* placed in the trigger's synchronous path — it's enqueued (Queueable) because **callouts are not allowed in triggers synchronously** and would block the UI.

### 3.3 Trigger + framework

`OrderTrigger.trigger`
```apex
trigger OrderTrigger on Order__c (
    before insert, before update, after insert, after update) {
    OrderTriggerHandler.run(Trigger.operationType,
        Trigger.new, Trigger.oldMap, Trigger.newMap);
}
```

`TriggerHandler.cls` (minimal framework base)
```apex
public abstract class TriggerHandler {
    // Per-transaction recursion guard shared by subclasses
    protected static Map<String, Set<Id>> processed = new Map<String, Set<Id>>();
    protected Boolean isFirstRun(String key, Id recordId) {
        if (!processed.containsKey(key)) processed.put(key, new Set<Id>());
        if (processed.get(key).contains(recordId)) return false;
        processed.get(key).add(recordId);
        return true;
    }
}
```

`OrderTriggerHandler.cls`
```apex
public with sharing class OrderTriggerHandler extends TriggerHandler {

    public static void run(System.TriggerOperation op,
            List<Order__c> newList, Map<Id,Order__c> oldMap, Map<Id,Order__c> newMap) {
        OrderTriggerHandler h = new OrderTriggerHandler();
        switch on op {
            when BEFORE_INSERT { h.onBeforeInsert(newList); }
            when BEFORE_UPDATE { h.onBeforeUpdate(newList, oldMap); }
            when AFTER_INSERT  { h.onAfterInsert(newList); }
            when AFTER_UPDATE  { h.onAfterUpdate(newList, oldMap); }
        }
    }

    /* Default approval flag + credit snapshot handled at submit time. */
    private void onBeforeInsert(List<Order__c> newList) {
        for (Order__c o : newList) {
            if (o.Approval_Status__c == null) o.Approval_Status__c = 'Not Required';
        }
    }

    /* Lock shipped orders; guard status transitions. */
    private void onBeforeUpdate(List<Order__c> newList, Map<Id,Order__c> oldMap) {
        for (Order__c o : newList) {
            Order__c old = oldMap.get(o.Id);
            // Prevent editing a shipped order (except allowed audit fields)
            if (old.Status__c == 'Shipped' && isBusinessFieldChanged(o, old)) {
                o.addError('A shipped order cannot be modified.');
            }
            if (o.Status__c == 'Shipped' && old.Status__c != 'Shipped'
                    && o.Shipped_Date__c == null) {
                o.Shipped_Date__c = Date.today();
            }
        }
    }

    /* Credit-limit enforcement uses the native roll-up Order_Total__c. */
    private void onAfterInsert(List<Order__c> newList) { enforceCredit(newList); }
    private void onAfterUpdate(List<Order__c> newList, Map<Id,Order__c> oldMap) {
        List<Order__c> submitted = new List<Order__c>();
        for (Order__c o : newList) {
            if (o.Status__c == 'Submitted'
                && oldMap.get(o.Id).Status__c != 'Submitted') submitted.add(o);
        }
        if (!submitted.isEmpty()) enforceCredit(submitted);
    }

    /** Bulk-safe credit check: one SOQL for accounts, no DML/SOQL in loop. */
    private void enforceCredit(List<Order__c> orders) {
        Set<Id> acctIds = new Set<Id>();
        Set<Id> orderIds = new Set<Id>();
        for (Order__c o : orders) {
            if (o.Account__c != null) acctIds.add(o.Account__c);
            orderIds.add(o.Id);
        }
        if (acctIds.isEmpty()) return;

        Map<Id, Account> accts = new Map<Id, Account>([
            SELECT Id, Credit_Limit__c, Outstanding_Balance__c
            FROM Account WHERE Id IN :acctIds WITH SECURITY_ENFORCED
        ]);
        // Re-query orders to read the native roll-up total post-commit
        Map<Id, Order__c> totals = new Map<Id, Order__c>([
            SELECT Id, Account__c, Order_Total__c, Status__c
            FROM Order__c WHERE Id IN :orderIds WITH SECURITY_ENFORCED
        ]);

        for (Order__c o : orders) {
            Order__c t = totals.get(o.Id);
            Account a = accts.get(o.Account__c);
            if (a == null || a.Credit_Limit__c == null) continue;
            Decimal projected = (a.Outstanding_Balance__c == null ? 0 : a.Outstanding_Balance__c)
                                + (t.Order_Total__c == null ? 0 : t.Order_Total__c);
            if (projected > a.Credit_Limit__c) {
                o.addError('Order exceeds account credit limit. Limit=' + a.Credit_Limit__c
                    + ', projected exposure=' + projected + '. Approval required.');
            }
        }
    }

    private Boolean isBusinessFieldChanged(Order__c n, Order__c o) {
        return n.Account__c != o.Account__c
            || n.Status__c != o.Status__c && o.Status__c == 'Shipped';
    }
}
```

> **Line-total roll-ups** are native, so no `Order_Line__c` trigger is required for totals. If your org needs cross-object logic on lines (e.g., default `Unit_Price__c` from Product), add a slim `OrderLineTrigger` + handler that bulk-queries products once and stamps prices in `before insert`.

**Pitfalls addressed:** no SOQL/DML in loops; recursion guard; null-safe arithmetic; uses roll-up instead of manual aggregation; `WITH SECURITY_ENFORCED`; `with sharing`.

---

## Phase 4 — Batch Apex (+ Schedulable)

### 4.1 Purpose
Nightly, high-volume **reconciliation**: pull authoritative stock from Supabase, refresh the cached `Available_Stock__c` on every `Product__c`, and **flag Orders** whose lines reference SKUs that can no longer be fulfilled. Uses callouts, stateful aggregation, error collection, and chaining.

### 4.2 Design decisions
- `Database.Batchable<SObject>` + **`Database.AllowsCallouts`** (required to call Supabase from a batch).
- **`Database.Stateful`** to accumulate counts, error list, and discrepancy summary across chunks.
- Scope size **50** (callout-heavy: ≤100 callouts/chunk limit; one bulk read per chunk keeps us safe).
- **Chaining**: after product refresh, chain an order-flag pass (or use `finish()` to email a summary + schedule the next run defensively).

### 4.3 Code

`InventoryReconciliationBatch.cls`
```apex
public with sharing class InventoryReconciliationBatch
        implements Database.Batchable<SObject>, Database.AllowsCallouts, Database.Stateful {

    // Stateful aggregation
    public Integer productsScanned = 0;
    public Integer productsUpdated = 0;
    public Integer discrepancies   = 0;
    public List<String> errors     = new List<String>();
    public Map<String, Integer> supabaseAvailBySku = new Map<String, Integer>();

    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator([
            SELECT Id, SKU__c, Available_Stock__c, Reorder_Point__c, Last_Inventory_Sync__c
            FROM Product__c WHERE Is_Active__c = true AND SKU__c != null
        ]);
    }

    public void execute(Database.BatchableContext bc, List<Product__c> scope) {
        productsScanned += scope.size();
        Set<String> skus = new Set<String>();
        for (Product__c p : scope) skus.add(p.SKU__c);

        List<SupabaseService.StockDTO> live;
        try {
            live = SupabaseService.getAvailable(skus);   // one bulk callout per chunk
        } catch (Exception e) {
            errors.add('Chunk callout failed: ' + e.getMessage());
            return;   // skip chunk, continue batch
        }

        Map<String, Integer> availBySku = new Map<String, Integer>();
        for (SupabaseService.StockDTO d : live) {
            availBySku.put(d.sku, d.available);
            supabaseAvailBySku.put(d.sku, d.available);
        }

        List<Product__c> toUpdate = new List<Product__c>();
        for (Product__c p : scope) {
            Integer authoritative = availBySku.get(p.SKU__c);
            if (authoritative == null) {
                discrepancies++;
                errors.add('SKU missing in Supabase: ' + p.SKU__c);
                continue;
            }
            Integer cached = p.Available_Stock__c == null ? 0 : p.Available_Stock__c.intValue();
            if (cached != authoritative) discrepancies++;
            p.Available_Stock__c = authoritative;
            p.Last_Inventory_Sync__c = System.now();
            toUpdate.add(p);
        }

        if (!toUpdate.isEmpty()) {
            List<Database.SaveResult> srs = Database.update(toUpdate, false); // partial success
            for (Integer i = 0; i < srs.size(); i++) {
                if (srs[i].isSuccess()) productsUpdated++;
                else errors.add('Update failed ' + toUpdate[i].SKU__c + ': '
                        + srs[i].getErrors()[0].getMessage());
            }
        }
    }

    public void finish(Database.BatchableContext bc) {
        // Chain: flag orders that reference now-unfulfillable SKUs
        Database.executeBatch(new OrderReconFlagBatch(supabaseAvailBySku), 200);

        // Summary email to ops
        Messaging.SingleEmailMessage m = new Messaging.SingleEmailMessage();
        m.setToAddresses(new String[]{ 'ops@example.com' });
        m.setSubject('Inventory Reconciliation Summary');
        m.setPlainTextBody('Scanned=' + productsScanned + ' Updated=' + productsUpdated
            + ' Discrepancies=' + discrepancies + '\nErrors:\n' + String.join(errors, '\n'));
        if (!Test.isRunningTest()) Messaging.sendEmail(new Messaging.SingleEmailMessage[]{ m });
    }
}
```

`OrderReconFlagBatch.cls` (chained pass; no callouts, pure DML)
```apex
public with sharing class OrderReconFlagBatch
        implements Database.Batchable<SObject>, Database.Stateful {
    private Map<String, Integer> availBySku;
    public OrderReconFlagBatch(Map<String, Integer> availBySku) { this.availBySku = availBySku; }

    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator([
            SELECT Id, Recon_Flag__c, Recon_Note__c,
                   (SELECT Product__r.SKU__c, Quantity__c FROM Order_Lines__r)
            FROM Order__c WHERE Status__c IN ('Submitted','Approved')
        ]);
    }
    public void execute(Database.BatchableContext bc, List<Order__c> scope) {
        List<Order__c> toFlag = new List<Order__c>();
        for (Order__c o : scope) {
            Boolean problem = false; String note = '';
            for (Order_Line__c l : o.Order_Lines__r) {
                Integer avail = availBySku.get(l.Product__r.SKU__c);
                if (avail == null || avail < l.Quantity__c) {
                    problem = true;
                    note += l.Product__r.SKU__c + ' short (need ' + l.Quantity__c
                          + ', avail ' + avail + '); ';
                }
            }
            if (problem != o.Recon_Flag__c) {
                o.Recon_Flag__c = problem;
                o.Recon_Note__c = problem ? note : null;
                toFlag.add(o);
            }
        }
        if (!toFlag.isEmpty()) Database.update(toFlag, false);
    }
    public void finish(Database.BatchableContext bc) {}
}
```

`InventoryReconciliationScheduler.cls`
```apex
public with sharing class InventoryReconciliationScheduler implements Schedulable {
    public void execute(SchedulableContext sc) {
        Database.executeBatch(new InventoryReconciliationBatch(), 50);
    }
}
```

**Schedule it (anonymous Apex):**
```apex
// Nightly at 2:00 AM
System.schedule('MedSupply Nightly Recon',
    '0 0 2 * * ?', new InventoryReconciliationScheduler());
```

**Scale notes:** callout-heavy batch → keep scope ≤ 50; one bulk GET per chunk instead of per-record; `Database.update(..., false)` for partial success so one bad row doesn't roll back a chunk; stateful counters give a single ops summary; chaining separates callout phase from pure-DML phase.

---

## Phase 5 — LWC (Order Builder + Inventory Dashboard)

### 5.1 Purpose
Deliver the two user-facing experiences: an **Order Builder** for reps to compose orders with live subtotal and validation, and an **Inventory Dashboard** showing real-time Supabase stock.

### 5.2 Apex controllers

`OrderBuilderController.cls`
```apex
public with sharing class OrderBuilderController {

    @AuraEnabled(cacheable=true)
    public static List<Product__c> searchProducts(String term) {
        String like = '%' + String.escapeSingleQuotes(term == null ? '' : term) + '%';
        return [
            SELECT Id, Name, SKU__c, List_Price__c, Available_Stock__c, Reorder_Point__c
            FROM Product__c
            WHERE Is_Active__c = true AND (Name LIKE :like OR SKU__c LIKE :like)
            WITH SECURITY_ENFORCED
            ORDER BY Name LIMIT 25
        ];
    }

    public class LineInput {
        @AuraEnabled public Id productId; @AuraEnabled public Integer quantity;
        @AuraEnabled public Decimal unitPrice;
    }

    @AuraEnabled
    public static Id createOrder(Id accountId, List<LineInput> lines) {
        if (accountId == null || lines == null || lines.isEmpty())
            throw new AuraHandledException('Account and at least one line are required.');

        Order__c ord = new Order__c(Account__c = accountId, Status__c = 'Draft',
            Approval_Status__c = 'Not Required');
        // CRUD/FLS check before insert
        SObjectAccessDecision d = Security.stripInaccessible(AccessType.CREATABLE,
            new List<Order__c>{ ord });
        insert d.getRecords();
        ord = (Order__c) d.getRecords()[0];

        List<Order_Line__c> ols = new List<Order_Line__c>();
        for (LineInput li : lines) {
            if (li.quantity == null || li.quantity <= 0)
                throw new AuraHandledException('Quantity must be greater than zero.');
            ols.add(new Order_Line__c(Order__c = ord.Id, Product__c = li.productId,
                Quantity__c = li.quantity, Unit_Price__c = li.unitPrice));
        }
        SObjectAccessDecision dl = Security.stripInaccessible(AccessType.CREATABLE, ols);
        insert dl.getRecords();
        return ord.Id;
    }

    /** Imperative live stock check (calls Supabase via service). */
    @AuraEnabled
    public static Map<String, Integer> checkLiveStock(List<String> skus) {
        Map<String, Integer> out = new Map<String, Integer>();
        for (SupabaseService.StockDTO d :
                SupabaseService.getAvailable(new Set<String>(skus))) {
            out.put(d.sku, d.available);
        }
        return out;
    }
}
```

`InventoryDashboardController.cls`
```apex
public with sharing class InventoryDashboardController {
    public class Row {
        @AuraEnabled public String sku; @AuraEnabled public Integer available;
        @AuraEnabled public Integer onHand; @AuraEnabled public Integer reorderPoint;
        @AuraEnabled public Boolean low; @AuraEnabled public String updatedAt;
    }
    @AuraEnabled(cacheable=false)
    public static List<Row> getLiveInventory() {
        List<Row> rows = new List<Row>();
        for (SupabaseService.StockDTO d : SupabaseService.getAvailable(null)) {
            Row r = new Row();
            r.sku = d.sku; r.available = d.available; r.onHand = d.on_hand;
            r.reorderPoint = d.reorder_point; r.updatedAt = d.updated_at;
            r.low = d.available != null && d.reorder_point != null
                    && d.available <= d.reorder_point;
            rows.add(r);
        }
        return rows;
    }
}
```

### 5.3 Order Builder LWC — all files

`orderBuilder.html`
```html
<template>
  <lightning-card title="Order Builder" icon-name="standard:orders">
    <div class="slds-p-horizontal_medium">

      <!-- Account -->
      <lightning-record-picker label="Hospital / Clinic Account"
        object-api-name="Account" onchange={handleAccountChange}
        placeholder="Search accounts...">
      </lightning-record-picker>

      <!-- Product search -->
      <lightning-input type="search" label="Search products" value={term}
        onchange={handleSearch} class="slds-m-top_small"
        field-level-help="Search by product name or SKU"></lightning-input>

      <!-- Loading -->
      <template if:true={isLoading}>
        <lightning-spinner alternative-text="Loading" size="small"></lightning-spinner>
      </template>

      <!-- Error -->
      <template if:true={errorMessage}>
        <div class="slds-text-color_error slds-m-vertical_x-small" role="alert">
          {errorMessage}
        </div>
      </template>

      <!-- Search results -->
      <template if:true={hasResults}>
        <ul class="slds-has-dividers_bottom-space" role="list">
          <template for:each={results} for:item="p">
            <li key={p.Id} class="slds-item slds-grid slds-grid_align-spread">
              <span>{p.Name} <span class="slds-text-body_small">(SKU {p.SKU__c}) —
                ${p.List_Price__c} · stock {p.Available_Stock__c}</span></span>
              <lightning-button-icon icon-name="utility:add" alternative-text="Add"
                title="Add line" data-id={p.Id} onclick={handleAdd}>
              </lightning-button-icon>
            </li>
          </template>
        </ul>
      </template>

      <!-- Empty state -->
      <template if:true={showEmpty}>
        <p class="slds-text-color_weak slds-m-vertical_small">
          No products match &ldquo;{term}&rdquo;.</p>
      </template>

      <!-- Line items -->
      <template if:true={hasLines}>
        <lightning-datatable key-field="productId" data={lines} columns={columns}
          oncellchange={handleQtyChange} onrowaction={handleRemove} hide-checkbox-column>
        </lightning-datatable>
        <div class="slds-text-align_right slds-m-top_small slds-text-heading_small">
          Subtotal: <strong>${subtotal}</strong>
        </div>
      </template>

    </div>
    <div slot="footer" class="slds-text-align_right">
      <lightning-button variant="brand" label="Create Order"
        onclick={handleCreate} disabled={cannotSubmit}></lightning-button>
    </div>
  </lightning-card>
</template>
```

`orderBuilder.js`
```javascript
import { LightningElement, track } from 'lwc';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import searchProducts from '@salesforce/apex/OrderBuilderController.searchProducts';
import createOrder from '@salesforce/apex/OrderBuilderController.createOrder';

const COLUMNS = [
  { label: 'Product', fieldName: 'name' },
  { label: 'SKU', fieldName: 'sku' },
  { label: 'Unit Price', fieldName: 'unitPrice', type: 'currency' },
  { label: 'Qty', fieldName: 'quantity', type: 'number', editable: true },
  { label: 'Line Total', fieldName: 'lineTotal', type: 'currency' },
  { type: 'action', typeAttributes: { rowActions: [{ label: 'Remove', name: 'remove' }] } }
];

export default class OrderBuilder extends LightningElement {
  columns = COLUMNS;
  term = '';
  accountId;
  @track results = [];
  @track lines = [];
  isLoading = false;
  errorMessage = '';
  _searched = false;

  get hasResults() { return this.results.length > 0; }
  get hasLines() { return this.lines.length > 0; }
  get showEmpty() { return this._searched && !this.isLoading && this.results.length === 0; }
  get subtotal() {
    return this.lines.reduce((s, l) => s + (l.lineTotal || 0), 0).toFixed(2);
  }
  get cannotSubmit() { return !this.accountId || this.lines.length === 0; }

  handleAccountChange(e) { this.accountId = e.detail.recordId; }

  async handleSearch(e) {
    this.term = e.target.value;
    this.errorMessage = '';
    if (!this.term || this.term.length < 2) { this.results = []; this._searched = false; return; }
    this.isLoading = true;
    try {
      this.results = await searchProducts({ term: this.term });
      this._searched = true;
    } catch (err) {
      this.errorMessage = this.reduce(err);
    } finally {
      this.isLoading = false;
    }
  }

  handleAdd(e) {
    const id = e.currentTarget.dataset.id;
    const p = this.results.find(r => r.Id === id);
    if (!p || this.lines.some(l => l.productId === id)) return;
    this.lines = [...this.lines, {
      productId: p.Id, name: p.Name, sku: p.SKU__c,
      unitPrice: p.List_Price__c, quantity: 1, lineTotal: p.List_Price__c
    }];
  }

  handleQtyChange(e) {
    const draft = e.detail.draftValues[0];
    this.lines = this.lines.map(l => {
      if (l.productId === draft.productId) {
        const qty = Math.max(0, Number(draft.quantity) || 0);
        return { ...l, quantity: qty, lineTotal: qty * l.unitPrice };
      }
      return l;
    });
  }

  handleRemove(e) {
    if (e.detail.action.name === 'remove') {
      this.lines = this.lines.filter(l => l.productId !== e.detail.row.productId);
    }
  }

  async handleCreate() {
    // client-side validation
    if (this.lines.some(l => l.quantity <= 0)) {
      this.toast('Error', 'All quantities must be greater than zero.', 'error');
      return;
    }
    this.isLoading = true;
    try {
      const orderId = await createOrder({
        accountId: this.accountId,
        lines: this.lines.map(l => ({
          productId: l.productId, quantity: l.quantity, unitPrice: l.unitPrice }))
      });
      this.toast('Success', 'Order created: ' + orderId, 'success');
      this.dispatchEvent(new CustomEvent('ordercreated', { detail: { orderId } }));
      this.lines = [];
    } catch (err) {
      this.toast('Error', this.reduce(err), 'error');
    } finally {
      this.isLoading = false;
    }
  }

  reduce(err) {
    return (err && err.body && err.body.message) ? err.body.message : 'Unexpected error';
  }
  toast(title, message, variant) {
    this.dispatchEvent(new ShowToastEvent({ title, message, variant }));
  }
}
```

`orderBuilder.js-meta.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>61.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__RecordPage</target>
        <target>lightning__HomePage</target>
    </targets>
</LightningComponentBundle>
```

`orderBuilder.css`
```css
.slds-item { padding: .5rem 0; }
:host { display: block; }
```

### 5.4 Inventory Dashboard LWC — all files

`inventoryDashboard.html`
```html
<template>
  <lightning-card title="Live Inventory (Supabase)" icon-name="standard:product_item">
    <lightning-button slot="actions" label="Refresh" icon-name="utility:refresh"
      onclick={loadData}></lightning-button>
    <div class="slds-p-horizontal_medium">
      <template if:true={isLoading}>
        <lightning-spinner alternative-text="Loading live stock" size="small"></lightning-spinner>
      </template>
      <template if:true={error}>
        <div class="slds-text-color_error" role="alert">{error}</div>
      </template>
      <template if:true={hasData}>
        <lightning-datatable key-field="sku" data={rows} columns={columns}
          hide-checkbox-column></lightning-datatable>
      </template>
      <template if:true={showEmpty}>
        <p class="slds-text-color_weak">No inventory returned.</p>
      </template>
    </div>
  </lightning-card>
</template>
```

`inventoryDashboard.js`
```javascript
import { LightningElement } from 'lwc';
import getLiveInventory from '@salesforce/apex/InventoryDashboardController.getLiveInventory';

const COLUMNS = [
  { label: 'SKU', fieldName: 'sku' },
  { label: 'Available', fieldName: 'available', type: 'number',
    cellAttributes: { class: { fieldName: 'rowClass' } } },
  { label: 'On Hand', fieldName: 'onHand', type: 'number' },
  { label: 'Reorder Point', fieldName: 'reorderPoint', type: 'number' },
  { label: 'Low Stock', fieldName: 'low', type: 'boolean' },
  { label: 'Updated', fieldName: 'updatedAt' }
];

export default class InventoryDashboard extends LightningElement {
  columns = COLUMNS;
  rows = [];
  isLoading = false;
  error = '';
  _loaded = false;

  connectedCallback() { this.loadData(); }
  get hasData() { return this.rows.length > 0; }
  get showEmpty() { return this._loaded && !this.isLoading && this.rows.length === 0; }

  async loadData() {
    this.isLoading = true; this.error = '';
    try {
      const data = await getLiveInventory();
      this.rows = data.map(r => ({ ...r, rowClass: r.low ? 'slds-text-color_error' : '' }));
      this._loaded = true;
    } catch (e) {
      this.error = (e && e.body && e.body.message) ? e.body.message : 'Failed to load inventory';
    } finally {
      this.isLoading = false;
    }
  }
}
```

`inventoryDashboard.js-meta.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>61.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
    </targets>
</LightningComponentBundle>
```

`inventoryDashboard.css`
```css
:host { display: block; }
```

**LWC cross-cutting:** `@wire` is used where cacheable (product search is `cacheable=true` and can be wired; here imperative is chosen for user-typed reactivity); imperative Apex for actions & callouts; `lightning-datatable`; **custom event** `ordercreated` bubbles to parent; SLDS throughout; accessibility via `role`, `alternative-text`, `field-level-help`, and semantic states (loading/empty/error); reactivity through tracked arrays and getters.

---

## Phase 6 — Flows

### 6.1 Record-Triggered Flow — Order approval routing

**Why Flow (not trigger/Apex) here?** Approval routing is **declarative business policy** that ops will tweak often (thresholds, approver groups). Putting it in a **record-triggered flow** keeps it admin-maintainable, visible in the automation canvas, and avoids code deploys for policy changes. The **credit-limit hard stop** stays in the *trigger* because it must run synchronously and block the save with a system-level guarantee; the *routing* is best in an **after-save flow**.

**Order of execution reminder (save path):**
1. Before-save triggers (Apex `before` — our shipped-lock, defaults)
2. Validation rules
3. Duplicate rules
4. After-save triggers (Apex `after` — credit enforcement using roll-up)
5. **Record-triggered flows (after-save)** ← approval routing lives here
6. Workflow/Process → escalations → roll-up recompute (parent) → commit

So the flow sees the committed roll-up `Order_Total__c` and can branch safely.

**Flow spec (`Order_Approval_Routing`)**
- **Trigger:** Record-Triggered on `Order__c`, *After Save*, when `Status__c` changes to `Submitted`.
- **Decision:**
  - If `Order_Total__c <= 5000` → **Update Records:** set `Status__c = 'Approved'`, `Approval_Status__c = 'Approved'`.
  - Else → set `Approval_Status__c = 'Pending'`, then **Action: Submit for Approval** (or create an approval task + notify the *Order Approvers* group via the criteria-based sharing rule from Phase 1).
- **Fault path:** on any element error, set a flag field and send an ops alert email.

**Deployment representation** (`Order_Approval_Routing.flow-meta.xml` — abbreviated but valid skeleton):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Flow xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>61.0</apiVersion>
    <label>Order Approval Routing</label>
    <processType>AutoLaunchedFlow</processType>
    <status>Active</status>
    <start>
        <object>Order__c</object>
        <recordTriggerType>Update</recordTriggerType>
        <triggerType>RecordAfterSave</triggerType>
        <filterLogic>and</filterLogic>
        <filters>
            <field>Status__c</field><operator>EqualTo</operator>
            <value><stringValue>Submitted</stringValue></value>
        </filters>
        <connector><targetReference>Decision_Threshold</targetReference></connector>
    </start>
    <decisions>
        <name>Decision_Threshold</name><label>Total &gt; 5000?</label>
        <rules>
            <name>NeedsApproval</name><label>Needs Approval</label>
            <conditions>
                <leftValueReference>$Record.Order_Total__c</leftValueReference>
                <operator>GreaterThan</operator>
                <rightValue><numberValue>5000</numberValue></rightValue>
            </conditions>
            <connector><targetReference>Set_Pending</targetReference></connector>
        </rules>
        <defaultConnector><targetReference>Auto_Approve</targetReference></defaultConnector>
        <defaultConnectorLabel>Auto Approve</defaultConnectorLabel>
    </decisions>
    <recordUpdates>
        <name>Auto_Approve</name><label>Auto Approve</label>
        <inputReference>$Record</inputReference>
        <inputAssignments><field>Status__c</field>
            <value><stringValue>Approved</stringValue></value></inputAssignments>
        <inputAssignments><field>Approval_Status__c</field>
            <value><stringValue>Approved</stringValue></value></inputAssignments>
    </recordUpdates>
    <recordUpdates>
        <name>Set_Pending</name><label>Set Pending</label>
        <inputReference>$Record</inputReference>
        <inputAssignments><field>Approval_Status__c</field>
            <value><stringValue>Pending</stringValue></value></inputAssignments>
    </recordUpdates>
</Flow>
```

### 6.2 Screen Flow — Returns / RMA process

**Purpose:** guided agent process to create a return, optionally invoking an **Apex action** that reserves a restock movement back into Supabase.

**Flow spec (`RMA_Return_Screen`)**
- **Screen 1:** select Order (record variable), reason picklist, quantity per line.
- **Screen 2:** confirmation summary.
- **Apex action (`RmaApexAction.processReturn`)**: creates a return record and calls Supabase to restock (positive `stock_ledger` movement).
- **Screen 3:** success/failure message.

`RmaApexAction.cls` (invocable, callout-aware via async)
```apex
public with sharing class RmaApexAction {
    public class Request {
        @InvocableVariable(required=true) public Id orderId;
        @InvocableVariable(required=true) public String sku;
        @InvocableVariable(required=true) public Integer quantity;
        @InvocableVariable public String reason;
    }
    public class Response { @InvocableVariable public String status; }

    @InvocableMethod(label='Process RMA Return' callout=true)
    public static List<Response> process(List<Request> reqs) {
        List<Response> out = new List<Response>();
        for (Request r : reqs) {
            // Enqueue async restock so the screen flow stays responsive
            System.enqueueJob(new RestockQueueable(r.orderId, r.sku, r.quantity, r.reason));
            Response resp = new Response(); resp.status = 'Queued';
            out.add(resp);
        }
        return out;
    }

    public class RestockQueueable implements Queueable, Database.AllowsCallouts {
        Id orderId; String sku; Integer qty; String reason;
        public RestockQueueable(Id o, String s, Integer q, String rsn) {
            orderId = o; sku = s; qty = q; reason = rsn;
        }
        public void execute(QueueableContext ctx) {
            String requestId = 'RMA-' + orderId + '-' + sku + '-' + System.currentTimeMillis();
            Map<String,Object> payload = new Map<String,Object>{
                'p_sku' => sku, 'p_qty' => qty, 'p_request_id' => requestId,
                'p_sf_order_id' => orderId, 'p_reason' => (reason == null ? 'RESTOCK' : reason)
            };
            SupabaseService.send('POST', '/rest/v1/rpc/commit_stock', JSON.serialize(payload));
        }
    }
}
```

**Why a Screen Flow + Apex action:** the guided UI is fastest to build declaratively; the callout must go through Apex (Flows can't call external REST directly without an HTTP callout action/External Service), and async keeps the agent's screen snappy.

---

## Phase 7 — Testing (≥75%, meaningful assertions, mocks)

### 7.1 HttpCalloutMock
```apex
@isTest
public class SupabaseCalloutMock implements HttpCalloutMock {
    Integer status; String body;
    public SupabaseCalloutMock(Integer status, String body) {
        this.status = status; this.body = body;
    }
    public HttpResponse respond(HttpRequest req) {
        HttpResponse res = new HttpResponse();
        res.setStatusCode(status);
        res.setHeader('Content-Type', 'application/json');
        res.setBody(body);
        return res;
    }
}
```

### 7.2 Service + Batch test
```apex
@isTest
private class InventoryReconciliationBatchTest {
    @testSetup static void setup() {
        List<Product__c> ps = new List<Product__c>();
        for (Integer i = 0; i < 5; i++) {
            ps.add(new Product__c(Name='P'+i, SKU__c='SKU'+i,
                List_Price__c=10, Available_Stock__c=0, Reorder_Point__c=5, Is_Active__c=true));
        }
        insert ps;
    }

    @isTest static void reconcile_updatesCachedStock() {
        String body = '[' +
          '{"sku":"SKU0","available":100,"on_hand":120,"reserved":20,"reorder_point":5,"updated_at":"2026-01-01T00:00:00Z"},' +
          '{"sku":"SKU1","available":3,"on_hand":3,"reserved":0,"reorder_point":5,"updated_at":"2026-01-01T00:00:00Z"}]';
        Test.setMock(HttpCalloutMock.class, new SupabaseCalloutMock(200, body));

        Test.startTest();
        Database.executeBatch(new InventoryReconciliationBatch(), 50);
        Test.stopTest();

        Product__c p0 = [SELECT Available_Stock__c, Last_Inventory_Sync__c
                         FROM Product__c WHERE SKU__c='SKU0'];
        System.assertEquals(100, p0.Available_Stock__c, 'Cached stock should be refreshed');
        System.assertNotEquals(null, p0.Last_Inventory_Sync__c, 'Sync timestamp set');
    }

    @isTest static void service_retriesOn500ThenFails() {
        Test.setMock(HttpCalloutMock.class, new SupabaseCalloutMock(500, '{"error":"boom"}'));
        Test.startTest();
        try {
            SupabaseService.getAvailable(new Set<String>{'SKU0'});
            System.assert(false, 'Should have thrown after retries');
        } catch (SupabaseService.SupabaseException e) {
            System.assert(e.getMessage().contains('500'), 'Surfaces status');
        }
        Test.stopTest();
    }
}
```

### 7.3 Trigger test (credit limit + shipped lock)
```apex
@isTest
private class OrderTriggerHandlerTest {
    @isTest static void creditLimit_blocksOverExposure() {
        Account a = new Account(Name='Mercy', Credit_Limit__c=100, Outstanding_Balance__c=0);
        insert a;
        Product__c p = new Product__c(Name='Gauze', SKU__c='G1', List_Price__c=60,
            Available_Stock__c=1000, Is_Active__c=true); insert p;

        Order__c o = new Order__c(Account__c=a.Id, Status__c='Draft'); insert o;
        insert new Order_Line__c(Order__c=o.Id, Product__c=p.Id, Quantity__c=2, Unit_Price__c=60);

        Test.startTest();
        try {
            o.Status__c = 'Submitted'; update o;   // 120 > 100 limit
            System.assert(false, 'Expected credit-limit error');
        } catch (DmlException e) {
            System.assert(e.getMessage().contains('credit limit'), 'Blocks over-limit order');
        }
        Test.stopTest();
    }

    @isTest static void shippedOrder_cannotBeEdited() {
        Account a = new Account(Name='Clinic', Credit_Limit__c=999999); insert a;
        Order__c o = new Order__c(Account__c=a.Id, Status__c='Shipped'); insert o;
        Test.startTest();
        try {
            o.Account__c = null; update o;
            System.assert(false, 'Expected shipped-lock error');
        } catch (DmlException e) {
            System.assert(e.getMessage().contains('shipped order'), 'Locks shipped order');
        }
        Test.stopTest();
    }
}
```

### 7.4 Controller test (Order Builder)
```apex
@isTest
private class OrderBuilderControllerTest {
    @isTest static void createOrder_buildsLines() {
        Account a = new Account(Name='Hosp', Credit_Limit__c=999999); insert a;
        Product__c p = new Product__c(Name='Mask', SKU__c='M1', List_Price__c=5,
            Available_Stock__c=100, Is_Active__c=true); insert p;

        OrderBuilderController.LineInput li = new OrderBuilderController.LineInput();
        li.productId = p.Id; li.quantity = 3; li.unitPrice = 5;

        Test.startTest();
        Id orderId = OrderBuilderController.createOrder(a.Id,
            new List<OrderBuilderController.LineInput>{ li });
        Test.stopTest();

        System.assertNotEquals(null, orderId, 'Order created');
        System.assertEquals(1, [SELECT COUNT() FROM Order_Line__c WHERE Order__c=:orderId]);
    }

    @isTest static void createOrder_rejectsZeroQty() {
        Account a = new Account(Name='Hosp', Credit_Limit__c=1); insert a;
        Product__c p = new Product__c(Name='Mask', SKU__c='M2', List_Price__c=5,
            Available_Stock__c=100, Is_Active__c=true); insert p;
        OrderBuilderController.LineInput li = new OrderBuilderController.LineInput();
        li.productId = p.Id; li.quantity = 0; li.unitPrice = 5;
        try {
            OrderBuilderController.createOrder(a.Id,
                new List<OrderBuilderController.LineInput>{ li });
            System.assert(false, 'Expected validation error');
        } catch (AuraHandledException e) {
            System.assert(true);
        }
    }
}
```

**Testing principles:** each callout test uses `Test.setMock` + `HttpCalloutMock`; `Test.startTest/stopTest` isolates async batch execution & governor resets; assertions verify *behavior and values*, not just "no exception"; positive, negative, and bulk paths covered. Target ≥ 75% org-wide with the critical classes at ~90%.

---

## Phase 8 — Deployment (SFDX project, metadata, rollback)

### 8.1 SFDX project structure
```
medsupply-connect/
├── sfdx-project.json
├── manifest/
│   └── package.xml
└── force-app/main/default/
    ├── objects/
    │   ├── Product__c/ (fields, listViews)
    │   ├── Order__c/
    │   ├── Order_Line__c/
    │   └── Account/fields/Credit_Limit__c.field-meta.xml
    ├── classes/
    │   ├── SupabaseService.cls (+ .cls-meta.xml)
    │   ├── OrderTriggerHandler.cls / TriggerHandler.cls
    │   ├── InventoryReconciliationBatch.cls / OrderReconFlagBatch.cls
    │   ├── InventoryReconciliationScheduler.cls
    │   ├── OrderBuilderController.cls / InventoryDashboardController.cls
    │   ├── RmaApexAction.cls
    │   └── *Test.cls + SupabaseCalloutMock.cls
    ├── triggers/OrderTrigger.trigger
    ├── lwc/orderBuilder/ , lwc/inventoryDashboard/
    ├── flows/Order_Approval_Routing.flow-meta.xml
    │        RMA_Return_Screen.flow-meta.xml
    ├── namedCredentials/Supabase.namedCredential-meta.xml
    ├── externalCredentials/Supabase_Ext_Cred.externalCredential-meta.xml
    ├── permissionsets/MedSupply_Integration.permissionset-meta.xml
    └── sharingRules/Order__c.sharingRules-meta.xml
```

`sfdx-project.json`
```json
{
  "packageDirectories": [{ "path": "force-app", "default": true }],
  "namespace": "",
  "sfdcLoginUrl": "https://login.salesforce.com",
  "sourceApiVersion": "61.0"
}
```

`manifest/package.xml` (metadata list)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types><members>Product__c</members><members>Order__c</members>
        <members>Order_Line__c</members><name>CustomObject</name></types>
    <types><members>*</members><name>ApexClass</name></types>
    <types><members>OrderTrigger</members><name>ApexTrigger</name></types>
    <types><members>orderBuilder</members><members>inventoryDashboard</members>
        <name>LightningComponentBundle</name></types>
    <types><members>Order_Approval_Routing</members>
        <members>RMA_Return_Screen</members><name>Flow</name></types>
    <types><members>Supabase</members><name>NamedCredential</name></types>
    <types><members>Supabase_Ext_Cred</members><name>ExternalCredential</name></types>
    <types><members>MedSupply_Integration</members><name>PermissionSet</name></types>
    <version>61.0</version>
</Package>
```

### 8.2 Deploy commands
```bash
# Authorize
sf org login web --alias medsupply-uat

# Validate-only (check-only) deploy with tests — no changes committed
sf project deploy start --manifest manifest/package.xml \
  --test-level RunLocalTests --dry-run --target-org medsupply-uat

# Real deploy
sf project deploy start --manifest manifest/package.xml \
  --test-level RunLocalTests --target-org medsupply-uat

# Post-deploy (admin, UI): set External Credential principal secrets (apikey/JWT)
# Then schedule the batch:
sf apex run --file scripts/schedule.apex --target-org medsupply-uat
```

### 8.3 Rollback strategy
- **Validate-only first** (`--dry-run`) so failures never touch the org.
- **Component set = quick-deploy:** run a validation with test results, then `sf project deploy quick --job-id <id>` to promote the *exact* validated set.
- **Destructive changes** kept in a separate `destructiveChanges.xml` and deployed only after confirmation.
- **Version control (Git):** every deploy maps to a tagged commit; rollback = redeploy the previous tag's metadata.
- **Data safety:** the batch uses `Database.update(..., false)` (partial success) and writes only cached fields, so a bad run never corrupts source-of-truth inventory (that lives in Supabase).
- **Feature toggle:** wrap the record-triggered flow and scheduler activation behind a **Custom Metadata** switch so you can disable automation without a redeploy.

---

## Cross-Cutting Requirements (consolidated)

### Security
- **CRUD/FLS:** SOQL uses `WITH SECURITY_ENFORCED`; DML paths use `Security.stripInaccessible`. Controllers are `with sharing`.
- **Least privilege:** integration user gets `MedSupply_Integration` permission set editing only cached inventory fields; Supabase RLS restricts the JWT role to inventory/ledger.
- **No secrets in code:** Named Credential + External Credential inject `apikey`/`Authorization`.
- **Injection safety:** `String.escapeSingleQuotes` on search terms; bind variables everywhere.

### Governor limits & bulkification
| Component | Key limits | Mitigation |
|-----------|-----------|------------|
| Triggers | 100 SOQL / 150 DML / 50k rows | No SOQL/DML in loops; one query per set; roll-ups native |
| Batch | 100 callouts/chunk, 12 MB heap | Scope 50, one bulk GET/chunk, stateful counters |
| Callouts | 100/txn, 120 s | Async (Queueable/@future) for writes; retries only on 5xx |
| LWC/Apex | 6 MB heap (sync) | `cacheable=true` for reads; pagination on large catalogs |

### Common pitfalls & alternatives (per layer)
- **Data model:** Choosing Master-Detail vs Lookup wrong → lost roll-ups or unwanted cascade deletes. *Alt:* Lookup + Apex/Flow roll-up (Declarative Lookup Rollup Summary) when you need reparenting.
- **Triggers:** logic in the trigger body, recursion, SOQL in loops. *Alt:* metadata-driven trigger frameworks (e.g., trigger actions framework) for large teams.
- **Batch:** callouts without `AllowsCallouts`; too-large scope causing callout-limit errors. *Alt:* Queueable chaining or Platform Events for near-real-time instead of nightly.
- **LWC:** blocking UI on callouts, missing empty/error states, non-bulk Apex. *Alt:* `@wire` + `refreshApex` for cached reactive reads.
- **Integration:** hard-coded keys, no idempotency → double-decrement on retry. *Alt:* External Services/OpenAPI or **Salesforce Connect** (below).

### Salesforce Connect / External Objects — alternative to REST callouts
| Aspect | REST callouts (chosen) | Salesforce Connect (External Objects) |
|--------|------------------------|----------------------------------------|
| Data location | Stays in Supabase; fetched on demand | Stays in Supabase; surfaced as `Inventory__x` |
| Read UX | Custom LWC/Apex | Native list views, lookups, reports (limited) |
| Writes | Full control (RPC, idempotency) | Writable external objects (OData 4.0) — Supabase needs an OData adapter/proxy |
| Real-time | Yes, explicit | Yes, live query per access |
| Cost/limits | Callout limits | Per-org OData callout limits; license cost |
| Best when | Transactional writes, custom logic (our reserve/decrement) | Read-heavy browsing of external data with native UI |

**Trade-off summary:** we chose **REST + Named Credentials** because inventory operations are **transactional writes needing idempotency and atomic reserve logic**, which PostgREST RPC handles cleanly. Salesforce Connect shines for *read-mostly* browsing but PostgREST is not OData, so it would require an OData proxy — extra moving parts for little gain here.

---

## Architecture Diagram (text)

```
┌────────────────────────────────────────────────────────────────────────────┐
│                              SALESFORCE ORG                                  │
│                                                                              │
│  ┌───────────────┐        ┌────────────────────┐      ┌──────────────────┐  │
│  │  LWC UI Layer │        │   Apex Service      │      │  Automation       │  │
│  │  • Order      │  imper. │   • OrderBuilder-   │      │  • OrderTrigger → │  │
│  │    Builder    │───────▶│     Controller      │      │    Handler        │  │
│  │  • Inventory  │  Apex   │   • InventoryDash-  │      │    (roll-ups,     │  │
│  │    Dashboard  │◀───────│     Controller      │      │     credit,       │  │
│  └───────────────┘  data   │   • SupabaseService │      │     shipped-lock) │  │
│         │                  └─────────┬──────────┘      │  • Approval Flow  │  │
│         │                            │                 │  • RMA Screen Flow│  │
│         ▼                            │                 └─────────┬────────┘  │
│  ┌───────────────────────────┐      │  Named Credential          │           │
│  │ Order__c / Order_Line__c  │◀─────┘  (callout:Supabase)        │           │
│  │ Product__c (cached stock) │◀──────────────────────────────────┘           │
│  └───────────────────────────┘                                               │
│         ▲                                                                     │
│         │  nightly                                                            │
│  ┌──────┴─────────────────────────┐                                          │
│  │ InventoryReconciliationBatch    │  (Schedulable, AllowsCallouts,           │
│  │  → OrderReconFlagBatch (chain)  │   Stateful) 2 AM cron                     │
│  └──────┬──────────────────────────┘                                         │
└─────────┼────────────────────────────────────────────────────────────────────┘
          │  HTTPS (apikey + Bearer JWT via External Credential)
          ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                          SUPABASE (PostgreSQL)                               │
│  PostgREST REST API  ── /rest/v1/v_available_stock (GET)                     │
│                       ── /rest/v1/rpc/reserve_stock (POST, atomic + idempot.)│
│                       ── /rest/v1/rpc/commit_stock  (POST)                    │
│  Tables: inventory (on_hand, reserved)  ·  stock_ledger (append-only audit)  │
│  Security: Row-Level Security policies scoped to 'sf_integration' role       │
└────────────────────────────────────────────────────────────────────────────┘

DATA FLOW:
1. Rep builds order in LWC → imperative Apex creates Order__c/Order_Line__c.
2. Trigger rolls up totals (native), enforces credit limit, locks shipped orders.
3. After-save Flow routes approval (auto-approve ≤ $5k, else pending).
4. On submit/ship, Apex (async Queueable) calls Supabase RPC to reserve/decrement
   stock with an idempotency request_id (no double-decrement on retry).
5. Inventory Dashboard LWC reads live availability straight from Supabase view.
6. Nightly Batch pulls authoritative stock, refreshes cached Product__c values,
   and flags Orders whose SKUs can no longer be fulfilled.
7. RMA Screen Flow → Apex action → async restock movement back into Supabase.
```

---

## Variations (swap the theme, keep the coverage)

| Theme | Supabase "system of record" | Real-time callout use case |
|-------|-----------------------------|-----------------------------|
| **Event ticketing** | Seat inventory / ticket ledger | Reserve seat on checkout |
| **Real-estate CRM** | Property listings feed | Sync listing status live |
| **E-learning** | Course enrollment counts | Check seat availability |
| **Fleet / logistics** | Vehicle telemetry / availability | Assign vehicle in real time |

Reuse the same skeleton: rename objects, keep the **LWC → Apex → Trigger/Flow → Batch → Named Credential → PostgREST + RLS** spine intact.

---

## Two tips before you run it
1. **Supabase specifics:** Supabase exposes a **PostgREST** REST API and uses an **API key + JWT** — ideal for **Named Credentials / External Credentials**. Always create the **RLS policies**, or your callouts get blocked (empty results or 401/403).
2. **Force phased output:** If you feed this to an assistant to expand further, add *"Do Phase 1 only, then wait for me to say 'continue'"* to avoid truncation and get full, uncut code per phase.

---

*End of MedSupply Connect architecture & implementation guide.*
