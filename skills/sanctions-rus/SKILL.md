---
name: "sanctions-rus"
description: "Monitors official Russia-related sanctions sources, explains full acts in Russian, and prepares verified alerts and Russian DOCX lists under the user's publication policy."
---

# Sanctions RUS

Use this skill to configure, audit, or run Russia-related sanctions monitoring, including measures on third-country entities under Russia-related regimes. Establish relevance from the official regime and full document; an entity's country alone does not determine scope. Do not relabel unrelated sanctions as Russia-related. Keep urgent detection deterministic. Run translation and document preparation only after a verified, structured event exists.

This package provides instructions, onboarding, basic event/URL validation, and a DOCX renderer. The collector, source adapters, transactional outboxes, admission controller, and scheduler are deployment responsibilities; the reference requirements below do not mean those components are bundled or their live behavior has been verified here.

Read [completeness and recovery](references/completeness-recovery.md) when repairing missing sources, retry loops, historical queues, or language gates.

## Operating contract

1. For the seven-jurisdiction profile (US, EU, UK, CH, CA, AU, JP), run a full official-source cycle every 10 minutes. Check every configured required source in each calendar slot; partial retries do not replace the full cycle. Preserve an explicitly different user scope or cadence. Require at least one direct official source per jurisdiction; never let search results mask its failure.
2. Extract publication/effective dates, title, jurisdiction, canonical original URL, document version, content fingerprint, and parser version.
3. Treat a changed landing page, list timestamp, ETag, or generic notice as a discovery signal only. It is never publishable by itself.
4. After discovery, fetch the authoritative structured list or act and compare it with the last verified snapshot by the authority's stable record identifier.
5. Classify record-level changes:
   - identifier appears: new designation;
   - existing identifier changes materially: variation/amendment;
   - identifier disappears: revocation/delisting;
   - only timestamps, formatting, aliases, or other non-material technical fields change: correction.
6. Open the full original act and every relevant annex; a title or landing-page summary is insufficient. Read the operative articles and extract the concrete action, affected regime or instrument, effective date or expiry, affected categories and counts, practical legal effect, and whether the designation list changed. Count only newly added positions by categories actually present: individuals, entities, vessels, aircraft, banks, ports, or other explicit categories. Do not count aliases or corrected attributes as new positions.
7. Publish only fully structured events. A new-designation alert must contain verified non-zero category counts. A variation or removal alert must identify the affected record, stable ID, and material change. Never render internal event names such as `list_or_notice_update`.
8. If parsing, download, comparison, or verification fails, keep the discovery in `pending_enrichment`, record an internal health signal, send it only when operational notifications are enabled, and publish no sanctions news for the unverified event. Retry idempotently without advancing the verified snapshot.
9. If the count cannot be verified, say so only in the internal review queue; never invent a number or send a generic list-update alert.
10. Under an authorized alert-and-document policy, publish the urgent alert first. Control sanctions news, operational messages, and documents independently. Disabling service alerts must not disable sanctions news. Preserve the latest explicit user policy, pauses, cutoff, and delivery owner; a later instruction enabling news supersedes an older documents-only preference. Installing or updating the skill grants no publication permission. Every authorized user-facing alert must contain:
   - the neutral tag `[САНКЦИИ]` and jurisdiction;
   - a brief factual description in Russian;
   - the publication/effective date when verified;
   - one direct canonical link labelled `Оригинал:`.
   `Оригинал:` must be a direct URL to the specific document, act, notice, or record-detail page on the issuing authority's domain. Search engines and aggregators, including `news.google.com`, may be used only for discovery and must never appear in a user-facing alert. Do not publish English-only titles, internal event types, raw parser fields, search-engine redirects, generic landing-page text, or vague phrases such as “изменён санкционный режим”. State what the authority actually decided, which instrument and measures are affected, the operative date or term, the practical effect, and whether people, entities, vessels, or other list entries were added, changed, or removed. Put category counts or changed records inside the Russian description.
