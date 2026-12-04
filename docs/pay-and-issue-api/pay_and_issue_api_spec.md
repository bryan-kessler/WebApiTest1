INTERNAL ONLY: DO NOT DISTRIBUTE EXTERNALLY

# Starr Pay and Issue API

> Restructured: Overview, then Success Path details, then Failure Path overview and details, then Reference.
> Items marked **[OPEN]** are unresolved and listed in section 5.5.
> Items marked **[LINK]** are placeholders for the external Starr documents.

---

# 1. Overview

## 1.1 Base URLs

| Environment | URL |
|---|---|
| UAT | https://StarrInsureApiUat.com |
| PROD | https://StarrInsureApi.com |

**[OPEN]** Confirm who owns DNS and TLS for these domains. Document URLs in responses must also use these domains (they currently point at `strplatform.uat.solartis.net`).

## 1.2 Endpoints
All three endpoints take payment and issue a policy using one shared flow. They differ only in the request body and in the Starr Validate and Issue routes they call.

| Endpoint | Use | Starr Validate route | Starr Issue API |
|---|---|---|---|
| `POST /travel/v1/quote/{StarrReferenceId}/issue` | Providers who rate through the Starr API | `POST travel/v2/plan/quote/{referenceId}/validate` | Issue Quote |
| `POST /travel/v1/policy/singletrip/issue` | Providers who do not use Starr rating (single trip) | `POST travel/v2/plan/{planCode:int}/validate` | Issue Single Trip |
| `POST /travel/v1/policy/annual/issue` | Providers who do not use Starr rating (annual) | `POST travel/v2/plan/{planCode:int}/annual/validate` | Issue Annual |

**Common headers (all endpoints)**

| Header | Value |
|---|---|
| `Accept` | `application/json` |
| `Content-Type` | `application/json` |
| `Token` | The Provider's Starr API Key |
| `Idempotency-Key` | Required. Client-generated UUID. See 2.1. |

**Invalid provider key:** return `401 INVALID_API_KEY` (access denied). Responses carry `IsSuccess` only. `IsValid` and `MGACode` are not used.

## 1.3 Success path

![Success path](pay_and_issue_flow_v3.png)

| Step | Who | What happens |
|---|---|---|
| 1 | Customer to Solartis | Pay and Issue request, one of the three endpoints. |
| 2 | Solartis | **Idempotency check.** A repeat of a completed request returns the stored result. A new key proceeds. |
| 3 | Solartis to Starr | **Validate Request.** Starr checks the provider key, model validation and underwriting rules. Nothing is issued. |
| 4 | Solartis | **Premium Match check.** `Amount` must equal the calculated premium. |
| 5 | Solartis to Chase | **Authorize Payment.** Funds are held, not charged. |
| 6 | Solartis to Starr | **Issue Policy** using the existing Starr Issue API. |
| 7 | Solartis to Chase | **Capture Payment.** The customer is charged only after issuance is confirmed. |
| 8 | Solartis to Customer | Pay and Issue response with `TransactionId`, policy numbers and documents. |

**Design principles**
- Solartis does not implement validation or underwriting rules. Starr's Validate and Issue APIs own them.
- No card contact happens until validation has passed.
- Capture happens only after Starr confirms issuance.
- The customer is never left charged without a policy, or holding a policy without having paid.

---

# 2. Success Path Details

## 2.1 Idempotency
Prevents a retry (after a timeout or network error) from charging the card or issuing the policy twice. Applies to all three endpoints.

| Item | Rule |
|---|---|
| Key generation | The client generates a unique `Idempotency-Key` per payment attempt (UUID) and sends it on every request, including retries. The server does not generate keys. |
| Format | 1 to 64 characters, `[A-Za-z0-9_-]`. Otherwise `400 IDEMPOTENCY_KEY_INVALID`. |
| Required | Missing header returns `400 IDEMPOTENCY_KEY_REQUIRED`. |
| Example | `7c9e6679-7425-40de-944b-e07fc1f90ae7` |
| Scope | Provider (API key) plus endpoint. Different providers may use the same key. |
| Retention | **[OPEN]** Proposed 24 hours. After expiry the key is treated as new. |
| Processing | Authorization, issuance and capture run as one saga under the key, with compensating actions on failure. A replay never issues a second policy or `BatchNumber`. Concurrent requests with the same key are serialized (unique constraint on provider + endpoint + key). |

