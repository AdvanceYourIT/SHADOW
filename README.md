# SHADOW – Stealthy Handler for Automated Data Optimization and Workflow

SHADOW is a browser extension for Microsoft Edge, Google Chrome and Mozilla Firefox that supercharges NinjaOne administrators with powerful, secure tools for managing, comparing, and migrating scripts and monitoring policies. SHADOW integrates directly into the NinjaOne web interface and connects seamlessly with your private GitHub repository for version control and change auditing.

<img width="128" height="128" alt="shadow_128x128" src="https://github.com/user-attachments/assets/7b65a2fc-019e-488b-9941-6e703f60d0bb" />

*Disclaimer: This is a private, independent project and is in no way officially affiliated with, endorsed by, or sponsored by NinjaOne, Inc.*

SHADOW works by talking to NinjaOne's own internal, undocumented web-app endpoints — the same private routes the NinjaOne web interface itself calls — rather than a published, supported public API. NinjaOne can change, rename, or remove these endpoints at any time without notice, which can break one or more SHADOW features until an update is released. Use at your own risk, and keep the extension up to date.

---

## Support

For questions, feedback, or feature requests, please open an issue in this repository or contact me.

Or visit me in Discord! [https://discord.gg/nY2WUKWn6P](https://discord.gg/nY2WUKWn6P)

---

## **Version 1.2.5 released!**

- **New: Gitea as a backup repository.** You can now back up to a self-hosted Gitea server, next to GitHub, Azure DevOps and Bitbucket. On the Backup tab you enter the server address, token, owner, repository, branch and an optional path prefix, and Test Connection tells an invalid token, a missing scope, a missing repository and an unreachable server apart. SHADOW asks the browser for access to that one server only, when you save or test, and tells you when that access has been withdrawn. Backup Now, Auto backup and the Template Library export write the files in a few commits (Gitea 1.20 and later; an older server gets one request per file) and skip files that did not change. The token is encrypted like the other tokens and is only sent to your server.
- **New: Compare with Gitea and Compare Policies with Gitea.** While Gitea is the backup destination they work like the Bitbucket versions: the statuses identical, different, only in NinjaOne and only in Gitea, a diff, Push Selected to Gitea and, for scripts, Apply Selected to NinjaOne. The repository is read as one archive download instead of one request per file, and when Gitea cannot be read the screen says so instead of listing every script as only in NinjaOne.
- **Changed: the popup has one Backup tab for GitHub, Azure DevOps, Bitbucket and Gitea.** Choose the repository type and its fields appear; tick "Use this repository for Backup Now and Auto backup" to make it the backup destination. This replaces the three separate repository tabs and the destination choice on the Options tab. Every repository keeps its own settings, so Compare and Import keep working with all of them.
- **Fixed: updating an existing script from a plain script file (restoring from the repository, or applying a compare) always set its Run as to System.** The script now keeps its own Run as, unless its language changes.
---

## Features

### Script & GitHub Automation
- **Download Scripts / Download Scripts (JSON)** – Export your entire NinjaOne script library as either PowerShell packages or raw JSON archives with SHA-validated payloads for compliance, cold storage, or tenant migrations.
- **Import Scripts from JSON** – Queue any number of SHADOW exports for re-import, preserve source category mappings that exist in your NinjaOne, and only assign the SHADOW category when category data is missing or the category id does not exist here, while skipping unsupported languages and respecting backup guardrails. Before anything is created, a **pre-check** lists scripts that already exist by name (skipped, never overwritten), files that are not valid JSON, category ids that do not exist in your NinjaOne, and scripts NinjaOne will probably refuse or cannot save again in its editor (more than 20 variables, a variable name with a character NinjaOne does not allow, an unknown variable type, duplicate or empty variable names, a dropdown without choices, a mandatory checkbox, a default that does not fit its type, a name over 200 or a description over 500 characters, or a missing name, code, language, architecture or operating system). Script variables are completed the way NinjaOne's editor does (missing technical names, keys and text defaults); you can still cancel. A rejected script now shows NinjaOne's own reason, with the real sizes of its variables, instead of only "status 400".
- **Compare with GitHub** – Launch a full-screen diff overlay that progressively loads your entire library (no file-count cap), highlights status buckets, filters results, previews inline diffs, and queues uploads per detected language/extension. JSON uploads now mirror **Backup Now** outputs, preserving script variables/parameters so GitHub exports stay identical to local backups. Selected scripts can be uploaded to GitHub, or applied from GitHub back into NinjaOne.
- **Compare with Azure DevOps** – The same full-screen diff overlay, filters, and per-script upload queue as Compare with GitHub — including applying selected changes back into NinjaOne — but against the Azure DevOps repository configured on the popup's **Backup** tab, an independent, additional sync target, not a replacement for GitHub. The repository is read one file at a time (paced to stay within Azure DevOps' limits), so a large repository takes a few minutes (the screen shows how many files it found and how far it is); a read that fails, even after trying again, stops the comparison with an error instead of showing every script as missing. The folder setting may have a leading slash or other capitals, and **Push Selected** updates the file a script was matched with, also in a subfolder; a new script gets the same file name as on the GitHub side.
- **Import from GitHub** – Browse the connected repository directly inside NinjaOne, multi-select PS1/SH/BAT/JS/VBS/CMD/JSON assets, choose a destination category (or preserve source categories), and import them in bulk with progress feedback and auto-refresh. A new `.sh` script gets one operating system (Linux by default, Mac by choice); an existing script keeps its operating systems and architecture when it is updated from a file.
- **Script Usage** – Open a single overlay that combines the former Used Scripts and Unused Scripts views, revealing where each script runs across policies, scheduled tasks, and system tray configurations, and flagging scripts that are not referenced anywhere so you can retire them safely. Each tab has its own live name/ID filter, and long reference lists collapse behind expandable summaries to keep large libraries readable. An optional **Include device-level overrides** toggle additionally scans every device's effective policy for automations added or changed directly on the device (one API call per device, with progress feedback), so scripts used only through device-level policy overrides are no longer reported as unused.
- **Script Search** – Search any text across every script's name, description and code from one overlay on the Scripts page. Matching scripts are listed with line numbers and highlighted snippets, and each result opens the script editor in a new browser tab. Matching is a plain, literal substring search with an optional **Match case** toggle. Read-only: script code is read throttled, kept in memory only while the overlay is open, and nothing is stored or sent anywhere.
- **Script Manager (Mass Script Management)** – Open one overlay that lists every script (metadata only — no script body is decoded) for fast, library-wide organization, with two tabs. **Categories**: filter live by name/description/ID and by Language, OS, Architecture, or Category; select scripts individually or with select-all; then **bulk add or remove a category** across the selection — additions are computed from each script's current categories so they're never overwritten, adding a category to an Uncategorized script replaces Uncategorized (as NinjaOne does), and a removal that would empty a script falls back to Uncategorized. An optional **Edit mode** enables inline renaming and description editing, with a confirmation guard that protects `ShadowGitSync:` markers. **Script Variables**: bulk add a new variable across every selected script, or update an existing one (matched by name) wherever it's already used — define it manually (type, default value, required flag, description) or **copy it from an existing variable on another script**, which pre-fills the same fields so it can still be tweaked before applying. Choose whether to also add it to scripts that don't have it yet or only update where it's already present, and a usage summary flags variable names that are reused across scripts with different types. Script names open in a new browser tab so the filter stays open in the original, and native scripts are automatically restricted to category-only changes.
- **Bulk Script Upload** – Create many scripts at once from a folder or ZIP of script files (`.ps1`, `.sh`, `.bat`, `.cmd`, `.js`, `.vbs`, subfolders included). Choose (or create) the category for the whole upload first, then review the list: every script keeps its file name (extension optional) and gets its language from the file extension. Scripts that already exist in NinjaOne are skipped, never overwritten, and can be hidden from the list with a checkbox (on by default), and a same-day backup is required first like for other imports. Scripts are created one at a time, and when NinjaOne asks for MFA the upload pauses until you complete it and press **Resume**; the results can be exported as CSV. A menu sets the operating system of new `.sh` scripts (Linux by default, or Mac). An optional checkbox converts the line endings of `.sh` files to LF (a shell script with Windows line endings usually fails on Linux and macOS); the list warns when a selected `.sh` file has them, and nothing is changed unless you tick it.
- **Gitea backup target** – Back up to a self-hosted Gitea server, next to GitHub, Azure DevOps and Bitbucket: pick it on the popup's **Backup** tab (one place for all four repository types, where the choice decides which fields you fill in), enter the server address, token, owner, repository, branch and an optional path prefix, and test the connection with a separate message for an invalid token, a missing scope, a missing repository or an unreachable server. SHADOW asks the browser for access to that one server only, writes the files in as few commits as possible (Gitea 1.20 and later: up to 100 files or about 2 MB per commit; older servers get one request per file), creates new files, updates changed files with their current version, skips unchanged files. While Gitea is the backup destination, **Compare with Gitea** (Scripts page) and **Compare Policies with Gitea** (Policies page) work like the Bitbucket versions: compare, push selected items to Gitea, and apply selected scripts back into NinjaOne.

