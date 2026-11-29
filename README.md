# pick-by-milana

Next.js static export for [pickenglish.ru](https://pickenglish.ru), deployed to Timeweb via GitHub Actions.

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build:beget
```

This creates `beget-deploy/` with static pages + PHP handlers.  
Real `send-anketa.config.php` is never included.

## Deploy to Timeweb (GitHub Actions)

Workflow: `.github/workflows/deploy.yml`

- Runs on every push to `main` and via **Actions → Deploy to Timeweb → Run workflow**
- Builds with Node 22 (`npm ci` + `npm run build:beget`)
- Uploads `beget-deploy/` to `~/public_html/` over SSH/rsync
- Does **not** use `rsync --delete`
- Never overwrites server `send-anketa.config.php` or `.htaccess`

### Required GitHub Secrets

| Secret | Value |
|---|---|
| `TIMEWEB_HOST` | SSH host from Timeweb panel (e.g. `server42.timeweb.ru` or server IP) |
| `TIMEWEB_USER` | Timeweb account login (e.g. `ck776150`) |
| `TIMEWEB_PASSWORD` | Panel / SSH password |

Add them at:  
https://github.com/alishera1977/pick-by-milana/settings/secrets/actions

## Anketa → Telegram

After a user submits the form:

1. `send-anketa.php` notifies Milana in the service chat (Bot API).
2. If the Telegram username is valid, the notification includes an inline button **Написать клиенту**.
3. The button opens `https://t.me/USERNAME?text=...` with a prefilled teacher message.
4. Milana sends the message manually from her personal account.

### Config on the server

Edit production `~/public_html/send-anketa.config.php`:

```php
return [
    'telegram_bot_token' => '...',
    'telegram_chat_id' => '...',
];
```

Do not commit this file.  
`telegram_bot_username` is no longer required.

### Teacher scenario keys

| Website value | Scenario key |
|---|---|
| `masha-start` | `masha` |
| `gleb` | `gleb` |
| `vlada` | `vlada` |
| `nastya` | `nastya` |
| `fedya` | `fedor` |
| `lera` | `lera` |
| `masha-expert` | `mary` |
| anketa without teacher (`variant=milana`) | `milana` |
| `help` | `selection` |

Mapping and message texts live in `telegram-app-lib.php`.

Page URLs for teachers stay unchanged (`/teachers/masha-expert/`, `/teachers/fedya/`, etc.).