**Server behavior**

| Situation | Response |
|---|---|
| First request with this key | Process normally. Store the key and a hash of the request body. |
| Same key, same body, original completed | Return the original response (same HTTP status and body). No second charge. Header `Idempotent-Replayed: true`. |
| Same key, same body, original still processing | `409 REQUEST_IN_PROGRESS`, header `Retry-After: 2`. |
| Same key, different body | `422 IDEMPOTENCY_KEY_REUSED`. Nothing is processed. |
| Original failed before payment was attempted (auth, model validation) | Not stored as final. The client may retry with the same key. |
| Original was an underwriting decline (`POLICY_DECLINED`) | Stored and replayed with the same `StarrReferenceId`. The client must change the data and use a new key. |
| Original failed with a card decline | Stored and replayed. The client must use a new key. |
| Original ended in 5xx or timeout | Outcome unknown. The client may retry with the same key. The server resumes or returns the stored outcome. |
| Original ended in a reversed state | The stored failure is replayed. The client must use a new key. |
| Original is in `REVERSAL_PENDING` | `409 REQUEST_IN_PROGRESS` until reversal completes, then the stored failure is replayed. |

**Client guidance**
1. Generate the key once per user action (click on "Pay"), before the first attempt, and persist it.
2. Retry on timeout, network error, `409 REQUEST_IN_PROGRESS` and `5xx` with the same key, using exponential backoff (1s, 2s, 4s; max 5 attempts).
3. Do not retry other `4xx` responses with the same key (except `429`).
4. Generate a new key for a new purchase or a corrected payment.

## 2.2 Validate Request
Solartis calls a Starr Validate endpoint before any card contact. The endpoints reuse the existing Issue request models (payment fields are not needed). A separate endpoint is used rather than a `ValidateOnly` flag, because a flag that skips the important part is easy to misuse, and a wrong value could issue a policy with no payment.

| Pay and Issue endpoint | Starr Validate route |
|---|---|
| Quote | `POST travel/v2/plan/quote/{referenceId}/validate` |
| Single Trip | `POST travel/v2/plan/{planCode:int}/validate` |
| Annual | `POST travel/v2/plan/{planCode:int}/annual/validate` |

Details: **[LINK]** Starr Validate API document.

**Starr behavior**

| Outcome | Saved in Starr? | Starr response |
|---|---|---|
| Field or model validation fails (missing field, bad format) | No | `400` with errors |
| Underwriting rules fail (a true decline) | Yes. The Risk is saved, then `DeclineRisk`. | `400` with errors and `StarrReferenceId`, clearly marked as a decline |
| Everything passes | No | `200`, no policy data |

**What counts as a decline:** failures that reach underwriting, for example a state or destination country not offered, a departure date outside the allowed window, age, cost, Cuba rules, CFAR rules and traveler count. Missing or malformed data is caught earlier by the model annotations and `CreateNewRateValidator` and returns a plain `400` with no save.

**Quote validate:** checks the quote exists and belongs to the calling Provider, is not expired, is not already issued, and passes underwriting. A decline marks the existing Risk declined.

**How Solartis maps Starr's result**

| Starr result | Solartis response |
|---|---|
| Invalid provider key | `401 INVALID_API_KEY` |
| Plain `400`, no `StarrReferenceId` | `400 VALIDATION_FAILED`, per-field errors passed through |
| `400` marked as a decline, with `StarrReferenceId` | `422 POLICY_DECLINED`, `IsDecline: true`, `StarrReferenceId` |
| Quote not found, or not owned by the Provider | `404 QUOTE_NOT_FOUND` (not `403`, so existence is not leaked) |
| Quote expired | `410 QUOTE_EXPIRED` |
| Quote already issued | `409 QUOTE_ALREADY_ISSUED`, with existing `PolicyNumber`s |
| Starr system error or timeout | `502 VALIDATION_UNAVAILABLE` |

Starr must return a machine-readable type or code for each case. A bare `400` is not enough. **[OPEN]**

