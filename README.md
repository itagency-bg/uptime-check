# uptime-check

Външен uptime мониторинг на ITAGENCY.BG, независим от VPS-а (Phase 3).

GitHub Actions workflow (`.github/workflows/uptime.yml`) се пуска на всеки 5 минути и проверява:

- `https://itagency.bg/api/health` — 200 и `"ok":true`;
- `https://www.itagency.bg/` — 301/308 редирект към `https://itagency.bg/`;
- `https://test.itagency.bg/api/health` — 200 и `"ok":true`;
- `https://coolify.itagency.bg/` — 302 към Cloudflare Access (origin е жив, Access работи);
- `https://monitor.itagency.bg/` — 302 към Cloudflare Access;
- `https://crm.itagency.bg/` — 302 към Cloudflare Access (NextCRM, Phase 5);
- `https://files.itagency.bg/minio/health/live` — 200 (NextCRM MinIO файлово хранилище);
- Let's Encrypt сертификатите на origin (`95.111.232.137:443`) за `itagency.bg`, `www.`, `crm.`, `files.`, `test.`, `coolify.` и `monitor.` — валидни и с валидност > 7 дни.

При провал workflow-ът пада (червен) и GitHub изпраща email известие до потребителя, който
последен е променял cron израза (собственика на акаунта). За да получаваш известията, провери
в GitHub → Settings → Notifications → Email, че Actions известията са включени.

Забележки:
- Репото е **публично** (само публични URL адреси, без тайни), за да е безплатен Actions без лимит на минутите.
- GitHub изключва scheduled workflows в публични репота след 60 дни без активност — при нужда
  цъкни „Enable workflow“ в Actions таба или направи малък commit.
- Ръчно пускане: Actions → uptime-check → Run workflow.
