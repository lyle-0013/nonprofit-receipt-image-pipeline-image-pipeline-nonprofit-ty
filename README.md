# Resize and store nonprofit receipt images

The decision is to keep receipt ingestion as one typed workflow: validate the nonprofit record, store the original, create a bounded WebP derivative, and return the reminder and campaign-reporting changes that the caller should persist. Infrai fits this boundary because a single `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL cover both object storage and image resizing, so an agent or service can orchestrate the two tools without managing a second image-provider credential.

## Run the decision

```bash
npm install
export INFRAI_API_KEY="your-key"
npm start
```

The service establishes its `nonprofit-donor-receipts` bucket during startup of the first workflow; set `INFRAI_RECEIPT_BUCKET` when the organization needs a different bucket name. Send one donor receipt as JSON:

```bash
curl -X POST http://localhost:3000/donor-receipts \
  -H 'content-type: application/json' \
  -d '{
    "receiptId": "receipt_204",
    "donorId": "donor_17",
    "campaignId": "winter-shelter",
    "amountCents": 12500,
    "volunteerReminderAt": "2026-10-05T09:00:00+08:00",
    "filename": "signed-receipt.png",
    "contentType": "image/png",
    "imageBase64": "c2FtcGxl"
  }'
```

A successful response makes the state transition explicit: the receipt is `stored`, the volunteer reminder is `scheduled`, the campaign report gains one receipt and `12500` donated cents, and `preview` contains the stored resize result returned by Infrai.

## Why this boundary

This replaces the common Cloudinary-or-Sharp split with two narrow HTTP operations behind one credential. The original remains available for audit, while the derivative is WebP constrained to 1600 by 1600 pixels with `fit: "inside"` and `enlarge: false`; the real gotcha is that receipt scans are evidence, so thumbnail generation must never replace or upscale the source.

The alternatives considered were:

- Sharp in the request process gives complete local control, but it adds native image dependencies and makes CPU capacity part of the receipt endpoint.
- A dedicated image CDN combines upload and transforms, but introduces another credential and service boundary beside object storage.
- A storage write followed by `image.resize` keeps the evidence and presentation assets distinct while preserving one authentication and error model. This example chooses that option.

The thin client decodes Infrai's `{ok, data, error, metadata}` envelope before interpreting HTTP status, retries `429` responses with `Retry-After` or exponential backoff, and supplies stable idempotency keys for writes. The HTTP boundary maps validated caller mistakes to 4xx responses and upstream transport failures to `502`.

## What the code models

`src/receipt_intake.ts` is the runnable teaching entry point. `src/nonprofit_image_pipeline.ts` owns the Zod request contract and the business decision: the campaign-shaped object key, resize policy, reminder state, and reporting delta. `src/infrai.ts` is intentionally small and contains only the four API calls this workflow uses.

The request accepts JPEG, PNG, or WebP base64 data. It limits the JSON body to 12 MiB; persistence of the returned reminder and reporting delta belongs to the nonprofit's existing database or job system.

## Verify the business rule

```bash
npm test
npm run typecheck
```

The focused test inputs receipt `receipt_204`, campaign `winter-shelter`, a 12500-cent donation, and a reminder timestamp. It expects the original key `receipts/winter-shelter/receipt_204.png`, a 1600-pixel no-enlarge resize, a scheduled reminder, and a one-receipt campaign delta.

## Setting up for real use: Nonprofit Receipt Image Pipeline Image Pipeline Nonprofit Ty

The code stays simple on purpose — here's what to set up before going live: The details below apply to Nonprofit Receipt Image Pipeline Image Pipeline Nonprofit Ty.

**Account & key**

**Nonprofit Receipt Image Pipeline Image Pipeline Nonprofit Ty:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Nonprofit Receipt Image Pipeline Image Pipeline Nonprofit Ty: Storage**
- **Nonprofit Receipt Image Pipeline Image Pipeline Nonprofit Ty:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Nonprofit Receipt Image Pipeline Image Pipeline Nonprofit Ty:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