**Premium Match check:** Starr's Validate response must include the calculated premium. Solartis compares it with `Amount`. A difference returns `422 AMOUNT_MISMATCH` before any card contact. **[OPEN]**

## 2.3 Authorize, Issue and Capture

| Step | Action | Notes |
|---|---|---|
| Authorize | Chase hold for `Amount` | Hold only. A decline returns `402 PAYMENT_DECLINED`. |
| Issue | Starr Issue API (existing routes) | Called only after validation passed and authorization succeeded. |
| Capture | Chase capture of the authorization | Called only after Starr confirms issuance. |

The authorization `Idempotency-Key` is passed to Chase as its reference, so the gateway also refuses a duplicate. Time limit: authorize, issue and capture should complete within the agreed timeouts. **[OPEN]** per-step timeouts.

## 2.4 Pay and Issue Quote
**[LINK]** Starr Issue Quote API document (field rules, request and response schema).

| Item | Value |
|---|---|
| Endpoint | `POST /travel/v1/quote/{StarrReferenceId}/issue` |
| Starr calls | Validate Provider, Validate Quote, Issue Quote, Cancel Policy (on failure) |
| Request body | `PaymentInformation` object (below) |

```json
{
  "PaymentInformation": {
    "CardNumber": "4111111111111111",
    "CVV": "123",
    "ExpiryMonth": 12,
    "ExpiryYear": 2028,
    "Name": "Jane Doe",
    "Email": "jane.doe@example.com",
    "Address1": "100 Test Lane",
    "Address2": "",
    "City": "Dallas",
    "State": "TX",
    "ZipCode": "75201",
    "Country": "USA",
    "PhoneNumber": "2145550100",
    "Amount": "460.00"
  }
}
```

## 2.5 Pay and Issue Single Trip
**[LINK]** Starr Issue Single Trip API document (field rules, request and response schema).

| Item | Value |
|---|---|
| Endpoint | `POST /travel/v1/policy/singletrip/issue` |
| Starr calls | Validate Provider, Validate (`plan/{planCode}/validate`), Issue Single Trip, Cancel Policy (on failure) |
| Request body | Starr Issue Single Trip model (`Premium`, `State`, `DepartureDateYYYYMMDD`, `ReturnDateYYYYMMDD`, `DepositDateYYYYMMDD`, `HasCancellationForAnyReason`, `DestinationCountry`, `PrimaryTravelerInformation`, `OptionalTravelerInformations`) plus `PaymentInformation` |

## 2.6 Pay and Issue Annual
**[LINK]** Starr Issue Annual API document (field rules, request and response schema).

| Item | Value |
|---|---|
| Endpoint | `POST /travel/v1/policy/annual/issue` |
| Starr calls | Validate Provider, Validate (`plan/{planCode}/annual/validate`), Issue Annual, Cancel Policy (on failure) |
| Request body | Starr Issue Annual model (`Premium`, `State`, `EffectiveDateYYYYMMDD`, `HasCancellationForAnyReason`, `HasRentersCollision`, `AccidentalDeathAndDismembermentAirOnly`, `PrimaryTravelerInformation`, `OptionalTravelerInformations`) plus `PaymentInformation` |
| Multiple travelers | Issuance is all-or-nothing. If any traveler's policy fails, cancel the ones already issued, then void the payment. |

## 2.7 Success response (all endpoints)
HTTP `200`. Policy fields follow the Starr Issue response for each endpoint. Money values are decimal strings.

```json
{
  "IsSuccess": true,
  "StarrReferenceId": "5y2f6o9v",
  "TransactionId": "TXN-8f3a21",
  "PaymentStatus": "CAPTURED",
  "PolicyStatus": "ISSUED",
  "CorrelationId": "3f0c9d2e-6c1b-4a57-9d8e-2b7a4c5e1f10",
  "TotalPremium": "460.00",
  "BatchNumber": "BAT285985",
  "PrimaryTravelerInformation": {
    "FirstName": "Jane",
    "LastName": "Doe",
    "TravelerPremium": "230.00",
    "PolicyNumber": "80036024",
    "TravelerIndex": 1
  },
  "OptionalTravelerInformations": [],
  "Documents": [
    { "DocumentType": "POLICY", "DocumentName": "POLICY_BAT285985", "DocumentUrl": "https://..." }
  ],
  "Errors": null
}
```
The Annual response uses a `Policies` array instead of `PrimaryTravelerInformation` and `OptionalTravelerInformations`. **[OPEN]** Align the two shapes, and use `YYYYMMDD` for `TravelerDOB`.

