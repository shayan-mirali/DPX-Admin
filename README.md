# DPX Golf — admin dashboard

The content dashboard for [dpxgolf.co.uk](https://dpxgolf.co.uk): prices, venue
details, page copy, and the enquiries inbox.

Plain PHP 8. No framework, no Composer, no build step.

---

## ⚠️ Read this before deploying

**This must be uploaded into the same webspace as the website.** It is not a
separate application and cannot be hosted anywhere else.

The dashboard reads and writes the same files the public site uses:

- `storage/enquiries.jsonl` — where the website saves every enquiry
- `storage/content.json` — the edits the dashboard makes, which the website reads

Put it on a different server — Netlify, Vercel, a second IONOS space — and it
will show an empty inbox and its saves will change nothing, because the
website's files are on the other machine.

**Where it goes:** the web root, alongside `index.php`, so the dashboard sits at
`dpxgolf.co.uk/admin/`.

---

## What's in here

```
admin/            The dashboard itself
inc/              Shared with the website — see the warning below
config.sample.php Copy to config.php and fill in
storage/.htaccess Blocks public access to customer data
```

### The `inc/` folder is shared

`inc/content.php`, `inc/defaults.php` and `inc/helpers.php` are used by **both**
the website and the dashboard. They are copied here so this repo can be uploaded
in one go.

**The website's repo is the source of truth for them.** If you change site copy
in `defaults.php`, change it there and copy it here — or the two will drift and
whichever you upload last wins. Day-to-day copy changes should be made *in the
dashboard*, which writes to `storage/content.json` and touches neither file.

`inc/content.php` and `inc/defaults.php` must always be uploaded **together**.
`content.php` reads its content from `defaults.php`; on its own it is a fatal
error and a blank site, not a degraded one.

---

## Setting it up

1. Upload the contents of this repo into the web root
2. Copy `config.sample.php` to `config.php` on the server
3. Open `admin/setup.php`, enter the email and password you want
4. Paste the two lines it gives you into `config.php`
5. **Delete `admin/setup.php`**
6. Sign in at `admin/login.php`

Nobody can log in until step 4 is done, which is the right default for a
dashboard that has just been uploaded.

### Things FTP clients get wrong

**Turn on hidden files** before uploading (FileZilla: *Server → Force showing
hidden files*). Two files start with a dot and both matter:

- `admin/inc/.htaccess` — stops the dashboard's internals being fetched directly
- `storage/.htaccess` — stops customer names, emails and phone numbers being
  downloadable by anyone who guesses the URL

**`storage/` must be writable** by PHP — 755, or 775 if that isn't enough.

After uploading, check `dpxgolf.co.uk/admin/inc/auth.php` returns **403**. If it
returns the file instead, the dotfile did not arrive.

---

## What it edits

| Screen | Covers |
| --- | --- |
| Overview | What has been changed, the latest enquiry, and a way to undo everything |
| Venue details | Name, phone, emails, address, opening days and hours, booking link, company details |
| Pricing | Every price on the rate card, the VAT line and the conditions |
| Page content | Feature boxes, "who it's for" rows, "coming soon" cards, the numbers panel, the ticker |
| Enquiries | Everything the form has received — searchable, deletable, with CSV export |

---

## How saving works

**The dashboard never rewrites PHP.** Edits are written to
`storage/content.json`, which `inc/content.php` merges over the shipped defaults
in `inc/defaults.php`.

That separation is the whole design:

- A bad edit can put wrong words on the page. It **cannot** cause a syntax error
  or a white screen, because no PHP is ever generated.
- **Delete `storage/content.json` and everything returns to the shipped copy** —
  which is exactly what *Start over* on the Overview page does.
- Every save writes a timestamped backup to `storage/backups/`, keeping the last
  20, so yesterday's pricing is recoverable.
- Writes are atomic: written to a temp file and renamed into place, so a visitor
  mid-request sees the old version or the new one, never half of one.
- Deleted enquiries are appended to `storage/backups/deleted-enquiries.jsonl`
  before they go. They leave the list but are not gone for good.

Derived values follow automatically. Change a price and the "£33 each" line, and
the price range Google shows, both update themselves.

---

## Security

One shared email and password. The password is hashed with `password_hash`; the
email is compared case-insensitively, since it is not the secret half.

Sessions are httponly and same-site, the session id is regenerated on login,
every form carries a CSRF token, and failed logins are throttled to 8 per IP per
15 minutes. That throttle fails **closed** — a password nobody can brute-force
costs nothing, unlike a form nobody can submit.

**Password length is what matters here.** The throttle makes online guessing
slow, but this login guards customer names, emails and phone numbers. A few
unrelated words beats something short with punctuation in it.

---

## Requirements

PHP 8.0 or newer, with **mbstring**. Apache with `.htaccess` support — the
protection above depends on it, and would need translating by hand for nginx.

`cURL` is needed by the website's enquiry emails, not by the dashboard.