### Template Library Sync
- **Compare Templates** – Analyse your environment against the official NinjaOne Template Library, review the remediation list, and optionally apply or skip updates with confirmation prompts.
- **Export Template Library** – Export every script in NinjaOne's Template Library (code and metadata, same file layout as Backup Now) as a ZIP, or commit them to a `template-library/` folder in your GitHub, Azure DevOps or Bitbucket backup repository. Only changed templates are committed, so updates to NinjaOne's templates show up as changes in git, and nothing is ever deleted from the folder. Read-only in NinjaOne.
- **Import from Public GitHub (ShadowGitSync)** – *(formerly the “Sync from GitHub” button — behavior unchanged.)* Keep individual NinjaOne scripts aligned with a third-party GitHub source by storing a raw URL in the script's description (`ShadowGitSync:<url>`). A preview-first overlay scans every tagged script, shows **Up to date / Changed / Error** status with side-by-side diffs, and applies code-only updates (name, categories, parameters, language/OS, and the description tag are all preserved). Before the first update is written, a single dialog lets you choose **Back up, then update**, **Update without backup**, or **Cancel** — and SHADOW notes when a full backup was already made today so you can skip a redundant one.
- **Import from Private GitHub** – Browse your token-authenticated **private** repository from the Template Library page, multi-select scripts, choose a destination category (or preserve the source categories), and import them in bulk with progress feedback. Configure the Token, Repository, Branch, and Path in the SHADOW popup → **Private GitHub** tab first.

### Ad-hoc Script Execution
- **Run Script Now (Device Search & Device pages)** – Paste a raw PowerShell script and run it once on selected devices, without saving it to the script library first — no need to build a permanent script for a one-off task. A step wizard walks through **Select targets** (organizations, then a device checklist filtered to Windows for this release), **Paste script**, and **Review & run**, with a persistent sidebar summarizing the chosen devices and script and Edit links back to either step. The pasted script is never written to your NinjaOne script library: SHADOW auto-creates a small reusable wrapper script (once, on first use) that decodes and executes a base64-encoded payload handed to it at run time — the same technique tools like ImmyBot and Rewst use to run ad-hoc scripts against NinjaOne. All selected devices are dispatched in a single request.
- **Software Patching list (Device and Organization page)** – Lists the installed software that NinjaOne can patch through third party software patching, matched against the NinjaOne patch catalog, with its current approval status in the policy that applies. Select products and enable them (critical and recommended: Approve; a product that is new to the list follows the policy's own Approvals setting when that is switched on) in the policy the device uses, or as a device override. Every write shows a preview, is throttled, read back and verified, and never removes or rejects anything. Matches on a name prefix are marked probable. Software patching must be switched on in the policy for approvals to take effect.
- **Reset Run Once flag (Device page)** – Make a "Run Once Immediately" scheduled automation run again on one device. Lists the device's Run Once schedules (or takes a UID), confirms, then runs the SHADOW automation "Reset Run Once Flag" (added to your script library on first use) that stops the agent, removes the schedule from the agent's run-once file (backup kept) and starts the agent again. Works for device-level and policy-level schedules. Not supported by NinjaOne; see `docs/reset-run-once-flag.md`.
- **Reset Run Once flag (bulk) and Clean up Run Once flags (Device Search)** – Bulk reset for a scanned schedule or a known UID on all Windows devices of the chosen organizations, started in batches. The cleanup shows a read-only overview of run-once entries of deleted schedules and removes only the ones you select after a confirmation. Both are built for very large tenants.

### Custom Fields & Metadata
- **Device Custom Fields – Export / Import** – Back up device-level metadata or restore field definitions from JSON exports, with per-file validation and backup enforcement.
- **Organization Custom Fields – Export / Import** – Move customer-specific metadata between tenants and ensure the definitions stay consistent across environments.
- **Location Custom Fields – Export / Import** – Keep branch/location data aligned by exporting and re-importing standardized definitions with a single click.
- **Custom Field Manager (Device / Organization / Location)** – Open one filterable table of every custom field for the selected scope and review each field's **Technician**, **Script**, and **API** permission. Switch on **Edit mode** to adjust those permissions plus the description, footer text, and tooltip text inline; **Apply** then submits every pending edit as throttled, MFA-aware writes that preserve writable field data while filtering out NinjaOne read-only/UI-only response fields before saving.
- **Custom Field Usage (Device / Organization / Location / System)** – From the Reporting page, open **Custom Field Usage** to scan every NinjaOne script's code for custom-field reads and writes (`Get`/`Set-NinjaProperty`, `Ninja-Property-Get/Set/Clear/Options`, the `ninjarmm-cli` get/set forms, and documentation variants) and cross-reference them against the defined Device, Organization, Location and System custom fields (System fields are inherited by devices, organizations and locations, so scripts using them are no longer flagged as undefined). A two-tab report (**By Field** / **By Script**) with a Scope filter shows which scripts read or write each field, flags defined-but-unused fields, used-but-undefined names, and read/write conflicts with a field's Script permission, and exports to HTML, CSV, JSON or Markdown (ready to paste into your documentation). The By Script tab also lists the devices each script ran on (activity log, last 7/30/90 days) with a link to each device's dashboard. Hover any counter or status badge for an explanation of what it means.
- **Custom Field Values (System / Organization / Location / Device)** – From the Reporting page, open **Custom Field Values** to report the values stored in custom fields. Pick a tab (System, Organization, Location or Device), tick the fields you want, optionally narrow to one organization, and click **Run report** to get one row per organization / location / device with a column per selected field. Exports to HTML, CSV, JSON or Markdown. Secure fields are never included.
- **Tag Usage** – From the Reporting page, open **Tag Usage** to see where every NinjaOne device tag is used: in scripts (`Set-NinjaTag`, `Remove-NinjaTag`, `Get-NinjaTag` and `Options-NinjaTag` in the script code, with the line), in the **Device tag** conditions of the target rules that dynamic policies use (with the operator, the other conditions of the rule and the dynamic policies the rule is assigned to), and in saved device searches. Dynamic policies are an add-on in NinjaOne: without it the report leaves out everything about dynamic policies (no Dynamic policies tab, column or counters). Four tabs (By Tag, Dynamic policies, Scripts, Saved searches) with search and a status filter; tags nothing uses are listed as **Unused** and tag names that a script or search uses but NinjaOne does not have are listed as **Not defined**. A tag name that a script builds at run time stays **dynamic / unresolved** and is listed per script. A part that cannot be read (for example dynamic policies are not available) is reported at the top instead of silently missing. Export as HTML, CSV, JSON or Markdown. Read-only.
- **Bulk Set Values (Organization)** – Set organization custom field values across all or selected organizations at once, two ways: **(1) enter a value manually** with a type-aware input for text, checkbox, numeric, date, single-select Dropdown, and Multi-select fields, or **(2) copy from a source organization** — pick one source org and select which field(s) to copy onto the targets. SHADOW writes only the record(s) for the chosen field(s) — every other value on the organization is left untouched; fields the source organization has not set are skipped so targets are never blanked out. Both pickers only show fields your technician role has Edit access to, since NinjaOne rejects any write that includes even one field you can't edit. Relational reference types are shown disabled. Includes org search, select-all, an "only where empty" option, and per-org progress with throttled writes.

### Policy, Backup & Compliance Operations
- **NinjaRemote Settings Audit (Device Search)** – Open the NinjaRemote Settings Audit overlay from Device Search, pick organizations (searchable, defaults to all), then choose which NinjaOne Remote settings to audit (Ask for confirmation, Confirmation timeout, Allow after timeout, Allow confirmation bypass, Require connection reason, Session timeout, On session close, Auto record, clipboard/wallpaper/keyboard options, …; new keys are picked up automatically and any key can be added by hand) and the rule each must meet. **Start Scan** shows every Windows workstation's effective value per setting and where it comes from (the device itself, its organization, or the tenant-wide default), highlighting violations; filter to rule violations and/or device overrides, export CSV or Markdown, and reset selected devices to organization defaults. Choose **Device types** (Windows workstations, servers or both) before scanning. Fix what the audit finds: **Apply Fix to Selected Devices** sets *On session close = Lock remote desktop* and/or *Require connection reason* on the selected devices (the complete advanced-settings block is saved with today's effective values, so nothing else changes, and the result is read back and verified); **Apply Fix to Organizations of Selected** does the same organization-wide (all device classes; organizations on the tenant default are skipped unless you opt in); **Reset Organizations of Selected to Tenant Default** undoes it. *Technician identifier format* is available as an audit setting.