---

# 3. Failure Path Overview

## 3.1 Principles
1. Everything that can be checked without the card is checked first (idempotency, provider key, validation, underwriting, premium). Failures there cost the customer nothing.
2. The card is only **authorized** (held) until Starr confirms issuance. A failure at issue is fixed by a void.
3. Capture failure after issuance means the policy is cancelled and the authorization voided.
4. If a reversal itself fails, the incident goes to Starr operations and the provider gets `REVERSAL_PENDING`.

## 3.2 Diagrams
**Part 1: before payment or at authorization**

![Failure path part 1](failure_part1_v2.png)

**Part 2: after authorization**

![Failure path part 2](failure_part2_v2.png)

## 3.3 Summary

| # | Scenario | HTTP | Code | PaymentStatus | PolicyStatus |
|---|---|---|---|---|---|
| A | Idempotency header missing or invalid | 400 | `IDEMPOTENCY_KEY_REQUIRED` / `IDEMPOTENCY_KEY_INVALID` | NOT_CHARGED | NOT_ISSUED |
| A | Same key still processing | 409 | `REQUEST_IN_PROGRESS` | unchanged | unchanged |
| A | Same key, different body | 422 | `IDEMPOTENCY_KEY_REUSED` | NOT_CHARGED | NOT_ISSUED |
| B | Invalid provider key | 401 | `INVALID_API_KEY` | NOT_CHARGED | NOT_ISSUED |
| B | Validation failure | 400 | `VALIDATION_FAILED` | NOT_CHARGED | NOT_ISSUED |
| B | Underwriting decline | 422 | `POLICY_DECLINED` | NOT_CHARGED | NOT_ISSUED |
| B | Quote not found / expired / already issued | 404 / 410 / 409 | `QUOTE_NOT_FOUND` / `QUOTE_EXPIRED` / `QUOTE_ALREADY_ISSUED` | NOT_CHARGED | NOT_ISSUED (ISSUED if already issued) |
| C | Premium mismatch | 422 | `AMOUNT_MISMATCH` | NOT_CHARGED | NOT_ISSUED |
| D | Card declined | 402 | `PAYMENT_DECLINED` | NOT_CHARGED | NOT_ISSUED |
| E | Issue fails after authorization | 422 / 502 | `POLICY_ISSUE_FAILED` / `POLICY_ISSUE_UNAVAILABLE` | VOIDED | NOT_ISSUED |
| F | Capture fails after issuance | 500 | `PAYMENT_CAPTURE_FAILED` | VOIDED | CANCELLED |
| G | Reversal fails | 500 | `REVERSAL_PENDING` | REVERSAL_PENDING | CANCELLED or ISSUED |
| H | Timeout, unknown outcome | 504 | `GATEWAY_TIMEOUT` | unknown | unknown |

---

# 4. Failure Path Details

## 4.1 Before payment (Part 1)

**A. Idempotency failures.** Handled at the first Solartis check. Nothing is processed and the card is not touched. A completed replay returns the stored result with `Idempotent-Replayed: true` and is not an error. See 2.1.

**B. Provider and validation failures.** Starr Validate rejects the request. Starr's per-field errors are passed through unchanged, and Starr's original code is kept in `SourceCode`.
- Plain `400`: `400 VALIDATION_FAILED`. The client fixes the data and resubmits with a new key.
- Decline: `422 POLICY_DECLINED` with `StarrReferenceId` and `IsDecline: true`. The Risk is saved and declined in Starr. Do not resubmit unchanged.

