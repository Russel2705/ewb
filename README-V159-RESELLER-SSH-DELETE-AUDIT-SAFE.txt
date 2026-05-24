v159 reseller SSH delete audit-safe

Base: web v158 + bot v147g/v147e. Bot patch not required.

Scope:
- Keeps existing verified live scopes: Gmail-only reseller ZIVPN
  order/renew/delete, reseller topup QRIS invoice/payment via webhook,
  reseller SSH order live, reseller SSH renew live.
- Adds deep audit/readiness for reseller Gmail-only SSH delete only.
- Does NOT add SSH delete live. No /api/v159/bridge/reseller/delete/ssh/create
  is registered.
- VLESS/VMESS/TROJAN order/renew/delete remain locked/audit/dry-run.
- Trial remains untouched.

New endpoints (all audit/readonly/locked):
- GET  /api/v159/bridge/health
- GET  /api/v159/bridge/me
- GET  /api/v159/bridge/reseller/accounts?status=active|all
- GET  /api/v159/bridge/reseller/customer-scope-audit
- GET  /api/v159/bridge/reseller/flow-audit
- POST /api/v159/bridge/reseller/delete/dry-run
- POST /api/v159/bridge/reseller/delete/audit
- POST /api/v159/bridge/reseller/delete/ssh/audit
- GET  /api/v159/bridge/reseller/delete/ssh/audit
- ALL  /api/v159/bridge/reseller/live-locked  (always 423)

Audit checks (auditPass requires ALL):
- rich identity present (internalUserId resolved)
- reseller active by web AND by bridge
- customer account visible under reseller internalUserId
- strict binding: resellerId=internalUserId AND userId=r:internalUserId
- account service is ssh
- accountId match between request and bot return
- accountIdConfirm (when sent) equals accountId
- usernameConfirm (when sent) equals account.username
- bot dry-run audit ok
- scope returned by bot is reseller (or empty)
- bot audit reports serverExistsVerified
- refund preview present and finite, refundAmount >= 0
- balanceAfterPreview, when present, finite and >= 0
- refundApplied stays false (audit only)

Safety:
- No live write. No balance change. No refund applied.
- No invoice create. No account/server mutation.
- v116 legacy reseller SSH delete (Telegram-linked line) is left unchanged
  by v159; v159 ONLY upgrades the audit endpoint behind it to use rich
  identity so Gmail-only/non-linked resellers can run the audit. The
  existing v116 live create route is untouched.
- Notify privacy preserved: create/renew/delete tidak kirim Account ID,
  username, password, UUID ke grup. WEB QRIS topup notif grup tetap
  suppressed.
- Trial untouched.
- Telegram bot deposit flow unaffected.

Files changed:
- src/botBridge.js
- src/server.js
- package.json
- PATCH-V159-RESELLER-SSH-DELETE-AUDIT-SAFE.md (new)
- README-V159-RESELLER-SSH-DELETE-AUDIT-SAFE.txt (this file)

Next stage candidate (NOT in v159):
- v160 may add /api/v160/bridge/reseller/delete/ssh/create with v159
  preflight, confirm=DELETE_SSH_RESELLER, and post-verify on account
  status, refundApplied=true, and balance increased by refundAmount.
- That stage will also bump botBridge.resellerDeleteSshCreate to
  withRichIdentity. v159 leaves it as-is on purpose.