11. Mark delivery complete only after a validated platform receipt bound to the intended destination and content. Persist send intent before calling the sender. An unknown outcome stays in `review_required` without automatic resend; reconcile durable receipts first. Only a definite negative acknowledgement or proof that no send was attempted permits automatic retry. See [delivery recovery](references/architecture.md#delivery-intent-and-recovery).
12. Translate the complete new list into Russian after the acknowledged new-designation alert when alerts are enabled, or directly from the verified event under an authorized documents-only policy. Translate Ukrainian-language text into Russian as well. Use [resumable chunks](references/architecture.md#large-list-translation) for lists that exceed one bounded translation job; partial progress never permits a DOCX. Require the [Russian capitalization review](references/document-format.md#russian-capitalization) in both translation and separate role research before declaring their output verified.
13. Build a DOCX only for new records, using only non-empty sections. Every document's main heading must explicitly say «Антироссийские санкции», including lists of third-country companies under Russia-related regimes. Use `document_title_ru`, then `title_ru`, then a jurisdiction-bearing fallback; prefix «Антироссийские санкции – » unless the heading already contains `антироссийск` case-insensitively. Preserve the issuing jurisdiction, original title, and true measure type: «Антироссийские санкции – Япония: новые организации под экспортными ограничениями». Export restrictions must not become asset freezes. Never print empty section headings or phrases such as “не добавлены”. Use the compact numbered format in [references/document-format.md](references/document-format.md): verified positions or substantive roles for every individual, countries for foreign records, vessel IMO numbers when supplied, and active source links. Missing roles keep the DOCX pending; do not send a bare-name list or substitute a chat list for a requested DOCX.
14. Deliver the translated DOCX to the same configured Telegram destination. Its failure must not delay or invalidate the urgent alert. Variations, corrections, and removals do not create a “new list” DOCX unless explicitly configured.

## Alert format

Use this exact structure:

```text
[САНКЦИИ] <юрисдикция>
Дата: <дата на русском или ISO YYYY-MM-DD>

<Краткое фактическое описание на русском.>

Оригинал: <прямая официальная ссылка>
```

For a batch, repeat the same block for each verified event. Use two to four concise sentences when needed to make the act understandable without opening the link. For extensions, state the previous regime, the new expiry date, the measures that remain in force, the stated reason, and whether the list changed. Do not add analysis, predictions, editorial conclusions, or a second link.

## Russian capitalization

Capitalize personal, organization and geographical names correctly throughout alerts, translated records and DOCX. Preserve uppercase initialisms and legal forms such as ЕС, РФ, ПАО, ООО and НИИ, and official mixed case such as СПб. Apply the complete [capitalization rules](references/document-format.md#russian-capitalization) to every Russian output field, including names embedded in positions and grounds. Rendering preserves reviewed spelling; it does not verify or repair it automatically.

## Publication gate

The publisher must default to deny:

- `alertable = false` for unknown, generic, or unparsed events;
- allow publication only for event types validated by a source-specific adapter;
- require `structured = true` and the event-specific fields from the normalized contract;
- require `authority_domain` and a validated `official_url` whose host belongs to that authority and whose path identifies the specific document or detail page;
- reject search/news wrappers, redirectors, authority homepages, and non-authority hosts before the Telegram outbox;
- if canonical URL resolution fails, keep the item in `pending_enrichment`, emit a health reason, and publish nothing;
- make the renderer fail closed if any queued item lacks a valid direct official document URL;
- keep `detected`, `verified`, and `delivered` as separate durable states;
- update the authoritative snapshot only after a successful full parse;
- never mark a discovery consumed merely because a page changed.

For the UK Sanctions List, fetch the official CSV/XML after GOV.UK reports a change. Restrict the snapshot to the relevant sanctions regime and compare records by `Unique ID`. Ignore `Last Updated` by itself. New IDs produce designation events; changed material fields produce variation events; missing IDs produce delisting events. A first installation records a baseline without publishing historical records.

## Telegram onboarding

Read [references/configuration.md](references/configuration.md). A bot cannot create a Telegram channel.

- If a dedicated channel exists, require the user to add the bot as an administrator with permission to post, then validate access before activation.
- If no dedicated channel exists, select `agent_chat` and bind delivery to the user's current primary agent conversation. Send both alerts and DOCX files there.
- With explicit authorization for the onboarding test, send a test message and require successful delivery before enabling the scheduler. A skill update alone does not authorize a test send.
- Store the bot token only in an environment variable or secret manager. Keep channel identifiers in local configuration, never in the skill or repository.

For a standalone Telegram bot, run `python3 scripts/configure.py --config ./config.json --mode agent_chat --destination ... --verify` and supply the current private-chat identifier. In an agent platform, use its current-conversation binding instead of copying a numeric identifier into the repository. For a channel, use `--mode channel --destination ... --verify`.

If delivery is temporarily unavailable, retain records and send evidence in the local outbox. Before reconnecting any destination, use the user's explicit queued-record policy or obtain one: review and publish selected records, publish all, or establish a current baseline without publishing history. Default to review; never flood a destination automatically. Recovered historical events stay held unless specifically authorized, and publication permission does not resolve an unknown prior send. Keep one delivery owner; a repair or enrichment worker must not independently replay or send completion callbacks owned by its launcher.

## Reliability rules

Follow the state model and failure boundaries in [references/architecture.md](references/architecture.md). Use SQLite or another transactional store for checkpoints, snapshots, pending enrichment, and outboxes. Report fetch coverage, semantic coverage, and delivery-inclusive health separately. Advance a semantic jurisdiction checkpoint only after all required sources have been completely processed or explicitly classified outside scope from full documents. A successful fetch, quiet cycle, or old receipt does not prove processing or new delivery. Return a non-zero service exit code on a critical source or persistence failure and use the configured authorized operational-alert route.

For source-specific changes, read [references/source-adapters.md](references/source-adapters.md). If EUR-Lex XHTML is unavailable or contains an error page, use the [official PDF fallback](references/source-adapters.md#european-union) and verify the complete act, every page and every table record before accepting it. Keep bounded deterministic collection possible during model work using the deployment's approved resource admission rules; do not release another owner's lease, raise limits, or change models to make a check pass.

When an official API becomes unavailable or blocks automated requests, migrate only to another public endpoint controlled by the same authority. Prefer a server-rendered official page or official downloadable document. If the page embeds structured application state, parse that state as JSON without HTML-decoding the complete script body first; decode individual extracted text fields instead. Require the same document identity, version, dates, and coverage checks as for the API. Keep the old checkpoint until a full shadow cycle confirms every required source and jurisdiction.

For cross-programme actions, do not apply the Russia relevance filter to an index-card title alone. If an official action card announces a designation, list update, amendment, or delisting, fetch the authoritative detail page first. Match changed records to Russian entities using the record body and stable identifiers; parse `old -to- new` rows as variations, including newly added sanctions programmes and secondary-sanctions status. If detail enrichment fails, retain the discovery, fail the source coverage check, and do not advance its checkpoint.

Before enabling publication, test at least: new designation, variation, technical correction, delisting, unavailable or malformed structured list, first baseline, failed Telegram delivery, duplicate retry, Russian alert copy, canonical original-link rendering, rejection of a `news.google.com` wrapper, rejection of a non-authority host, acceptance of a direct authority document URL, any fallback parser introduced for an official source, and a cross-programme case whose card title omits Russia while the changed record is Russian. Exercise lost acknowledgements, crashes before and after receipt persistence, mismatched bindings, metadata-only duplicates, and historical holds without real sends. For designation events with alerts enabled, verify the delivery sequence separately: Telegram acknowledges the alert first, then the Russian DOCX is sent. Under documents-only policy, verify that text remains suppressed. Separately test news enabled with operational messages disabled, each required source attempted in consecutive 10-minute calendar slots despite jitter/backoff, and document delivery blocked until a matching positive news receipt when both outputs are required. Check the generated DOCX heading, roles, numbering, active links, and absence of a duplicate prefix. Live acceptance of the news-plus-document path needs two bound platform receipts in that order, not just a running timer or a generated file; do not make test sends without authorization. Run one complete shadow cycle with notifications disabled, confirm all required jurisdictions remain semantically covered, then enable the scheduler only under existing authorization. These are deployment acceptance requirements; passing the bundled helper tests alone does not establish them.

After a material monitoring improvement, prepare a sanitized reusable release. Run the package tests and privacy scan, publish only if both pass, and never include production configuration, runtime state, secrets, destinations, logs, or private paths. Keep repository-specific branch and push permissions outside the reusable skill.

## Input and output

Use the normalized event contract in [references/event-contract.md](references/event-contract.md). Render a document with:

```bash
python3 scripts/validate_event.py event.json
python3 scripts/render_docx.py event.json sanctions-list.docx
```

Validate the package before sharing:

```bash
python3 -c 'import docx'
python3 scripts/privacy_scan.py .
python3 -m unittest discover -s scripts/tests -v
```

Do not include production tokens, chat identifiers, local absolute paths, state databases, logs, real user names, employer names, or document author metadata in a reusable package.
