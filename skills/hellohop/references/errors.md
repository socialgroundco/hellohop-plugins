---
title: Branch on the error code, never on the status or the message
impact: CRITICAL
impactDescription: Several codes share one HTTP status and need opposite handling; retrying the wrong one double-sends or hammers a restricted number
tags: errors, codes, 429, retry, Retry-After, 502, 504
---

## Branch on the error code, never on the status or the message

A JSON error carries a stable `code` and an `error` message for people.

```json
{ "code": "unauthorized", "error": "..." }
```

- Branch on `code`. The `error` text can change; show it, never parse it.
- On HTTP 405, read the `Allow` header for the supported methods.
- Treat an unknown code as a generic failure, not as success and not as
  "retry forever".
- On a connection-level failure the body also has `reason`: one of
  `proxy_unreachable`, `proxy_auth_failed`, `proxy_tls_failed`, `proxy_timeout`,
  `proxy_dns_failed` or `connect_failed`.

### Every code

<!-- BEGIN GENERATED: errors-table (do not edit; run node tools/generate.mjs) -->

| Code | HTTP | Meaning | Do |
|---|---|---|---|
| `invalid_body` | 400 | The body is not valid JSON, or has a field this route does not take. | Fix the request. Sending it again unchanged gets the same answer. |
| `invalid_request` | 400 | The request could not be completed as sent. Also the code for an error with no more specific one. | Fix the request. Sending it again unchanged gets the same answer. |
| `proxy_destination_invalid` | 400 | The proxy host resolves to or is a private, loopback or otherwise non-public address. Use a proxy with a public address when setting or testing a customer channel proxy in the console. | Fix the request. Sending it again unchanged gets the same answer. |
| `up_to_range_too_large` | 400 | Legacy, no longer returned. Older gateways sent it when a read with `up_to` covered too many messages or senders. A current gateway receipts the oldest part and answers 200 with `partial: true`; repeat the same request until `partial` is absent. | Fix the request. Sending it again unchanged gets the same answer. |
| `field_not_allowed` | 400 | The body has a key this route does not accept (for example an extra key on a webhook receiver). | Fix the request. Sending it again unchanged gets the same answer. |
| `header_not_allowed` | 400 | The request carried an account header that the public API refuses. Send only the bearer token. | Fix the request. Sending it again unchanged gets the same answer. |
| `quote_not_found` | 400 | The `quoted` message is not in this channel's log. | Fix the request. Sending it again unchanged gets the same answer. |
| `quote_wrong_chat` | 400 | The `quoted` message belongs to another chat. | Fix the request. Sending it again unchanged gets the same answer. |
| `media_fetch_failed` | 400 | The gateway could not fetch the media URL: it did not answer, answered with an error, or is not a public internet address. | Fix the request. Sending it again unchanged gets the same answer. |
| `media_type_unsupported` | 400 | The file is not a type this kind of message can carry. The type is read from the file itself. | Fix the request. Sending it again unchanged gets the same answer. |
| `media_too_large` | 400 | The media is larger than its kind allows: 5 MiB for an `image`, 16 MiB for `video`, `audio` and `voice`, 32 MiB for a `document`. An uploaded file (multipart) over the limit answers 413 with this code. | Fix the request. Sending it again unchanged gets the same answer. |
| `unauthorized` | 401 | The token is missing, too short or not valid, or the channel ID does not exist. | Check the token and the channel ID. Do not loop: the same token gets the same answer. |
| `credential_stale` | 401 | The token stopped applying mid-request: it was replaced, or the channel was removed. | Check the token and the channel ID. Do not loop: the same token gets the same answer. |
| `slot_ended` | 401 | This channel's paid slot has ended. The owner renews it in the console. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `admin_only_field` | 403 | The webhook list drops a receiver whose media setting was set in the console. Keep that receiver, or remove it in the console. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `account_forbidden` | 403 | This account may not access that resource. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `account_suspended` | 403 | The account that owns this channel is on hold. Contact support. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `number_forbidden` | 403 | A number in `mentions` cannot be used. | Fix the request. Sending it again unchanged gets the same answer. |
| `blocked` | 403 | This channel is blocked: the safety guard unlinked a number it may not use. Fix the pairing in the console. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `media_forbidden` | 403 | One answer for media that belongs to another channel, to nobody, or does not exist. | Fix the request. Sending it again unchanged gets the same answer. |
| `not_found` | 404 | The requested resource is unavailable. For `webhooks/test`, use a URL configured on this channel. | Fix the request. Sending it again unchanged gets the same answer. |
| `route_not_found` | 404 | No route matches the path. The gateway checks this before authentication. Use `method`, the redacted `path` and the API reference in `docs` to correct the request. | Fix the request. Sending it again unchanged gets the same answer. |
| `method_not_allowed` | 405 | The path exists, but not under this method. Use a method from the `Allow` response header. | Fix the request. Sending it again unchanged gets the same answer. |
| `not_on_whatsapp` | 404 | The recipient number is not on WhatsApp, so nothing was sent. | Check the recipient number. |
| `message_not_found` | 404 | That message is not in this channel's message log. | Fix the request. Sending it again unchanged gets the same answer. |
| `not_own_message` | 403 | This channel did not send that message. Use a message ID sent by this channel for an edit or delete. | Fix the request. Sending it again unchanged gets the same answer. |
| `revoke_window_passed` | 409 | The message is more than 48 hours old, too old to delete for everyone. | Fix the request. Sending it again unchanged gets the same answer. |
| `revoke_in_progress` | 409 | A delete of that message is already in progress. Try again once it has returned. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `not_editable_type` | 409 | Only confirmed text messages that have not been deleted can be edited. | Fix the request. Sending it again unchanged gets the same answer. |
| `edit_window_expired` | 409 | The message is at least 15 minutes old and can no longer be edited. | Fix the request. Sending it again unchanged gets the same answer. |
| `not_linked` | 409 | The channel has no linked phone. Link it in the console. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `stood_down` | 409 | The gateway paused this number after WhatsApp pushed back on it. Reconnect it in the console once the restriction ends. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `verification_failed` | 409 | The subgroup WAS created, and checking it afterwards definitively failed. `group_jid` names it. Do not create it again. | For `verification_failed`, get the group named in `group_jid`; never repeat the create. For `whatsapp_disconnected` or `whatsapp_timeout`, the response cannot tell whether the write was sent; treat any write as possibly applied; list or read the state of what you changed before retrying a write; never re-create (e.g. a group) without reading/listing first; reads can be retried after a short back-off. |
| `rate_limited` | 429 | A gateway flood guard refused a burst, or a webhook test came before its cooldown. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `whatsapp_rate_limited` | 429 | WhatsApp itself throttled the number, not a ceiling of the gateway. No Retry-After: WhatsApp does not say how long. | Back off for minutes, not seconds, and slow down. Nothing was done. |
| `whatsapp_disconnected` | 503 | The WhatsApp connection dropped before the request completed; the response cannot tell whether the write was sent; treat any write as possibly applied; list or read the state of what you changed before retrying a write; never re-create (e.g. a group) without reading/listing first; reads can be retried after a short back-off | For `verification_failed`, get the group named in `group_jid`; never repeat the create. For `whatsapp_disconnected` or `whatsapp_timeout`, the response cannot tell whether the write was sent; treat any write as possibly applied; list or read the state of what you changed before retrying a write; never re-create (e.g. a group) without reading/listing first; reads can be retried after a short back-off. |
| `whatsapp_timeout` | 503 | WhatsApp did not answer an info query in time; the response cannot tell whether the write was sent; treat any write as possibly applied; list or read the state of what you changed before retrying a write; never re-create (e.g. a group) without reading/listing first; reads can be retried after a short back-off | For `verification_failed`, get the group named in `group_jid`; never repeat the create. For `whatsapp_disconnected` or `whatsapp_timeout`, the response cannot tell whether the write was sent; treat any write as possibly applied; list or read the state of what you changed before retrying a write; never re-create (e.g. a group) without reading/listing first; reads can be retried after a short back-off. |
| `daily_send_cap_exceeded` | 429 | An operator stop: sends on this channel are stopped (a ceiling of 0, or the operator's own warming programme). Not a usage limit. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `checks_spaced_out` | 429 | Checks are spaced out. Retry after retry_after seconds. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `check_allowance_used` | 429 | The channel's daily or hourly check allowance is used. Retry after retry_after seconds. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `daily_cap_group_add` | 429 | Warm-up protection is on and today's group-add allowance is used. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `daily_cap_contact_write` | 429 | Warm-up protection is on and today's contact-save allowance is used. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `daily_cap_contact_check` | 429 | Warm-up protection is on and today's number-check allowance is used. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `sandbox_allowance_exceeded` | 429 | The sandbox channel used up one of its allowances. Paid channels never get it. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `gateway_busy` | 429 | The gateway is still working on this channel's earlier requests. Nothing was queued. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `channel_unentitled` | 403 | This channel has no paid slot and is not the account's sandbox channel, so it may not send. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `internal_error` | 500 | The gateway could not complete the request. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `upstream_unreachable` | 502 | The service behind the edge could not be reached, or did not answer in time. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `upstream_redirect` | 502 | The service behind the edge answered with a redirect. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `upstream_not_json` | 502 | The service behind the edge answered with something unreadable. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `upstream_not_relayable` | 502 | The answer could not be passed back safely. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `upstream_too_large` | 502 | The media object is larger than the public API relays. | Fix the request. Sending it again unchanged gets the same answer. |
| `upstream_unavailable` | 503 | The token could not be checked right now, or the recipient lookup failed before anything was sent. | Retry. If the response has Retry-After, wait that many seconds first (5 for a recipient lookup failure). A retry never sends a duplicate. |
| `media_upload_failed` | 502 | The upload to WhatsApp failed and nothing was sent, so it is safe to try again. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `operator_unresolved` | 503 | The gateway could not confirm its own account setup for a moment. Nothing about the channel is wrong. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `read_unresolvable` | 503 | A read receipt could not find the other side's address. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `history_unresolvable` | 503 | A history read was refused rather than answered short, because the peer's other address could not be resolved. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `audit_unavailable` | 503 | The read could not be recorded first, so it was not served. Try again. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `history_sync_off` | 409 | Synced history is turned off for this channel, so older messages cannot be requested. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `no_history_anchor` | 404 | The channel has no message in that chat to ask for older history from. | Fix the request. Sending it again unchanged gets the same answer. |
| `history_request_too_soon` | 429 | A history request for this channel or chat was made too recently. Wait `retry_after` seconds. | Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done. |
| `history_unavailable` | 503 | Synced history is unavailable on this gateway right now. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `send_unconfirmed` | 504 | The outcome of a send is UNKNOWN: it may have reached WhatsApp. The body has `ambiguous: true` and the `id` of the logged send. | DO NOT RESEND. Read the chat's messages and look for the returned `id` first. |
| `receipt_partial` | 502 | Some read receipts went out before the read failed. `receipted` says how many. Resending the same request could receipt them twice. | DO NOT RESEND the same request. Part of it was already done; the body says how much. |
| `lane_reclaimed` | 503 | A call made under a phone lane reached the lane's deadline. The body always has `ambiguous`. If ambiguous is false, nothing was done. If ambiguous is true, the add may have gone through; check membership before retrying. | Wait the `Retry-After` header, then read `ambiguous` in the body before you retry. If ambiguous is false, nothing was done. If ambiguous is true, the add may have gone through; check membership before retrying. |
| `lid_lookup_not_granted` | 403 | Retired. The LID lookup routes (`/lids/pn/{phone}`, `/lids/{lid}`) work on every linked channel and no longer return this code. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `number_checker_requires_paid_number` | 403 | This account or channel is not eligible for the number checker. The checker is included with every paid number, and sandbox accounts can make 15 live number checks per day (Bangkok time) through the checker API. | Stop and tell the person. Only the channel owner (console) or support can clear it. |
| `number_checker_requires_non_sandbox_channel` | 403 | This channel is not eligible for the number checker under the checker policy. Use an owned eligible channel. | Fix the request. Sending it again unchanged gets the same answer. |
| `pacing_not_available` | 409 | This setting is unavailable on this channel. | Fix the request. Sending it again unchanged gets the same answer. |
| `hopguard_sandbox_unavailable` | 403 | This setting cannot be turned on for a sandbox channel; use a non-sandbox channel. | Fix the request. Sending it again unchanged gets the same answer. |
| `queue_full` | 429 | This channel's send queue is full; try again later. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `hopsmart_settings_unavailable` | 503 | Settings could not be read; this request was not accepted. Existing accepted work remains saved. | Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry. |
| `outside_hopsmart_hours` | 409 | The enabled schedule has no opening before the original 72-hour expiry. Nothing was accepted; adjust hours or try when an opening fits. | Fix the request. Sending it again unchanged gets the same answer. |
| `too_late` | 409 | The accepted send is sending, sent or failed, so it can no longer be canceled. Read its status; do not resend blindly. | Read GET /sessions/{name}/hopsmart/jobs/{id} before any further action. Do not resend blindly. |
| `hopsmart_ack_required` | 400 | Enabling HopSmart needs `acknowledged: true` in the same settings request. | Fix the request. Sending it again unchanged gets the same answer. |
| `unsupported_type` | 400 | Choose text, media, poll, contact or reaction on the unified route, and a supported media_type. | Fix the request. Sending it again unchanged gets the same answer. |
| `idempotency_conflict` | 409 | The unified send key was used with different validated content. A new key is only for a deliberately new send. | Fix the request. Sending it again unchanged gets the same answer. |
| `idempotency_uncertain` | 409 | The unified send claim has no completed result and may have sent. After a queue insert is attempted, even a definite non-commit failure such as SQLITE_BUSY keeps the key uncertain by design. Inspect history; never force a resend with a new key. | DO NOT RESEND. Read the chat's messages and look for the returned `id` first. |
| `receiver_rejected` | 502 | The configured webhook receiver rejected the test event. Check receiver_status and the scrubbed receiver_snippet; update the endpoint to accept webhook.test. | Fix the request. Sending it again unchanged gets the same answer. |

What each "Do" means:

- **check the recipient number**: Check the recipient number.
- **retry before send**: Retry. If the response has Retry-After, wait that many seconds first (5 for a recipient lookup failure). A retry never sends a duplicate.
- **job_status**: Read GET /sessions/{name}/hopsmart/jobs/{id} before any further action. Do not resend blindly.
- **fix**: Fix the request. Sending it again unchanged gets the same answer.
- **auth**: Check the token and the channel ID. Do not loop: the same token gets the same answer.
- **human**: Stop and tell the person. Only the channel owner (console) or support can clear it.
- **inspect**: For `verification_failed`, get the group named in `group_jid`; never repeat the create. For `whatsapp_disconnected` or `whatsapp_timeout`, the response cannot tell whether the write was sent; treat any write as possibly applied; list or read the state of what you changed before retrying a write; never re-create (e.g. a group) without reading/listing first; reads can be retried after a short back-off.
- **wait**: Wait the `Retry-After` header (or `retry_after`), then try again. Nothing was done.
- **wait_ambiguous**: Wait the `Retry-After` header, then read `ambiguous` in the body before you retry. If ambiguous is false, nothing was done. If ambiguous is true, the add may have gone through; check membership before retrying.
- **backoff**: Back off for minutes, not seconds, and slow down. Nothing was done.
- **retry**: Safe to retry a READ after a short wait. On a SEND, see the delivery-unknown rule before you retry.
- **unknown**: DO NOT RESEND. Read the chat's messages and look for the returned `id` first.
- **partial**: DO NOT RESEND the same request. Part of it was already done; the body says how much.

<!-- END GENERATED: errors-table -->

"retry" on a SEND does not mean send again: a 502 on a send is delivery
unknown. Read [send-once.md](send-once.md) first.

### The 429s are different things

All of these are HTTP 429, and none of them means "try again in a second" by
default.

<!-- BEGIN GENERATED: errors-429 (do not edit; run node tools/generate.mjs) -->

| Body schema | `code` | Fields beyond `code` | Retry-After header |
|---|---|---|---|
| RateLimitError | `rate_limited` | `retry_after` | yes |
| WhatsAppRateLimitError | `whatsapp_rate_limited` | `retry_after` | no |
| DailySendCapError | `daily_send_cap_exceeded` | `retry_after` | no |
| ActionCapError | pattern `^daily_cap_[a-z_]+$` | `retry_after` | no |
| SandboxAllowanceError | `sandbox_allowance_exceeded` | `retry_after` | yes |
| GatewayBusyError | `gateway_busy` | `retry_after` | yes |
| CheckAllowanceError | `checks_spaced_out`, `check_allowance_used` | `retry_after` | yes |
| HistoryRequestTooSoonError | `history_request_too_soon` | `retry_after` | yes |
| QueueFullError | `queue_full` | `retry_after` | no |

The spec on the header: "Seconds to wait. Sent with rate_limited, gateway_busy, sandbox_allowance_exceeded, checks_spaced_out, check_allowance_used and history_request_too_soon."

<!-- END GENERATED: errors-429 -->

- `rate_limited`, `gateway_busy`, `sandbox_allowance_exceeded`: wait the
  `Retry-After`, then continue at a slower pace.
- `daily_cap_<class>` (warm-up protection on): stop that kind of action for
  today. `retry_after` says how long until it clears.
- `daily_send_cap_exceeded`: the operator stopped sends on this channel. Do not
  wait and retry; tell the person.
- `whatsapp_rate_limited`: WhatsApp throttled the number itself. Stop the loop,
  back off for minutes, and send less. Retrying fast makes it worse.

### Incorrect

```text
if status == 429: sleep(1) and retry
if status >= 500: retry up to 5 times
```

The first hammers a number WhatsApp is already throttling. The second resends a
message whose delivery is unknown.

### Correct

```text
switch body.code:
  send_unconfirmed            -> delivery unknown: read the chat, never resend
  rate_limited, gateway_busy  -> wait Retry-After, then slow down
  whatsapp_rate_limited       -> back off for minutes, send less
  daily_send_cap_exceeded     -> stop, tell the person
  not_linked, stood_down      -> stop, the person acts in the console
  default                     -> use the table above
```