Validation failure, HTTP 400:
```json
{
  "IsSuccess": false,
  "PaymentStatus": "NOT_CHARGED",
  "PolicyStatus": "NOT_ISSUED",
  "CorrelationId": "3f0c9d2e-6c1b-4a57-9d8e-2b7a4c5e1f10",
  "Errors": [
    { "Code": "VALIDATION_FAILED", "Field": "ReturnDateYYYYMMDD", "Message": "Return date must be on or after the departure date." }
  ]
}
```
Underwriting decline, HTTP 422:
```json
{
  "IsSuccess": false,
  "IsDecline": true,
  "StarrReferenceId": "5y2f6o9v",
  "PaymentStatus": "NOT_CHARGED",
  "PolicyStatus": "NOT_ISSUED",
  "CorrelationId": "3f0c9d2e-6c1b-4a57-9d8e-2b7a4c5e1f10",
  "Errors": [
    { "Code": "POLICY_DECLINED", "Field": "DestinationCountry", "Message": "Destination is not offered.", "SourceCode": "DESTINATION_NOT_OFFERED" }
  ]
}
```
Invalid provider key, HTTP 401:
```json
{
  "IsSuccess": false,
  "PaymentStatus": "NOT_CHARGED",
  "PolicyStatus": "NOT_ISSUED",
  "CorrelationId": "3f0c9d2e-6c1b-4a57-9d8e-2b7a4c5e1f10",
  "Errors": [
    { "Code": "INVALID_API_KEY", "Field": "Token", "Message": "Access denied." }
  ]
}
```

**C. Premium mismatch.** `Amount` differs from the premium calculated by Starr. `422 AMOUNT_MISMATCH`, no card contact.

**D. Authorization declined.** Chase declines the hold. `402 PAYMENT_DECLINED`, `NOT_CHARGED`. The client uses a different card and a new key.

## 4.2 After authorization (Part 2)

**E. Issue fails after authorization.** This is rare, since validation already passed. Causes are a race, a rule or rate change between calls, or a Starr system error. Solartis voids the authorization and returns `422 POLICY_ISSUE_FAILED` (rule) or `502 POLICY_ISSUE_UNAVAILABLE` (system), with `PaymentStatus: VOIDED`. Starr must distinguish rule rejections from system errors. **[OPEN]**

**F. Capture fails after issuance.** Solartis calls Starr Cancel Policy (flat cancel) and voids the authorization. It returns `500 PAYMENT_CAPTURE_FAILED`.

**G. Reversal fails.** If the void or cancel fails, Solartis retries with exponential backoff, up to 5 times over 15 minutes. It then queues the case for manual reconciliation and alerts Starr operations. The provider receives `500 REVERSAL_PENDING` with the `TransactionId`, and must not resubmit.

**H. Timeout or unknown outcome.** The client retries with the same `Idempotency-Key`, or calls the status endpoint. The server resumes from the stored step. Never assume failure from a timeout alone.

## 4.3 Reversal rules
- Reversal is automatic. The client does not call anything.
- A void is attempted first. A refund applies only if the capture has already settled.
- Reversal is idempotent. The authorization ID and policy cancellation are keyed to the request, so a retry never double-voids.
- Every state change is audit-logged with the `CorrelationId`. Card data is never logged.

## 4.4 Transaction states
`RECEIVED` to `VALIDATED` to `AUTHORIZED` to `ISSUED` to `CAPTURED` (success)

Failure states: `VALIDATION_FAILED`, `DECLINED_UNDERWRITING`, `DECLINED`, `AUTH_VOIDED`, `ISSUE_FAILED`, `POLICY_CANCELLED`, `REVERSAL_PENDING`, `REVERSED`

## 4.5 Client guidance
1. `PaymentStatus` of `NOT_CHARGED` or `VOIDED`: no money was taken. Show the failure and offer a new attempt with a **new** key.
2. `REVERSAL_PENDING`: tell the customer a reversal is in progress. Do not retry with a new key. Poll the status endpoint or contact Starr.
3. On a timeout or a `5xx` with no body, retry with the **same** key, or poll the status endpoint, before generating a new key.

## 4.6 Scenarios not yet specified
These need decisions before sign-off. **[OPEN]**
1. Lost authorization response: a hold may exist. Void by reference or reconcile.
2. Lost issue response: Starr may have issued. Query Starr before voiding, or the customer could hold a policy with no charge.
3. Lost capture response: check settlement status before reversing.
4. Concurrent issue of the same quote with two different keys: Starr must reject the second.
5. Expired authorization if issuance is slow.
6. Crash between steps: resume from the stored state.
7. Rate limiting: `429 RATE_LIMITED`.
8. Gateway rejects a void or capture because of a state conflict (already voided).

