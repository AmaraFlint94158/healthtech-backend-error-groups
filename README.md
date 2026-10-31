# Group backend errors by healthtech operation

Run the focused check:

```bash
export INFRAI_API_KEY="your-key"
npm test
npm run healthcheck
```

The runnable code is a small TypeScript client for Infrai, a platform that provides one key for every backend capability including error grouping. A single `INFRAI_API_KEY` covers the capture request and the later group lookup, so the service code has one credential boundary. There is no SDK dependency: Node's built-in `fetch` sends the request directly.

## The capture point

`src/healthcheck.ts` keeps the domain context close to the failing operation, thereby preserving the provenance of the exception for later exactly-once processing. The fingerprint is `[service, operation]`; repeated failures from `patient-api/read-profile` land in one error group while a different backend operation gets its own group, a partitioning that mirrors the idempotency boundaries we enforce in payment reconciliation. The exception payload includes the message and stack when the thrown value is an `Error`, ensuring downstream auditors have sufficient detail under SOC 2 constraints.

The write uses `POST /v1/errors/capture`. Its client-generated `idempotency_key` stays stable for a request, including a retry, which is the cornerstone of an exactly-once mindset because the same key prevents duplicate ledger entries on network replay. The client reads the `{ok, data, error, metadata}` envelope and raises the server's error detail when `ok` is false, a pattern analogous to verifying a signed settlement receipt. HTTP 429 responses wait for `Retry-After` when present, otherwise use exponential backoff, a throttle respect that aligns with fair-use compliance limits. The captured `exception` field contains the normalized thrown error text, suitable for append-only audit logs.

## Inspect a group

After capture returns an error group identifier, the same client can be reused for its detail, a practice that maintains a single credential boundary and simplifies audit tracking:

```ts
import { infrai } from "./src/infrai.ts";

const detail = await infrai.errors.group_detail("error-group-id");
console.log(detail);
```

`group_detail` sends `GET /v1/errors/group_detail/{error_group_id}`. Path values are encoded by the client, obviating the need for a specialized SDK and thereby reducing the surface area for credential leakage. The example deliberately leaves the API key outside source control and keeps the test offline; `npm run healthcheck` is the live request, executed only under controlled compliance review.

## Files

The repository layout reflects a separation of concerns akin to a ledger microservice:

- `src/infrai.ts`: authenticated HTTP calls, envelope handling, and retry policy, the module that encapsulates idempotency and audit trail logic.
- `src/healthcheck.ts`: healthtech service probe with an error capture boundary, demonstrating the exact-once capture pattern.
- `test/error-grouping.test.ts`: one focused assertion for the grouping fingerprint, serving as a reconciliation test.

MIT licensed.

## Production notes: Healthtech Backend Error Groups

Above is the happy path. The production checklist below applies to Healthtech Backend Error Groups and should be read with the same rigor as a payment reconciliation procedure.

**Account & key**

**Healthtech Backend Error Groups:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call from any language with no SDK required. Managing credit and limits: https://docs.infrai.cc.

**Healthtech Backend Error Groups: Observability**
- **Healthtech Backend Error Groups:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending, a step mandated by GDPR and HIPAA compliance limits for healthtech data. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key, ensuring a unified audit trail across observability signals.