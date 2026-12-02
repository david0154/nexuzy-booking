# cPanel deployment guide

## Document root

Preferred: point the domain's document root at `booking-website/public`.

cPanel → **Domains** → your domain → **Manage** → set *Document Root* to
`/home/ACCOUNT/booking-website/public`.

For the primary domain, cPanel fixes the document root at `public_html`. Options:

1. Upload the project to `/home/ACCOUNT/booking-website` and copy the contents of `public/` into `public_html`.
   Then edit `public_html/index.php` so `require dirname(__DIR__) . '/app/bootstrap.php'` points at the private
   folder (for example `require '/home/ACCOUNT/booking-website/app/bootstrap.php';`) and copy `public/.htaccess`
   into `public_html`.
2. Or extract the whole project into `public_html` and rely on the supplied root `.htaccess`, which rewrites every
   request into `public/` and blocks private folders.

Either way, verify with a browser that `https://your-domain.com/config/config.php` returns **403**, not the file.

## PHP version and extensions

cPanel → **Select PHP Version**:

* PHP **8.2** or **8.3**.
* Enable `pdo_mysql`, `openssl`, `mbstring`, `curl`, `zlib`, `fileinfo`, `gd`, `zip`.
* Set `memory_limit` to at least 256 MB and `upload_max_filesize` / `post_max_size` to at least 8 MB.

## Permissions

| Path | Mode |
| --- | --- |
| `config/` and `config/config.php` | `755` / `0640` |
| `storage/` and subfolders | `755` (or `775` if your host runs PHP as a different user) |
| `public/uploads/` | `755` |
| PHP files | `644` |

The installer checks these folders and tells you which one is not writable.

## Cron jobs

cPanel → **Cron Jobs** → *Add New Cron Job*. Use the PHP CLI binary for your account; if `php` is not on the
PATH, use the full path shown in cPanel (often `/usr/local/bin/php` or
`/opt/cpanel/ea-php82/root/usr/bin/php`).

```
*/5  * * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/expire-bookings.php
*/5  * * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/process-booking-queue.php
*/5  * * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/send-booking-emails.php
*/10 * * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/cleanup-expired-holds.php
*/15 * * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/reconcile-payments.php
*/30 * * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/send-expiry-reminders.php
0    */6 * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/backup-database.php
0    2   * * * /usr/local/bin/php /home/ACCOUNT/booking-website/cron/backup-files.php
```

If CLI cron is unavailable, call the HTTPS URL with the token from **Settings → API & Integrations**:

```
wget -q -O /dev/null "https://your-domain.com/cron/expire-bookings.php?token=YOUR_CRON_TOKEN"
```

Every worker writes a one-line summary to stdout; cPanel emails it to you. Each takes a lock in `job_locks`, so a
slow run is skipped rather than duplicated. A `Skipped: another … run is still active` line is normal.

## Email

Create a mailbox (for example `bookings@your-domain.com`) and use it for SMTP with the host `mail.your-domain.com`,
port `587` (STARTTLS) or `465` (SSL). Add SPF and DKIM records in cPanel → **Email Deliverability** so vouchers do
not land in spam.

## Razorpay

1. Create or sign in to the hotel's own Razorpay account and complete KYC.
2. Copy the Key ID and Key Secret from **Settings → API Keys**.
3. In Razorpay → **Webhooks**, add `https://your-domain.com/webhooks/razorpay` with a secret, then paste the same
   secret into Admin → Settings → Payments.
4. Start in test mode, place a test booking, then switch to live keys.

## Backups

Database and full backups are written to `storage/backups` (private, blocked by `.htaccess`). Download them from
**Admin → Backups** and keep a copy off-server. cPanel's own *Backup Wizard* complements — it does not replace —
the application backups, because it does not understand booking consistency.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| 403 on the whole site | Root `.htaccess` rewrite not permitted, or document root still points at `public_html` without the forwarder. |
| Uploads fail | `upload_max_filesize` too small, or `public/uploads` not writable. |
| Cron emails "Forbidden" | Wrong or missing `?token=`, or you used the web URL without the token. |
| CSS/JS missing | `ASSET` URL blocked by a security plugin; whitelist `assets/`. |
| Slow admin pages | Enable OPcache and set `innodb_buffer_pool_size` with your host. |
