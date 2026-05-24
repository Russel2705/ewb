# PATCH v159 - Gmail-only Reseller SSH Delete Audit Safe

Base: web v158 + bot v147g/v147e line.

## Goal

Tambah deep audit/readiness untuk reseller Gmail-only/non-linked SSH delete,
sebelum kandidat live stage berikutnya (v160). Patch ini WEB-ONLY. Tidak
membuka live SSH delete. Tidak menyentuh saldo, akun, server, atau invoice.

## Why audit-first

Reseller Gmail-only butuh refund preview yang benar (day-based) dan binding
internalUserId yang strict sebelum live delete dibuka. v115 lama hanya
audit untuk reseller Telegram-linked karena `resellerDeleteSshAudit` di
botBridge masih pakai `withIdentity` (Telegram-only). Reseller Gmail-only
non-linked tidak akan kebaca oleh bot di endpoint itu, sehingga audit
gagal sebelum sampai ke pengecekan refund.

v159 menyamakan pola dengan v157 (SSH renew audit) yaitu pakai
`withRichIdentity` (internalUserId/googleSub/email).

## Scope

Web-only:
- `src/botBridge.js`: `resellerDeleteSshAudit` upgrade ke `withRichIdentity`
  + paksa `scope=reseller`, `priceScope=reseller`, `service=ssh`.
  `resellerDeleteSshCreate` TIDAK diubah karena v159 tidak membuka live.
- `src/server.js`: tambah blok v159 (audit/readiness saja) tepat sebelum
  route `/health`. Bump versi `/health` ke
  `1.59.0-v159-reseller-ssh-delete-audit-safe`.
- `package.json`: version 1.59.0, description, webPatch, dan marker baru
  `gmailResellerSshDeleteAudit`.

Tidak ada perubahan lain. Bot tidak diubah.

## New endpoints (semuanya audit/readonly/locked)

- `GET  /api/v159/bridge/health`
- `GET  /api/v159/bridge/me`
- `GET  /api/v159/bridge/reseller/accounts?status=active|all`
- `GET  /api/v159/bridge/reseller/customer-scope-audit`
- `GET  /api/v159/bridge/reseller/flow-audit`
- `POST /api/v159/bridge/reseller/delete/dry-run`
- `POST /api/v159/bridge/reseller/delete/audit`
- `POST /api/v159/bridge/reseller/delete/ssh/audit`
- `GET  /api/v159/bridge/reseller/delete/ssh/audit?accountId=...&accountIdConfirm=...&usernameConfirm=...`
- `ALL  /api/v159/bridge/reseller/live-locked`     (always 423)

Tidak ada `/api/v159/bridge/reseller/delete/ssh/create` di v159.

## Audit checklist that must all pass for `auditPass=true`

Pre-bot (web-side hard checks before any bot call):
1. `ctx.activeByWeb && ctx.activeByBridge && ctx.internalUserId`
2. Account ditemukan di customer-scope reseller (lewat
   `v149CustomerAccounts(req,'active')`).
3. Account adalah service `ssh` (`normalizeServiceName(account)==='ssh'`).
4. Strict internal binding:
   - `account.resellerId === internalUserId`
   - `account.userId === r:internalUserId` (atau unwrapped sama)
5. `accountIdConfirm` (kalau dikirim) sama persis dengan `accountId`.
6. `usernameConfirm` (kalau dikirim) sama persis dengan `account.username`.

Bot-side (lewat `botBridge.resellerDeleteSshAudit` -> rich identity):
7. `bot.ok === true` (dry-run lolos di sisi bot).
8. `returned.accountId === request.accountId`.
9. `returned.service === 'ssh'`.
10. `returned.scope === 'reseller'` (atau kosong; jangan pernah `user`).
11. `returned.username === account.username` (kalau bot kirim username).
12. `bot.audit.serverExistsVerified === true`.

Refund preview (yang dipertanyakan brief):
13. Bot mengembalikan `refundAmount` (atau `refund.amount`); ditandai
    `refundAmountPresent=true`.
14. `refundAmount` adalah angka finite dan `>= 0` (boleh 0 untuk akun yang
    sudah expired - day-based).
15. `balanceAfterPreview`, kalau hadir, juga finite dan `>= 0`.
16. `refundApplied` HARUS `false` di tahap audit. v159 tidak menerapkan
    refund.

Semua dirangkum di response sebagai:

```json
{
  "v159SshDeleteAudit": {
    "auditPass": true,
    "safeToLiveSshDeleteLater": true,
    "liveDeleteStillLocked": true,
    "noLiveWrite": true,
    "noBalanceChange": true,
    "noRefundApplied": true,
    "noAccountMutation": true,
    "noServerMutation": true,
    "noInvoiceCreate": true
  },
  "refundPreview": {
    "refundAmount": 0,
    "refundDays": 0,
    "balanceBefore": 0,
    "balanceAfterPreview": 0,
    "refundApplied": false,
    "refundPreviewOk": true,
    "refundMode": "reseller_day_based_preview_only"
  }
}
```

`blockers` block menjelaskan tepat alasan kalau auditPass=false.

## Privacy / notify

Tidak ada perubahan notify. v159 tidak melakukan delete dan tidak
mengirim apapun ke grup. Notify privacy tetap seperti v158:
create/renew/delete tidak kirim Account ID, username, password, UUID
ke grup; WEB QRIS topup notif grup tetap suppressed.

## Trial

Tidak disentuh. Trial tetap seperti baseline.

## Bot

Bot v147g/v147e line tidak diubah.

## Identity contract dipakai v159

- `resellerId === internalUserId`
- `userId === r:internalUserId`
- Audit kirim `internalUserId`, `googleSub`, `email`, `telegramId` (kalau
  ada) ke endpoint bot `/internal/web/v1/reseller/delete/ssh/audit` lewat
  `withRichIdentity` (sama persis seperti SSH renew audit di v157).

## Future (v160 candidate, BUKAN bagian dari v159)

Kalau audit v159 lulus untuk reseller Gmail-only:
- v160 bisa membuka `POST /api/v160/bridge/reseller/delete/ssh/create`
  dengan preflight v159 audit, `confirmDelete: true`,
  `confirm: 'DELETE_SSH_RESELLER'`, dan post-verify:
  - returned `accountId` match
  - service ssh
  - scope reseller
  - resellerId=internalUserId, userId=r:internalUserId (post-state)
  - account marked deleted/inactive
  - `refundApplied === true`
  - balance bertambah sebesar `refundAmount`
- Dan bump `botBridge.resellerDeleteSshCreate` ke `withRichIdentity` di
  saat itu, BUKAN sekarang.

## Backup yang dipakai sebagai baseline

- `/root/opal-control-daemon-stable-v158-reseller-ssh-renew-live-safe-20260521-153438.tar.gz`
- `/root/vpn-web-purple-light-stable-v158-reseller-ssh-renew-live-safe-20260521-153438.tar.gz`

Sebelum apply v159, pastikan kedua backup ini ada di `/root/`.

## Files changed by v159

- `src/botBridge.js` (1 fungsi, 1 baris ganti)
- `src/server.js` (1 blok baru di akhir, 1 baris bump versi `/health`)
- `package.json` (version, description, webPatch, marker baru)
- `PATCH-V159-RESELLER-SSH-DELETE-AUDIT-SAFE.md` (file ini)
- `README-V159-RESELLER-SSH-DELETE-AUDIT-SAFE.txt` (changelog ringkas)

Tidak ada file lain berubah. Tidak ada file yang dihapus.
