# Reset Radar

**Codex reset alerts in the native ChatGPT Activity sidebar, with automatic local time and language adaptation.**

No separate window, desktop application or additional API key.

## Get started

Use the `reset-radar/` skill in a compatible host, or paste this prompt into a personal assistant that supports scheduled tasks and persistent Activity status cards.

> Monitor Tibo (@thsottiaux) hourly for verified public manual Codex quota reset announcements. Use https://raw.githubusercontent.com/PengZoneLab/thsottiaux-Tibo-x-monitor/master/latest.md for discovery and confirm new actionable information against the original public post. Reuse one active native Activity card: short localized date/time and reset status in the title, one key detail in the description, source link in the expanded record. Keep the same card/title if unchanged. Adapt to my language, timezone, daylight-saving changes and date/time format; ask once if the timezone is unknown. Distinguish announcements, revised times, triggers, completions and withdrawals, excluding ordinary quota cycles, speculation and unverified information. Notify only on a substantive verified change and avoid duplicate alerts. If the feed is stale or unavailable, retain the last valid status and check the source logs; do not assume there is no new event. If Activity is unavailable, use existing scheduled notifications. If scheduling is unavailable, say so and offer on-demand checks. Do not inspect, redeem or change my quota or install another application.

## Card examples

Historical/illustrative formatting, not a current or future reset announcement.

| Language | Title | Description |
|---|---|---|
| English | Dec 30, 09:37 · Reset triggered | Last for now. Next unknown. |
| 中文 | 12月30日 09:37 手动重置已触发 | 近期最后一次，下次未公布。 |
| 日本語 | 12/30 09:37 リセット開始 | 当面最後。次回未定。 |
| Español | 30 dic., 09:37 · Reinicio iniciado | Último por ahora. Próximo sin anunciar. |
| Deutsch | 30.12., 09:37 · Reset gestartet | Vorerst letzter Reset. Nächster offen. |
| العربية | ٣٠/١٢، ٠٩:٣٧ · بدأت إعادة الضبط | الأخيرة حاليًا. التالية غير معلنة. |

Examples show the same display time only to illustrate the layout. Real events are converted to the user's timezone. Keep date/time and status visible in a narrow sidebar, and leave details in the expanded card.

## Compatibility

Native Activity and scheduling capabilities depend on the host. Reset Radar is a workflow, not a tool that adds either capability. Without Activity it falls back to existing scheduled notifications; without scheduling it supports on-demand monitoring. The public discovery source can be delayed or go offline; verify the original announcement, and distinguish it from individual account credit.

Source discovery: [PengZoneLab/thsottiaux-Tibo-x-monitor](https://github.com/PengZoneLab/thsottiaux-Tibo-x-monitor). Original announcements: [Tibo](https://x.com/thsottiaux). Reset Radar is an independent workflow, not affiliated with the source or OpenAI.

## V1.0

Early release candidate. The native Activity card has been updated with a verified historical reset and checked across routine monitoring. Automatic updates from a newly posted reset remain to be verified in live use.

