# Registrar — Follow-up TODOs

Deferred items from the initial build + live rollout (2026-07-09/10).
Not urgent — service is live and working at
https://mention-mate.hoangp.work/register. Pick up when there's a
concrete reason to (a real incident, a scale threshold, a new hire
asking for docs).

## IP-ban risk mitigation (deferred, no incident yet)

Userbot is passive-read-only, judged low/moderate risk at ~10-20 user
scale — see `docs/superpowers/specs/2026-07-09-team-rollout-design.md`
→ "Out of scope / future hardening" for full reasoning. If Telegram
ever actually flags/restricts an account:

1. First, cheap: raise `REGISTRAR_STAGGER_SECONDS` (just an env var).
2. If still needed: proxy each Telethon session through the admin's
   own already-owned Tailscale-connected devices (phone/laptop) for a
   free real-residential exit IP. Needs code: thread a `proxy=` config
   through `telegram_login.py`'s `TelegramClient(...)` calls. Do NOT
   default to paid residential-proxy services or extra VPS IPs (still
   datacenter-flagged, worse cost/benefit than the Tailscale option).

## Packaging / docs

- `registrar/.env.example` was never written (explicitly deferred in
  the original plan — needed real deploy values to write meaningfully,
  which now exist on the VPS). Worth adding now that the live `.env`
  shape is proven: `TG_BOT_TOKEN`, `REGISTRAR_HOST_DATA_ROOT`,
  `REGISTRAR_STAGGER_SECONDS`.
- Team-facing onboarding doc — original plan said "internal KB only,
  not this public repo" (this was written assuming a company-infra
  context). Team was actually invited via a direct Telegram group
  message instead (2026-07-10), so this may be moot — revisit whether
  a short doc is still useful for future hires.

## Hardening (flagged during final review + live-bug fixes, not blocking)

- `_finalize_in_background`'s container-launch step (inside
  `asyncio.to_thread`) has no exception handling — if
  `orchestrator.start_user_container` fails there, the user sees
  "queued" but never gets a running container or confirmation DM, and
  the only trace is a server-side log. Consider recording a
  `"status": "failed"` entry in `RegistrationStore` so at least the
  admin can see it without grepping logs.
- `RegistrationStore` writes (`store.py`) and `env_writer.write_text`
  aren't crash-atomic (`write_text` truncates-then-writes, not a
  tmp-file + `os.replace`). Accepted as YAGNI at current scale; ~2
  lines to fix if it ever matters.
- `RegistrationStore`'s `asyncio.Lock` only serializes within one
  process/instance, not across processes sharing the same JSON file.
  Not an issue today (single registrar process), just don't assume
  more safety than that if the deployment model ever changes.