- **Backup Now** – Run a full backup from the System Dashboard that collects scripts, policies, and custom fields (each individually toggleable in the popup's **Options** tab), applies automatic path sanitisation, honours the “force local backup” setting, and pushes to hardened, rate-limited GitHub, Azure DevOps, Bitbucket, or Gitea writes — whichever repository is ticked as the backup destination on the popup's **Backup** tab; only one runs per backup, never more than one active at once. The progress card has a **Minimize** button that docks it as a small status pill next to the SHADOW flyout menu (bottom-left) so it doesn't sit blocking the corner of the screen for the whole backup; click the pill to expand it again. With **Diff backup** enabled on the Options tab it instead keeps a single fixed `current/` folder in the repository and commits only the files that were added or changed since the last backup (one commit per category or batch, nothing when nothing changed), so GitHub, Azure DevOps or Bitbucket keeps the version history. Whatever the mode, the backup is uploaded one category at a time (scripts, custom fields, policies, technician permissions, custom field values), so a very large tenant no longer runs the NinjaOne tab out of memory; that means one commit per category (several for a very large category, which is split into batches of at most about 32 million characters). Nothing is ever deleted: an item you remove in NinjaOne stays in `current/` as backup. The optional custom field values backup does not include WYSIWYG fields (their HTML values can be very large) or Secure fields; the WYSIWYG field names are listed in `excludedFields` in each file.
- **Auto Backup Scheduling** – When Auto backup is enabled, SHADOW checks backup age at extension startup and automatically runs a full backup once it exceeds the configurable max-age threshold, keeping backups fresh without manual effort or redundant runs.

<img width="640" height="400" alt="shadowbackup" src="https://github.com/user-attachments/assets/4537e643-213e-46d2-a67b-6fe899ab46c0" />

- **Bulk Policy Assignment** – Apply a monitoring policy to a selected device role across every organisation at once via an overlay that supports progressive loading, select-all toggles, and real-time success/error reporting.
- **Organization Credentials** – From the Organizations page, list the credentials stored in every organization's Credential Exchange together with their numeric **ID** — the value you need to run a script "as" a stored credential through NinjaOne's API (for example from Tines or the NinjaOne PowerShell module's `-RunAs`), which NinjaOne's UI doesn't show. Filter by organization, name, type or ID, copy an ID with one click, and export as CSV or Markdown. Read-only: credential secrets are never read.
- **Download Policies (JSON)** – From the Administration ▸ Policies page (Agent/NMS/VM/MDM tabs), export every policy as a JSON ZIP grouped by device class — the same backup captured by **Backup Now**, available as a standalone, on-demand download.
- **Compare Policies with GitHub** – From the Administration ▸ Policies page, open a structural (path-by-path, not text) diff between each live NinjaOne policy and its GitHub-backed-up copy, with a **View Diff** per changed policy showing exactly which fields differ, **Select All** / **Upload Selected**, search and device-class filters, and a progress bar for both loading and bulk upload since a tenant can have 500+ policies. Upload only ever writes to GitHub, never back into NinjaOne.
- **Compare Policies with Azure DevOps** – The same structural diff, per-field **View Diff**, filters, and progress bar as Compare Policies with GitHub, against the Azure DevOps repository instead. Push Selected only ever writes to Azure DevOps, never back into NinjaOne — same read-only-toward-NinjaOne design as the GitHub version.
- **Policy Report** – Generate structured policy documentation from the Reporting page with selectable sections, PDF-friendly output, and optional raw JSON companion exports.
- **Policy Override Audit** – Launch the Overrides audit from the Reporting page to identify inherited vs overridden values across a policy tree and its devices. Device-level scanning is off by default (policy-level overrides only) since it fetches one config per device in the tree — check **Include device-level overrides** before running to also scan devices, at the cost of a slower run on large tenants. Filter by search/category/type, toggle **Hide clean** to drop blocks with no overrides, **Expand/Collapse all** at once, jump to any policy with **Open in NinjaOne**, and export results as a self-contained HTML file, JSON, CSV, or straight to PDF via **Print PDF**.
- **Asset Report** – Open a dedicated asset lifecycle view from the Reporting page that analyzes managed workstation/server inventory by warranty-age buckets, surfaces insights (e.g., old/unknown devices), and provides exportable report output — including a **Print PDFs** button that generates one PDF per selected organization — for stakeholder reviews. Narrow the report itself to specific **Organizations** and/or **Devices** via searchable multiselect filters (Devices narrows to whichever organizations are selected); the Hardware Lifecycle Report toggle is available whenever exactly one organization is selected. The device table has sortable **Model**, **OS** and **Warranty end** columns and filters for warranty state, OS support tier, device type and organization; the CSV adds device type, model, OS, OS support tier and the warranty dates and status.
- **Fleet Health Report** – A tenant-wide and per-organization health scorecard from the Reporting page, built from the same aggregate data behind NinjaOne's own System Dashboard: device health, patch and vulnerability status, backup failures, triggered alerts, and fleet composition, with organizations sorted by how much attention they need. Narrow which organizations are shown via a searchable **Organizations** filter (combines with the existing text search); no Devices filter here since the underlying data is aggregate-only, with no per-device rows. Export as a standalone HTML file, CSV (every metric, about 60 columns per organization), Markdown (a summary plus one table per metric group), or straight to PDF via **Print PDF**. **Save Snapshot** stores the numbers of the current view as `reports/fleet-health-snapshot.json` in your backup repository; the next time you open the report, a **Changes** panel shows what got worse or better per organization since then (also in the Markdown export and the saved HTML).
- **Automation Usage Report** – From the Reporting page, see which automations (policy-condition-triggered actions and manually/scheduled-run scripts) ran over a date range, how many times each ran, and success vs. failure counts, with a **By Organization** breakdown sortable by run count, name, or failures, plus a **Recent Failures** list and a live **Queued / Pending Automations** section for automations already dispatched but not yet run on their target device. Narrow the query itself to specific **Organizations** and/or **Devices** via searchable multiselect filters, matching Activities Report's own picker; like Activities Report, nothing is fetched until you click **Run**. Switch to **Executive Summary** for a condensed, client-ready view (headline numbers, top automations, per-organization rollup) — unlike the Full Report, it never defaults to showing every organization at once: select the client(s) in the Organizations filter and click Run, since this view is meant to be handed to a specific client. The search box, sort controls, and export buttons all apply to whichever view is currently shown, and Print PDF/Save HTML strip the filter controls so the exported document shows only the results. Export as a standalone HTML file, CSV, Markdown, or straight to PDF via **Print PDF**.
- **Technician Permissions Report** – From the Reporting page, audit every technician role's full permission set as a searchable role × permission matrix, save a snapshot to GitHub, and see a **Changes** tab diffing the current state against that snapshot on later runs (who changed what, where activity-log attribution is available). Export as a standalone HTML file, CSV, Markdown, or straight to PDF via **Print PDF**. Sysadmin-only by default — enable it for other technicians from the **SHADOW-Admin: RBAC Settings** overlay.
  <br>*Inspired by [ninjaone-technician-permissions-reporter](https://github.com/Icarari/ninjaone-technician-permissions-reporter) (MIT license) — reimplemented natively in SHADOW rather than embedded, since that project is a separate standalone Python/Playwright tool.*
- **Activities Report** – From the Reporting page, pull the tenant activity log for a minute-precision date/time range and filter by activity type (searchable multiselect — pick multiple types at once) and description text together (e.g. "Automation Completed" + "Software Updated" + description contains "SentinelOne") — combined filtering NinjaOne's own Activities page doesn't offer. Narrow the query itself to specific **Organizations** and/or **Devices** via searchable multiselect filters; nothing is fetched until you click **Run**, so you can set the range and filters first. Export as a standalone HTML file, CSV, Markdown, or straight to PDF via **Print PDF**. Sysadmin-only by default — enable it for other technicians from the **SHADOW-Admin: RBAC Settings** overlay.

*A note on PDFs: SHADOW's own report timestamps and layout are print-tuned, but the browser itself also adds its own header/footer (page title, URL, date, page number) to anything you print — that's Edge/Chrome/Firefox behavior, not something SHADOW can turn off. For a clean PDF, uncheck **Headers and footers** under **More settings** in the print dialog before saving.*

<img width="832" height="739" alt="bulkpolicyassignment" src="https://github.com/user-attachments/assets/f2d65b95-35ea-4d99-acae-b0238a17f0b1" />

- **Backup Security Overlay** – Track when backups were completed, view the daily status, and require a same-day backup before any script or field import can proceed.

### IT Asset Management (ITAM) Templates
- **Add Unmanaged Devices** – Open an overlay with curated ITAM parent/child templates grouped by technology stack, preview icon matches from your existing tenant, and queue role creation with automatic batching, countdown pauses, and resume prompts that avoid MFA lockouts.
- **Import Unmanaged Devices** – Load JSON template files generated by SHADOW to reproduce complex ITAM role structures in new tenants while reusing stored custom fields and hierarchy metadata.
- **Export Unmanaged Devices** – Capture your current unmanaged-role definitions as JSON for audit trails, change reviews, or peer sharing.
- Automations include smart batching, MFA-friendly pauses, resume prompts, and clear success/error toasts to keep long deployments reliable.

### Cloud Monitor Tools
- **Cloud Monitor Tools** – A button on the Organizations page opens an overlay for bulk Cloud Monitor work, with two modes.
- **Clone with new IP(s)** – Pick a template — either an existing Cloud Monitor (its type, frequency, timeout, and alert conditions are cloned as-is) or **Build new** (Ping, DNS, Port Scan, or HTTP/HTTPS, configured from scratch with no existing monitor required, though it starts with no alert conditions). Paste a list of new IP addresses (optionally `IP, Name` pairs), pick a target organization and location, and create one new monitor per line in a single throttled batch.
- **Move to organization** – Select one or more existing Cloud Monitors and move them to a different organization/location in a single bulk request.
- Toggle it on/off in the SHADOW popup under Options, and restrict it to sysadmins via RBAC Settings like any other feature.

### Role-Based Access Control (RBAC)
- **SHADOW-Admin: RBAC Settings** – A button visible only to sysadmin technicians, on **Administration ▸ Users ▸ Security Settings**. Opens an overlay listing every toggleable SHADOW feature with a checkbox, grouped by page (Scripts page, Template Library, Custom Fields, Reporting, Other) the same way the popup's Options tab groups its button-visibility toggles — this is an **allowlist**: only checked features are available to non-sysadmin technicians, and click **Apply** to save. Unchecked features (including any new SHADOW feature added in a future update, until you explicitly check it here) stay sysadmin-only. The first time you open it, before anything has been saved, every box is pre-checked to match the current always-on behavior, so clicking Apply without changing anything doesn't lock anyone out.
- **How it's stored** – Your choices are saved as a JSON payload in the value of a single, auto-created, tenant-wide **GLOBAL-scope custom field** (one value for the whole tenant, not per-device/org/location). The field's Technician permission is Read-only and its Script/API permissions are off, so every technician can read it (gating works instantly, with no NinjaOne Role changes needed) but none can edit it directly. Because GLOBAL-scope fields are fetched through a different endpoint than device/organization/location fields, this field never appears in SHADOW's own Custom Field Manager or Bulk Set Values pickers, for any technician. When you click **Apply**, SHADOW automatically and briefly makes the field editable (NinjaOne requires this to write a GLOBAL field's value), writes the new settings, then locks it straight back down to Read-only — no manual field editing required.
- **Enforcement** – Every gated SHADOW button/overlay checks the current technician's NinjaOne `sysadmin` flag live before rendering; features not on the allowlist are hidden entirely for non-sysadmins (not just disabled), including their checkbox in the SHADOW popup's Options tab.
- **Fail-safe design** – If the configuration was never saved, or can't be read at all (network error), features fail **open** (nothing restricted) so the extension never silently breaks for the whole team before it's configured. Once a sysadmin has explicitly saved an allowlist — even an empty one — it's enforced literally, restricting anything not on it to sysadmins. If a technician's sysadmin status itself can't be determined, that check fails **closed** (treated as non-sysadmin).

### Global Coverage & Secure Workflows
- Works with every NinjaOne domain worldwide (Europe, Canada, Australia, US Federal, multi-tenant, and more).
- Buttons, overlays, and settings are injected directly in the NinjaOne UI with streamlined refresh handling for a smooth operator experience.
- All automation respects strict security practices with validated inputs, encrypted credential storage, secure GitHub rate limiting, and migration helpers that remove any legacy plaintext tokens.

## Button Reference Inside NinjaOne

| NinjaOne area | Buttons added by SHADOW | What they do |
| --- | --- | --- |
| **System Dashboard ▸ Overview** | Backup Now | Trigger a full backup of scripts, policies and custom fields to whichever destination is selected in the popup — GitHub, Azure DevOps, Bitbucket, or Gitea, never more than one — or force a local ZIP download when configured, with automatic sanitization and hardened, rate-limited writes. |
| **Administration ▸ Library ▸ Template Library (Scripting & Automation)** | Compare Templates · Export Template Library · Import from Public GitHub · Import from Private GitHub | Check your tenant against the official Template Library, run **Import from Public GitHub** (ShadowGitSync) to update scripts straight from a raw GitHub URL stored in their description — with a preview diff and a back up / skip / cancel choice before any change is written — or use **Import from Private GitHub** to browse and bulk-import scripts from your token-authenticated private repository. |
| **Administration ▸ Library ▸ Automation** | Download Scripts · Download Scripts (JSON) · Import Scripts from JSON · Compare with GitHub · Compare with Azure DevOps · Script Usage · Script Manager · Script Search · Bulk Script Upload | Export scripts as PowerShell or JSON archives, import JSON exports back into NinjaOne, launch the GitHub or Azure DevOps diff viewer to audit live vs. version-controlled code (both can apply selected changes back into NinjaOne), open **Script Usage** — one overlay (replacing the former Used and Unused Scripts buttons) that reviews where scripts are used and which are unused across policies, scheduled tasks, and system tray configurations — or open **Script Manager** for Mass Script Management: list every script, filter by name/description/ID, Language, OS, Architecture, or Category, with a **Categories** tab (bulk add/remove categories, plus optional inline rename and description editing) and a **Script Variables** tab (bulk add/update a script variable by name across selected scripts, with a usage summary that flags naming conflicts). |
| **Administration ▸ Devices ▸ Device Custom Fields** | Export · Import · Custom Field Manager | Save device custom field definitions to JSON or restore them from a backup, or open **Custom Field Manager** to review and bulk-edit field permissions (Technician/Script/API) plus description, footer, and tooltip text. |
| **Administration ▸ Customers ▸ Organization Custom Fields** | Export · Import · Custom Field Manager · Bulk Set Values | Migrate organization-level custom fields between tenants or back them up safely, open **Custom Field Manager** to review and bulk-edit permissions and details, or use **Bulk Set Values** to set field values across all/selected organizations at once — either a manually entered value or values copied from a source organization (other values preserved). |
| **Administration ▸ Customers ▸ Location Custom Fields** | Export · Import · Custom Field Manager | Export or import location-specific custom fields in bulk, or open **Custom Field Manager** to review and bulk-edit permissions and details. |
| **Administration ▸ Customers ▸ Organizations** | Bulk Policy Assignment · Organization Credentials · Cloud Monitor Tools | Assign a monitoring policy to a device role for every organization at once, or open **Cloud Monitor Tools** to bulk-clone Cloud Monitors across new IP addresses (from an existing monitor or built from scratch) or move existing Cloud Monitors to a different organization. |
| **Administration ▸ Policies** (Agent/NMS/VM/MDM tabs) | Download Policies (JSON) · Compare Policies with GitHub · Compare Policies with Azure DevOps | Export every policy as a JSON ZIP grouped by device class, or launch a structural (path-by-path) diff between live NinjaOne policies and their GitHub- or Azure DevOps-backed-up copies, with **Select All** / **Upload Selected** (or **Push Selected**), a **View Diff** per changed field, filters, and a progress bar for large policy counts. Both only ever write to GitHub/Azure DevOps — by design, policy comparison has no import-back-into-NinjaOne option (unlike script comparison). |
| **Administration ▸ Users ▸ Security Settings** | SHADOW-Admin: RBAC Settings (sysadmin only) | Choose which SHADOW features are restricted to sysadmin technicians — an allowlist stored in a hidden, tenant-wide custom field. Only visible to sysadmins. |
| **Reporting** | SHADOW Policy Report · Overrides · Asset Report · Fleet Health · Automation Usage · Custom Field Usage · Custom Field Values · Tag Usage · Technician Permissions · Activities | Open the full Policy Report builder, the Policy Override Audit overlay, the Asset Report overlay, the Fleet Health Report, the Automation Usage Report, the Custom Field Usage report, the Technician Permissions Report, or the Activities Report. Asset Report shows managed workstation/server age distribution (based on warranty start), highlights aging/unknown assets, and supports export for planning and documentation. Fleet Health Report shows a per-organization scorecard (device health, patches, vulnerabilities, backups, alerts) from NinjaOne's own dashboard data. Automation Usage Report shows run counts and success/failure rates per automation over a date range, plus currently-queued automations. Custom Field Usage shows which scripts read/write each Device, Organization, Location and System custom field, with HTML/CSV/JSON/Markdown export. Custom Field Values lists the values of selected System, Organization, Location or Device custom fields with the same export options. Technician Permissions Report shows a role × permission matrix with GitHub-backed change tracking; sysadmin-only until enabled via RBAC Settings. Activities Report filters the tenant activity log by type and description text together over a date range; sysadmin-only until enabled via RBAC Settings. |
| **Device Search** | NinjaRemote Settings Audit · Run Script Now · Reset Run Once flag (bulk) · Clean up Run Once flags | Audit the effective NinjaRemote settings you choose (ask for confirmation, timeouts, connection reason, auto-record, …) on Windows workstations against your own rules, see per setting whether the value comes from the device, its organization or the tenant default, filter to violations/overrides, export CSV or Markdown, and reset selected devices to org defaults. **Run Script Now** opens a wizard to pick organizations/devices, paste a PowerShell script, and run it once on the selected Windows devices — without saving it to the script library. **Reset Run Once flag (bulk)** scans the Windows devices of the chosen organizations for Run Once Immediately schedules and resets one schedule (policy-level or device-level) on the devices you select, in batches, with a known-UID mode for very large tenants (experimental). **Clean up Run Once flags** shows a read-only overview of UIDs left in the agents' run-once file by deleted schedules and removes the ones you select after a confirmation (experimental). |
| **Device Dashboard (individual device page)** | Run Script Now · Reset Run Once flag · Software Patching | Same ad-hoc PowerShell runner as Device Search, pre-scoped to the device you're viewing — paste a script and run it once on just that device. **Reset Run Once flag** lists the device's "Run Once Immediately" schedules and runs a library automation that clears the schedule from the agent's run-once file so it can run again (experimental, see `docs/reset-run-once-flag.md`). **Software Patching** lists the installed software that NinjaOne can patch, shows its approval state in the policy that applies and enables it in that policy or as a device override. |
| **Organization Dashboard (individual organization page)** | Software Patching | The same Software Patching list for all devices of the organization. Enable products in the policies of those devices or as device overrides; the current and the new value are shown before anything is written. |
| **Administration ▸ Devices ▸ Roles (Unmanaged)** | Add Unmanaged Devices · Import Unmanaged Devices · Export Unmanaged Devices | Launch the ITAM template overlay to create curated unmanaged roles, import JSON template packs, or export your current unmanaged-role structure for reuse. |

---

## Getting Started

### 1. Installation

- [**Download SHADOW from the Microsoft Edge Add-ons Store**](https://microsoftedge.microsoft.com/addons/detail/shadow/kalnkhmddnjjdakhccjinkneidcbnmak)
- [**Download SHADOW from the Chrome Web Store**](https://chromewebstore.google.com/detail/shadow/lopnlcijjhokpejdphcpmbimfjffnaej)
- [**Download SHADOW from Firefox Add-ons (AMO)**](https://addons.mozilla.org/en-US/firefox/addon/shadow-advanceyourit/)
- Open NinjaOne in Microsoft Edge, Google Chrome or Mozilla Firefox (desktop, Firefox 140 or newer) and ensure the SHADOW icon appears in your browser bar. In Chrome and Firefox you may need to pin SHADOW from the extensions menu first.

### 2. Connect SHADOW to Your GitHub Repository

#### **Step 1: Create a Private GitHub Repository**

1. Log in to [GitHub](https://github.com).
2. Click the **+** icon (top right) and choose **New repository**.
3. Enter a repository name (e.g., `ninjaone-scripts`).
4. Set **Visibility** to `Private`.
5. (Optional) Add a README file.
6. Click **Create repository**.

#### **Step 2: Create a GitHub Personal Access Token**

1. Go to **GitHub Settings** → **Developer settings** → **Personal access tokens**.
2. Select **Fine-grained tokens** (recommended — see note below).
3. Click **Generate new token**.
4. Name your token (e.g., `SHADOW Extension`).
5. Set an **Expiration** as needed.
6. **Scopes:** Select your repository and enable `Contents: Read and Write`.
7. Click **Generate token** and copy it securely (you won't see it again).

> **Fine-grained tokens are recommended over classic tokens.** A fine-grained token can be scoped to just the one repository SHADOW needs. Classic tokens can't be scoped that narrowly — the `repo` permission they require grants access to *all* of your private repositories, not just the one you're connecting. If your GitHub host doesn't yet support fine-grained tokens, a classic token with the `repo` scope will still work, but the fine-grained option keeps SHADOW's access limited to what it actually uses.

#### **Step 3: Enter Your GitHub Details in SHADOW**

1. Click the SHADOW extension icon in your browser toolbar and open the **Backup** tab (the repository type is GitHub by default).
2. Fill in:
    - **GitHub token**
    - Repository (e.g., `username/ninjaone-scripts`)
    - Branch (e.g., `main`)
    - (Optional) Folder to compare, e.g. `MSPNXT/Test` (subfolders are included)
    - Auto-refresh comparison after upload (enable to reload the diff overlay automatically)
3. Click **Test Connection** and review the success banner, then choose **Save Settings** to persist your preferences.
4. If anything looks off, SHADOW now highlights the exact field that needs attention before encrypting and storing your GitHub details.
5. Backup-related settings — what **Backup Now** includes, **Force local backup**, and **Auto backup** / **Auto backup max age** — live on the **Options** tab and save immediately, independent of this token-gated save.

### 3. Connect SHADOW to Your Azure DevOps Organization (optional, extra sync target)

Azure DevOps runs alongside GitHub, not instead of it — connect it if you want a second place scripts/policies sync to, or if Azure DevOps is your primary source control instead of GitHub. Skip this section entirely if you only use GitHub.

#### **Step 1: Create an Organization, Project and Repository in Azure DevOps**

Already have an organization, project and Git repository you want to use? Note their names and continue with step 2.

1. Log in to [Azure DevOps](https://dev.azure.com) with your Microsoft account.
2. **Organization:** choose **New organization** and follow the prompts. The name you pick is the `myorg` in `dev.azure.com/myorg`, and is what you enter in SHADOW's **Organization** field.
3. **Project:** inside the organization choose **New project**. Enter a name, set **Visibility** to `Private` and **Version control** to `Git`, then click **Create**.
4. **Repository:** a new project already contains a Git repository with the same name as the project, and you can use that one. To add a separate one (e.g., `ninjaone-scripts`), open **Repos** → **Files**, open the repository dropdown at the top and choose **New repository**.
5. **Initialize it:** in **Repos** → **Files**, use **Initialize** (with a README) if the repository is still empty, so that the branch (e.g., `main`) exists before you connect SHADOW.

> **Names:** SHADOW accepts only letters, digits, spaces, dots, parentheses, underscores and hyphens in the organization, project and repository names. A name with any other character (or a `/`) is rejected with "Invalid organization, project or repository name".

#### **Step 2: Create an Azure DevOps Personal Access Token**

1. In Azure DevOps, click **User settings** (the person icon with a gear, top right) → **Personal access tokens** → **New Token**.
2. Name your token (e.g., `SHADOW Extension`).
3. **Organization:** select the specific organization from step 1 — not "All accessible organizations".
4. Set an **Expiration** as short as your workflow tolerates, and plan to rotate the token periodically.
5. **Scopes:** choose **Custom defined**, then under **Code** enable **Read & write**. Leave every other scope category untouched.
6. Click **Create** and copy the token securely (you won't see it again).

> **Azure DevOps PATs can't be scoped to a single repository.** Unlike a GitHub fine-grained token, the narrowest an Azure DevOps PAT can go is one organization with just the `Code` permission — that applies to every repository you can access in that organization, not just the one you're connecting. Picking the specific organization (step 3 above) and the `Code`-only custom scope (step 5) is still the least-privilege option Azure DevOps offers; there's no way to narrow it further to one repo.

#### **Step 3: Enter Your Azure DevOps Details in SHADOW**

1. Click the SHADOW extension icon in your browser toolbar, switch to the **Backup** tab and choose **Azure DevOps** as the repository type.
2. Fill in:
    - **Personal Access Token**
    - Organization (e.g., `myorg`)
    - Project
    - Repository
    - Branch (e.g., `main`)
    - (Optional) Folder to compare, e.g. `MSPNXT/Test` (subfolders are included)
3. Click **Test Connection** and review the success banner, then choose **Save Settings** to persist your preferences.
4. If you also want Azure DevOps to be the target for **Backup Now** / **Auto backup** (instead of GitHub), tick **Use this repository for Backup Now and Auto backup** at the top of the **Backup** tab — the destinations are mutually exclusive, so only one is ever the active backup target. **Compare with Azure DevOps** and **Compare Policies with Azure DevOps** work independently of this choice either way.

### 4. Connect SHADOW to Your Bitbucket Repository (optional, extra sync target)

Bitbucket runs alongside GitHub and Azure DevOps, not instead of them — connect it if you want another place backups sync to, or if Bitbucket is your primary source control. Skip this section entirely if you don't use Bitbucket. Unlike GitHub/Azure DevOps, there's no Compare with Bitbucket yet — it's a backup (push-only) destination for now.

#### **Step 1: Create (or choose) a Repository in Bitbucket**

1. Log in to [Bitbucket](https://bitbucket.org).
2. Open (or create) the repository you want SHADOW to back up to (e.g., `ninjaone-scripts`).

#### **Step 2: Create a Bitbucket Repository Access Token**

1. Open the repository in Bitbucket, then go to **Repository settings** → **Access tokens**.
2. Click **Create access token**.
3. Name it (e.g., `SHADOW Extension`).
4. Under **Permissions**, enable **Repositories: Write**.
5. Click **Create** and copy the token securely (you won't see it again).

> **Bitbucket App Passwords are deprecated — use a Repository Access Token instead.** Bitbucket also offers Workspace Access Tokens, but those require a Bitbucket Cloud **Premium** subscription. A Repository Access Token works on every plan, and is also the more narrowly-scoped, least-privilege option since it's tied to just the one repository rather than every repository in the workspace.

#### **Step 3: Enter Your Bitbucket Details in SHADOW**

1. Click the SHADOW extension icon in your browser toolbar, switch to the **Backup** tab and choose **Bitbucket** as the repository type.
2. Fill in:
    - **Access Token**
    - Workspace (the first segment of your repo's URL: `bitbucket.org/<workspace>/<repo>`)
    - Repository (the second segment — the repo slug)
    - Branch (e.g., `main`)
    - (Optional) Folder to compare, e.g. `MSPNXT/Test` (subfolders are included)
3. Click **Test Connection** and review the success banner, then choose **Save Settings** to persist your preferences.
4. If you want Bitbucket to be the target for **Backup Now** / **Auto backup**, tick **Use this repository for Backup Now and Auto backup** on the **Backup** tab — GitHub, Azure DevOps, Bitbucket, and Gitea are mutually exclusive as backup targets, so only one is ever active.

### 5. Connect SHADOW to Your Gitea Server (optional, extra backup target)

Gitea runs alongside the other repositories, not instead of them. Skip this section unless you want backups on your own Gitea server. Gitea 1.20 or later is recommended: it writes many files in one commit, so a backup is fast. An older server also works, but with one commit per file.

#### **Step 1: Create (or choose) a Repository in Gitea**

1. Log in to your Gitea server.
2. Click the **+** icon (top right) and choose **New Repository**.
3. Enter a repository name (e.g., `shadow-backup`) and set the owner (your account or an organization).
4. Keep the repository **Private**, and tick **Initialize Repository** (with a README), so that the `main` branch exists before you connect SHADOW.
5. Click **Create Repository**.

#### **Step 2: Create a Personal Access Token**

1. Click your avatar (top right) and choose **Settings** → **Applications**.
2. Under **Manage Access Tokens**, enter a **Token Name** (e.g., `SHADOW Extension`).
3. Choose the repository access that includes your backup repository (**All (public, private, and limited)** if the repository is private).
4. Under **Select permissions** set **repository** to **Read and Write**, and **user** to **Read** (optional: it lets Test Connection show who the token belongs to). Leave every other category on **No Access**.
5. Click **Generate Token** and copy it securely (you won't see it again).

> **The `user: Read` permission is optional.** With it, Test Connection can say who the token belongs to ("Connected as ..."). Without it, SHADOW still checks the repository and reports that it is found and writable; only a missing `repository` permission is reported as "The token is missing a scope (403)".
>
> **A Gitea token can't be limited to one repository.** It carries the access of the user it belongs to. To keep it narrow, create a separate Gitea user (for example `shadow-bot`), give it access to the backup repository only (**Settings** → **Collaborators**, or a team in the organization), and create the token under that user.

#### **Step 3: Enter Your Gitea Details in SHADOW**

1. Click the SHADOW extension icon in your browser toolbar, switch to the **Backup** tab and choose **Gitea** as the repository type.
2. Fill in:
    - **Server address** (e.g., `https://gitea.example.com`, or `http://gitea.local:3000` on a local network; use HTTPS for any server that is not on a local network)
    - **Personal access token**
    - **Owner** and **Repository** (the two parts after the server address in the repository's URL: `gitea.example.com/<owner>/<repository>`)
    - Branch (e.g., `main`)
    - (Optional) Path prefix, a folder in the repository for SHADOW's files, e.g. `backups`
3. Click **Test Connection**. The browser asks permission to reach that one server; allow it. Review the success banner.
4. Click **Save Settings**, and tick **Use this repository for Backup Now and Auto backup** to make Gitea the backup destination.

## Extension Popup Settings

The popup opens on the **Options** tab by default. It holds everything that
isn't specific to one repository connection — what a backup
contains, the script editor position, every button-visibility toggle, and
debug logging — so it's the one tab you'll return to most often, and it
saves each setting immediately rather than behind a "Save Settings" button.

### Options tab

| Control | Purpose |
| --- | --- |
| **Backup destination** | Shown here for reference only: the repository that **Backup Now** / **Auto backup** push to is chosen on the **Backup** tab. |
| **Backup Now includes** (Scripts / Custom fields / Policies / Technician permissions audit / Custom field values — opt-in) | Unchecking a category leaves it out of both the local ZIP and the GitHub/Azure DevOps upload the next time Backup Now (or Auto backup) runs. The first four default to checked; Custom field values is off by default. Custom field values leaves out Secure fields and WYSIWYG fields (HTML values can be very large and one file per scope cannot be split over several pushes); the WYSIWYG field names are listed in `excludedFields` in each file. |
| **Force local backup (skip remote upload)** | Overrides uploads and always downloads a ZIP to your machine — ideal for air-gapped backups — instead of uploading to the backup destination (Backup tab). |
| **Auto backup** | Runs full backup automatically on extension startup when backup age exceeds the threshold below. |
| **Auto backup max age (days)** | Maximum allowed backup age before startup auto-backup is triggered. |
| **Scan limits** (Requests at the same time / Minimum pause between requests) | How hard reports and scans that read many items (one request per organization, script or device) may press on NinjaOne: 1-8 requests at once (default 4) and 0-2000 ms between requests (default 150). Used by Organization Credentials, Custom Field Values, Custom Field Usage, Policy Overrides, Script Usage and the Policy Assignment Overview. Lower it if NinjaOne is slow or shows rate-limit errors. |
| **Script editor on right** | Off = default left, On = custom right-side placement for the NinjaOne script editor. |
| **Buttons** | One checkbox per SHADOW button/overlay, grouped by page — unchecking one hides it from NinjaOne immediately on open tabs. Sysadmin-only features (per the RBAC allowlist) don't appear here for non-sysadmin technicians. |
| **Enable debug logging** | Toggles additional console diagnostics (with secrets redacted). |
| **Last backup log** | Shows the log of the last backup (progress, current phase, and the memory use of the NinjaOne tab every 5 seconds), with Refresh, Copy and Clear. Recorded for every backup, also with debug logging off, and kept in the extension, so it is still there after the NinjaOne tab crashed. |

Every control on this tab saves immediately on change — there's no "Save
Settings" button here, and none of them require a GitHub, Azure DevOps,
Bitbucket, or Gitea connection to already be configured.

### Backup tab

One tab for all backup repositories. Choose the **repository type** (GitHub, Azure DevOps, Bitbucket or Gitea) and the fields of that repository appear. Every repository keeps its own settings and token, so Compare and Import keep working with each one you have configured. Tick **Use this repository for Backup Now and Auto backup** to make the shown repository the backup destination; only one is active at a time, and it is saved immediately.

#### GitHub

| Control | Purpose |
| --- | --- |
| **GitHub token** | Stored encrypted with AES-GCM so the extension can authenticate to your private repository. |
| **Repository** | Accepts `owner/repo` or a full HTTPS URL; determines where backups and comparisons read/write data. |
| **Branch** | Defaults to `main`, but can target any branch that contains your automation assets. |
| **Folder to compare (optional)** | A folder, or a path like `MSPNXT/Test`. Compare and Import read that folder **and all its subfolders**; **Push Selected** updates a script where it already is and puts new scripts directly in the folder. **Backup Now** does not use this setting. Capitals and slashes do not matter; an unknown folder shows a message instead of an empty result. Leave blank for the whole repository. |
| **Auto-refresh comparison after upload** | When enabled, the GitHub diff overlay reloads automatically after pushing updates. |
| **Test Connection** | Validates the token, repository, and branch before you run exports or backups. |
| **Save Settings** | Validates and sanitizes GitHub fields before persisting preferences for future sessions. |
| **Clear Credentials** | After a confirmation, removes the saved (encrypted) token. Repository, branch and path stay, so only a new token has to be entered. |

#### Azure DevOps

| Control | Purpose |
| --- | --- |
| **Personal Access Token** | Stored encrypted with AES-GCM, the same way the GitHub token is. |
| **Organization** | The Azure DevOps organization name (e.g. `myorg` in `dev.azure.com/myorg`). |
| **Project** | The Azure DevOps project that contains the target repository. |
| **Repository** | The Git repository name within that project. |
| **Branch** | Defaults to `main`, but can target any branch that contains your automation assets. |
| **Folder to compare (optional)** | A folder, or a path like `MSPNXT/Test`. Compare and Import read that folder **and all its subfolders**; **Push Selected** updates a script where it already is and puts new scripts directly in the folder. **Backup Now** does not use this setting. Capitals and slashes do not matter; an unknown folder shows a message instead of an empty result. Leave blank for the whole repository. |
| **Test Connection** | Validates the PAT, organization, project, and repository before you run comparisons or backups. |
| **Save Settings** | Persists the Azure DevOps connection details for future sessions. |
| **Clear Credentials** | After a confirmation, removes the saved (encrypted) token. The other connection details stay. |

#### Bitbucket

| Control | Purpose |
| --- | --- |
| **Access Token** | A Bitbucket Repository Access Token (Workspace Access Tokens are also accepted, but require Bitbucket Cloud Premium), stored encrypted with AES-GCM, the same way the GitHub token is. |
| **Workspace** | The Bitbucket workspace slug — the first segment of `bitbucket.org/<workspace>/<repo>`. |
| **Repository** | The repository slug — the second segment of that same URL. |
| **Branch** | Defaults to `main`, but can target any branch that contains your automation assets. |
| **Folder to compare (optional)** | A folder, or a path like `MSPNXT/Test`. Compare and Import read that folder **and all its subfolders**; **Push Selected** updates a script where it already is and puts new scripts directly in the folder. **Backup Now** does not use this setting. Capitals and slashes do not matter; an unknown folder shows a message instead of an empty result. Leave blank for the whole repository. |
| **Test Connection** | Validates the token, workspace, and repository before you run backups. |
| **Save Settings** | Persists the Bitbucket connection details for future sessions. |
| **Clear Credentials** | After a confirmation, removes the saved (encrypted) token. The other connection details stay. |

#### Gitea

A self-hosted Gitea server, for example on your own network. SHADOW reads and writes through Gitea's REST API from the extension's background; **Backup Now**, **Auto backup**, the Template Library export, **Compare with Gitea** (Scripts page) and **Compare Policies with Gitea** (Policies page) work. The two compare buttons are shown while Gitea is the backup destination, like the ones of the other repositories. To keep a comparison fast on a repository with many files, SHADOW reads the branch as one archive download (and, if the server does not allow that, reads each distinct file once).

| Control | Purpose |
| --- | --- |
| **Server address** | For example `https://gitea.example.com`, or `http://gitea.local:3000` on a local network. Saving or testing asks the browser for permission to reach **this server only** (an optional host permission); if you revoke it later, SHADOW says so and asks again on the next save. Use HTTPS for any server that is not on a local network. |
| **Personal access token** | Stored encrypted with AES-GCM, the same way the other tokens are, and only sent to the server address above. A password field with a Show/Hide button. Create it in Gitea under **Settings ▸ Applications** with **repository: Read and Write**, and **user: Read** if you want Test Connection to show who the token belongs to (see step 2 of the Gitea setup above). |
| **Owner** / **Repository** | The account or organization and the repository name (letters, digits, dot, dash and underscore). |
| **Branch** | Defaults to `main`. The branch has to exist (an initialised repository). |
| **Path prefix (optional)** | A folder in the repository, for example `shadow`. Backups and the files read back for import live below it. |
| **Test Connection** | Checks the token (`/user`) and the repository (`/repos/{owner}/{repo}`), with a separate message for an invalid token (401), a missing scope (403), a repository that is not found (404) and a server that cannot be reached. |
| **Save Settings** | Validates the fields, asks for the server permission and stores the settings. |
| **Clear Credentials** | After a confirmation, removes the saved (encrypted) token. The other details stay. |

### Private GitHub tab

Import-only — used solely by **Import from Private GitHub** on the Template
Library page (browsing and importing scripts into NinjaOne). Never used for
backups or comparisons, and stored separately from the GitHub token on the Backup tab.

| Control | Purpose |
| --- | --- |
| **GitHub Token** | Stored encrypted with AES-GCM, separately from the GitHub token on the Backup tab. |
| **Repository** | Accepts `owner/repo` or a full HTTPS URL for the private repository to import from. |
| **Branch** | Defaults to `main`, but can target any branch that contains your automation assets. |
| **Folder to import from (optional)** | A folder, or a path like `MSPNXT/Test`; scripts in its subfolders are included (leave blank for the whole repository). |
| **Test Connection** | Validates the token, repository, and branch before you browse/import. |
| **Save Settings** | Persists the private repository connection details for future sessions. |
| **Clear Credentials** | After a confirmation, removes the saved (encrypted) token. The other connection details stay. |

### Help tab

| Control | Purpose |
| --- | --- |
| **Help / Readme** | Opens this README on GitHub in a new browser tab. |
| **What's New** | Opens the release notes for the currently installed version in a new browser tab. |

---

## Typical Workflows

- **Backup:** Export all scripts from NinjaOne to a local ZIP archive or your GitHub repository via the Backup Now button, benefitting from automatic path sanitization and secure GitHub API writes.
- **Bulk Update:** Import multiple scripts by selecting one or more unpacked JSON files for upload to NinjaOne.
- **Audit/Compare:** Compare scripts in NinjaOne with versions in your GitHub repository to identify differences and maintain consistency.
- **Custom Field Migration:** Export device, organization, or location custom fields from one tenant and import them into another.
- **Policy Rollout:** Apply a monitoring policy to a device role across every organization with Bulk Policy Assignment.
- **Asset Lifecycle Review:** Use **Reporting → Asset Report** to quickly spot devices nearing replacement age, identify unknown warranty data, and export the overview for internal planning or customer-facing reports.
- **ITAM Template Deployment:** Use the unmanaged-device overlays to add curated templates, or import/export JSON packs to keep roles aligned across tenants.
- **One-off Script Run:** Use **Run Script Now** on Device Search or a device's own dashboard page to paste and run a PowerShell script once on selected devices, without saving it to the script library first.

---

## Security and privacy FAQ for SOC teams

SHADOW is often reviewed by a security team before it is approved. In short:

- **No data goes to the publisher or to third parties.** There is no analytics, telemetry or advertising code and no server operated by Advance Your IT. Traffic goes only to the NinjaOne instance you are logged in to and, if you configure it, one backup repository (GitHub, Azure DevOps or Bitbucket Cloud).
- **NinjaOne data is not cached in the browser.** Only settings, encrypted repository tokens and a short backup progress log are stored locally. Files are written to disk only when you explicitly export or download something, for example a local backup.
- **No remote code.** All JavaScript ships inside the extension package.
- **SHADOW never deletes anything in NinjaOne** and does not request access to all websites, history or cookies. The only optional access is to the one Gitea server you name, asked for by the browser when you save or test its settings; you can refuse or revoke it.

The full answers, including a permissions table, storage details, how tokens are protected and how to verify this yourself, are in the [Security and Privacy FAQ](https://shadow.advanceyourit.nl/security.html) and in the [Privacy Policy](PRIVACY.md).

---

## Security

- GitHub tokens, the Azure DevOps PAT, the Bitbucket access token, and the Gitea token are AES-GCM encrypted in the extension's local storage rather than kept as plaintext, each under its own storage key, and are only ever decrypted inside the background service worker — the NinjaOne page, its own scripts, and SHADOW's page-side modules never see the token value itself. (As with any browser extension, this protects against casual inspection, not against something that already has the same level of access as the extension itself — there's no OS keychain available to extensions to go further than that.)
- Messages that reach the GitHub/token-handling background code are authenticated with a per-page-load token embedded only in SHADOW's own injected script, so a forged message from any other script running on the page is rejected before it can reach the background service worker.
- Strict permissions and hardened content security policy by default.
- All user inputs—including repository names, folder selections, and file paths—are sanitized before any GitHub call is attempted.
- Every GitHub read/write flows through the secure wrapper with token validation, rate-limited requests, and hardened error handling to prevent misuse or credential leakage.
- Bulk backup uploads validate each generated destination path and abort safely if sanitization fails, keeping your repository free of unexpected files.
- Script, policy, task, device, and device role names sourced from NinjaOne, plus file names from GitHub, are HTML-escaped before being rendered in reports and pickers, preventing stored-XSS via maliciously named objects.
- Sysadmin-restricted features (e.g. the Ad-hoc Script Runner, when gated via RBAC Settings) re-check the current technician's sysadmin status inside the feature itself, not only at the button that opens it.

---

## Who Benefits from SHADOW?

- **NinjaOne administrators** with multiple tenants or environments.
- **IT teams and MSPs** using version control for scripts.
- Anyone who wants a fast, reliable, and auditable workflow for automation content in NinjaOne.

---

## Support

For questions, feedback, or feature requests, please open an issue in this repository or contact the maintainer.

---

## Credits

SHADOW got its start from a PowerShell script by [David Szpunar](https://github.com/dszp), which grew into this extension.

The Technician Permissions Report's layout and interactions are modeled on [ninjaone-technician-permissions-reporter](https://github.com/Icarari/ninjaone-technician-permissions-reporter) by Kevin Icart (MIT license), reimplemented natively in SHADOW so it runs on your already-logged-in NinjaOne session instead of a separate browser login.

---

*Disclaimer: This is a private, independent project and is in no way officially affiliated with, endorsed by, or sponsored by NinjaOne, Inc.*

SHADOW works by talking to NinjaOne's own internal, undocumented web-app endpoints — the same private routes the NinjaOne web interface itself calls — rather than a published, supported public API. NinjaOne can change, rename, or remove these endpoints at any time without notice, which can break one or more SHADOW features until an update is released. Use at your own risk, and keep the extension up to date.