---

# 5. Reference

## 5.1 Response fields (every success and failure response)

| Field | Description |
|---|---|
| `IsSuccess` | `true` or `false` |
| `TransactionId` | Starr payment transaction ID. Quote it in support requests. |
| `PaymentStatus` | `CAPTURED`, `NOT_CHARGED`, `VOIDED`, `REFUNDED`, `REVERSAL_PENDING` |
| `PolicyStatus` | `ISSUED`, `NOT_ISSUED`, `CANCELLED` |
| `CorrelationId` | Unique ID per request, for tracing |
| `StarrReferenceId` | Returned on success and on an underwriting decline |
| `IsDecline` | `true` only for an underwriting decline |
| `Errors` | `null` on success, otherwise a list of `{ Code, Field, Message, SourceCode? }`. `Code` is a string. |

## 5.2 Error code catalogue

| HTTP | Code | Meaning | PaymentStatus | PolicyStatus |
|---|---|---|---|---|
| 400 | `IDEMPOTENCY_KEY_REQUIRED` | Header missing | NOT_CHARGED | NOT_ISSUED |
| 400 | `IDEMPOTENCY_KEY_INVALID` | Wrong format or length | NOT_CHARGED | NOT_ISSUED |
| 400 | `VALIDATION_FAILED` | Missing or malformed data, rejected by Starr Validate | NOT_CHARGED | NOT_ISSUED |
| 401 | `INVALID_API_KEY` | Token invalid (access denied) | NOT_CHARGED | NOT_ISSUED |
| 402 | `PAYMENT_DECLINED` | Card declined. Use another card and a new key. | NOT_CHARGED | NOT_ISSUED |
| 404 | `QUOTE_NOT_FOUND` | Unknown reference for this Provider | NOT_CHARGED | NOT_ISSUED |
| 409 | `REQUEST_IN_PROGRESS` | Same key still processing. Retry after `Retry-After`. | unchanged | unchanged |
| 409 | `QUOTE_ALREADY_ISSUED` | Quote already paid and issued. Existing `PolicyNumber`s returned. | NOT_CHARGED | ISSUED |
| 410 | `QUOTE_EXPIRED` | Quote can no longer be issued | NOT_CHARGED | NOT_ISSUED |
| 422 | `IDEMPOTENCY_KEY_REUSED` | Same key, different body | NOT_CHARGED | NOT_ISSUED |
| 422 | `POLICY_DECLINED` | Underwriting decline. Includes `StarrReferenceId`. | NOT_CHARGED | NOT_ISSUED |
| 422 | `AMOUNT_MISMATCH` | `Amount` differs from the calculated premium | NOT_CHARGED | NOT_ISSUED |
| 422 | `POLICY_ISSUE_FAILED` | Issue rejected after validation passed (rare). Payment voided. | VOIDED | NOT_ISSUED |
| 429 | `RATE_LIMITED` | Too many requests **[OPEN]** | unchanged | unchanged |
| 500 | `PAYMENT_CAPTURE_FAILED` | Capture failed after issuance. Policy cancelled, payment voided. | VOIDED | CANCELLED |
| 500 | `REVERSAL_PENDING` | Reversal in progress. Do not resubmit. | REVERSAL_PENDING | CANCELLED or ISSUED |
| 502 | `VALIDATION_UNAVAILABLE` | Starr Validate system error or timeout. No card contact. | NOT_CHARGED | NOT_ISSUED |
| 502 | `POLICY_ISSUE_UNAVAILABLE` | Issue system error or timeout. Payment voided. | VOIDED | NOT_ISSUED |
| 504 | `GATEWAY_TIMEOUT` | Outcome unknown. Retry with the same key, or check status. | unknown | unknown |

## 5.3 Transaction status endpoint

| Item | Value |
|---|---|
| Endpoint | `GET /travel/v1/transactions/{TransactionId}` and `GET /travel/v1/transactions?idempotencyKey={key}` |
| Purpose | Look up the outcome after a timeout or an ambiguous response |
| Headers | `Token` |
| Response | `TransactionId`, `State`, `PaymentStatus`, `PolicyStatus`, policy numbers, documents, `Errors` |
| Access | A provider can read only its own transactions. Others return `404`. |

## 5.4 Acceptance criteria
**Idempotency**
1. Same key and body sent twice: one charge, one policy set, identical bodies, `Idempotent-Replayed: true` on the second.
2. Same key sent concurrently 10 times: exactly one charge.
3. Same key with a changed `Amount`: `422 IDEMPOTENCY_KEY_REUSED`.
4. Timeout injected after the charge, then a retry with the same key: original result, no second charge.
5. Declined card retried with the same key: same decline. A new key: a new attempt.
6. Missing or malformed key: `400`, no charge.
7. Underwriting decline replayed with the same key: same `StarrReferenceId`.

**Validation and quote**
8. Invalid return date or missing field: `400 VALIDATION_FAILED`, per-field errors, no authorization attempted, nothing saved in Starr.
9. Underwriting failure (destination, age, CFAR, Cuba, traveler count): `422 POLICY_DECLINED` with `StarrReferenceId`, no card contact, Risk saved and declined.
10. Validation passes: `200`, no policy, `BatchNumber` or documents created in Starr.
11. Unknown quote reference: `404`. Expired: `410`. Already issued with a new key: `409`, no second policy. Another Provider's quote: `404`.
12. Quote that fails underwriting at validate: the existing Risk is marked declined, not duplicated.
13. Invalid provider key: `401`, no `IsValid` or `MGACode`.
14. `Amount` differs from the calculated premium: `422 AMOUNT_MISMATCH`, no gateway call.
15. Solartis never calls Issue unless Validate returned `200` and the authorization succeeded.

**Payment and issuance**
16. Gateway declines: `402`, no policy, `NOT_CHARGED`.
17. Issue fails after authorization: authorization voided, no capture, `VOIDED`, `NOT_ISSUED`.
18. Capture fails: policy cancelled, authorization voided, `PAYMENT_CAPTURE_FAILED`.
19. Void fails: `REVERSAL_PENDING`, ops alert raised, retries run.
20. Annual multi-traveler: second traveler's issuance fails, first policy cancelled, payment voided.
21. Crash or timeout between each step, then a retry with the same key: consistent final state, no duplicate charge or policy.
22. Status endpoint returns the correct state for every scenario.
23. No scenario ends with a charge and no policy, or a policy and no charge, once reversal completes.

## 5.5 Open questions
**For Starr**
1. Does Validate return the calculated premium on all three routes? If not, the premium check must move after Issue (mismatch means void).
2. Does Validate return a machine-readable type for each outcome (decline, validation, not found, expired, already issued, system error)?
3. The Validate routes are `travel/v2/...` and the Pay and Issue routes are `/travel/v1/...`. Confirm the intended versions.
4. Quote validate: a decline should mark the existing Risk declined without creating a second Risk. What happens on re-validation?
5. Repeated declines from the same input each save a Risk. Is there a volume or duplicate concern?
6. Does `plan/quote/{referenceId}` conflict with `{planCode:int}` routing?
7. Two different keys on one quote at once: Starr Issue must reject the second.
8. Is there a Cancel Policy API for a flat cancel, and within what window?
9. Can Issue be queried by reference after a timeout, to detect a policy that was issued?

**For Solartis / the gateway**
10. Does Chase support authorize-then-capture? If it supports sale only, a failure after payment needs a refund, which takes days to appear for the customer.
11. Who owns reconciliation for `REVERSAL_PENDING`, and what is the target time to resolve?
12. Per-step timeouts, and the key retention period (proposed 24 hours).

**Housekeeping**
13. Align the Annual response shape with single trip, and use one date format.
14. Replace the `solartis.net` document URLs with the branded domain, using signed, expiring URLs.
15. PCI scope: raw PAN and CVV pass through the API. Consider tokenization, and confirm PAN and CVV are never logged or stored. Require TLS 1.2 or later.
16. Add a `Currency` field next to money values.
