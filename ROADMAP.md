# Renyyt development plan

The current source version is 1.0.2; the GitHub baseline was 0.8.0.
Keep changes small and reviewable, and maintain green CI before adding features.
Future version bumps default to patch-only unless explicitly decided otherwise.

## Open worklist

This is the single list of pending work, including items previously recorded in
conversation notes. The sections below retain completed work and architectural
context. Listing a proposal here does not mean that it is already implemented.

**Upstream service change:** Pirkanmaan Jätehuolto has announced that the current
Oma jätehuolto service will end on **15 January 2027**, with customer services
moving to <https://oma.renyy.fi/>. See the [README notice](README.md#oma-jätehuolto--palvelun-muutos-1512027).
Assess the new service's capabilities, Renyyt's compatibility and the continued
need for renyyt.fi before prioritising further investment in this backlog.
The new service may make renyyt.fi unnecessary; compatibility and continued
operation have not been established.

1. [ ] **Clarify the “Astiat” menu label.** Consider “Järjestele” or another name
   that accurately describes the bin visibility settings. Update all nine UI
   languages, guides and affected tests when the wording is chosen.
2. [ ] **Clarify the “Asenna” menu label.** Use a short multiword label that makes
   installing the application or adding it to the home screen understandable.
   Update translations, guides and tests together.
3. [ ] **Clarify the “HTTP-kutsu” menu label.** Spell out the purpose more clearly,
   accounting for HTTP/curl examples, embed links and browser-only JSON import.
   Update translations, guides and tests together.
4. [ ] **SEO, GEO, AEO, LLMO and AIO.** Assess relevant improvements, plan and
   implement them, and evaluate and implement new features that support them.
   Prioritise this work in light of the upstream service change.
5. [ ] **Review and merge the GHCR statistics retry fix — [PR #35](https://github.com/janilahti/renyyt/pull/35).**
   The proposed fix retries a temporary public package-page failure once after
   20 seconds and retains validation and failure reporting. It remains a pending
   PR, not a feature already merged into main.
6. [ ] **Review the JavaScript development dependency updates — [PR #37](https://github.com/janilahti/renyyt/pull/37).**
   Assess Playwright, ESLint and globals updates, resolve CI findings, align
   Playwright with the digest-pinned visual renderer, and review any genuine
   baseline changes while retaining strict comparisons.
7. [ ] **Assess the Python container update — [PR #38](https://github.com/janilahti/renyyt/pull/38).**
   Evaluate the proposed Python 3.14-to-3.15 base-image change. If adopted, align
   the container, current-Python CI/build/release tooling and documentation,
   preserving the Python 3.8 compatibility requirement unless separately changed.
8. [ ] **Owner: confirm Dependabot security updates.** Verify the separate
   automatic security-update setting. Dependency alerts and version updates have
   been enabled; the administrative API for this setting returned HTTP 403 at the
   recorded 2026-11-07 check, so the toggle still needs owner confirmation.
9. [ ] **Continue Windows/macOS packaging decisions — [PR #31](https://github.com/janilahti/renyyt/pull/31).**
   Keep the investigation PR open as agreed and update it when findings change.
   Review Windows MSI/MSIX and macOS PKG/optional DMG choices, Python bundling,
   installation, updates, safe removal/purge, signing/notarisation,
   reproducibility and platform CI before deciding on installer implementation.
10. [ ] **Native mobile applications and home-screen widgets.** Use the
    [mobile investigation](MOBILE.md) as the starting point. Agree initial
    device/OS targets, distribution/signing and the locked-device credential
    policy before a prototype. Then validate a bounded Android-first prototype
    with a shared minimal snapshot, visible freshness, a widget and optional
    local reminders. Prove background behaviour on real devices before expanding
    to iOS/WidgetKit or store distribution.
11. [ ] **Real Safari/iOS integration checks.** Check PWA installation,
    calendar export/sharing, offline use and push delivery on actual devices.
    Automated Playwright WebKit coverage is already in place; it does not verify
    operating-system integration on shipping Safari/iOS devices.
12. [ ] **Prepare the next release when requested.** Collect the changes since
    1.0.2, update VERSION/CHANGELOG and release notes, run the applicable complete
    checks and publish the existing tar.gz, ZIP, deb/rpm and OCI/GHCR formats.
    The release date and execution remain a separate decision; the default next
    version is 1.0.3 unless a different version is explicitly agreed.

## Completed quality gates

- [x] Python 3.8/3.14 tests, Ruff, branch coverage (minimum 78%), ESLint and frontend helpers.
- [x] Production build, installed-package smoke checks, reproducible archive/wheel and container readiness/shutdown checks.
- [x] Functional browser coverage on Chromium, Firefox and WebKit.
- [x] Mobile layout/touch checks at 320, 390 and 430 pixels, including dialogs and embed.
- [x] Stable Chromium visual comparisons: Finnish at 320/430/768/1280 and Arabic at 320/1280, both light/dark; 84 baselines compared twice.
- [x] Arabic and Persian RTL: logical layout, mixed-direction isolation, dates, keyboard controls, dialogs, ordering and embed.
- [x] Estonian (`et`, `et-EE`), short README guides in all nine UI languages, and reproducible tar.gz/ZIP release packaging.
- [x] Vietnamese and Simplified Chinese (`zh-Hans`, `zh-CN`), with mobile/tablet/desktop functional checks and IME handling.
- [x] Manual ordering in normal view, compact/embed order preservation and space-efficient desktop controls.
- [x] Documentation/deployment review and lightweight Markdown CI, with conservative full checks for code/configuration and mixed changes.

These are ongoing regression requirements, not work to repeat from scratch.
Screenshot languages remain Finnish and Arabic; other languages have functional coverage.

## Distribution packages

- [x] OCI/GHCR publication workflow, initially linux/amd64; NuGet is out of scope.
- [x] New default port 18514, flat /etc/renyyt.env and native 1.0.0 migration checks.

- [x] Implement system-Python deb/all and rpm/noarch base packages for Debian/Ubuntu, Fedora and RHEL 9+ families.
- [x] Separate ordinary removal (retain settings/data) from explicit purge, with systemd integration and reproducible builds.
- [x] Suggest `python3-pywebpush` directly in deb/rpm metadata and document repository checks, isolated-venv fallback, VAPID keys and internal scheduling.
- [x] Linux packages rely on distribution Python 3.8+; no pip or bundled interpreter.
- [x] Implement signed APT/DNF repositories on the project GitHub Pages site, release integration, weekly renewal and authenticated client tests.
- [x] Complete owner-only signing-secret and Pages setup; first public deployment and maintainer APT installation verified.
- [x] Retain published deb/rpm files byte for byte, authenticate previous state, sign only new RPMs and test append/refresh/replacement behavior.
- [x] Agree first targets, remove/purge semantics and base-only scope with the maintainer.

Windows/macOS follow-up is tracked in the open worklist above.

Source archives (tar.gz/ZIP), a Python package and native Linux packages are implemented.
Distribution lifecycle checks gate deb/rpm release assets; Windows/macOS installers remain unimplemented.
Preserve the small runtime and avoid unnecessary dependencies.

## Mobile application investigation

- [x] Compare the existing PWA with WebView/wrappers, Capacitor-style hybrid, Flutter/React Native and native implementations.
- [x] Evaluate Keychain/Keystore credential handling, Web Push/native push, background refresh and store distribution.
- [x] Treat native home-screen widgets as a primary requirement, including their data refresh and privacy boundaries.
- [x] Recommend an approach and scope before starting a mobile implementation.

[MOBILE.md](MOBILE.md) records the 2026-10-21 investigation and sources. The
recommendation is an Android-first Capacitor proof of concept reusing the web UI,
with native credential storage/fetching and a Kotlin/Glance widget; iOS needs a
separate SwiftUI/WidgetKit extension. This is a recommendation, not an implemented
or production-approved app.


Prototype decisions and device validation are tracked in the open worklist above.

The current PWA and Web Push reminders are implemented; native apps and widgets are not.
Periodic Background Sync may improve freshness but must never be the only reminder mechanism.
Web Push plus a server scheduler remains the current reminder design. Serverless reminders
would also require persistent shared storage beyond the current local SQLite implementation.

## Recent maintenance

- [x] Group occasional actions in an accessible header menu, show disabled-state explanations and retain compact everyday controls.

- [x] Retry within 30 minutes for previously known upcoming bins that disappear or lose their date; retain known keys across reloads per account/query scope. Ignore never-dated/historical services and wait for the next night when an old known date remains. Retain cached fallback and automatic-error recovery.
- [x] Reveal results after manual fetches with minimal scrolling and balance results controls on narrow screens while preserving accessible order selection.
- [x] Randomize each overnight refresh across 00:01–00:15 at second resolution, keep the chosen time stable and display only minutes; cover timer overflow, resuming and local-calendar boundaries.

- [x] Configure weekly Dependabot version updates for Python/npm/Actions/Docker and document security-alert activation and review requirements.
- [x] Verify dependency graph and enabled Dependabot alerts; zero open alerts at the 2026-11-07 check.

- [x] Handle Dependabot-only configuration through lightweight YAML/documentation CI without UI/browser/visual tests; mixed changes remain conservative.

- [x] Skip UI/browser/visual CI for narrowly identified logging, metrics and Python-test maintenance, retaining all server gates and conservative full checks for API/HTTP and mixed changes.

- [x] Group language/theme controls and preserve primary-first login action rows, including compact login, long translations and intermediate header widths.

- [x] Center wrapped collection pills and cover the 600/601 px layout boundary with lightweight functional checks.
- [x] Clarify existing upstream credentials and data minimisation/storage in the UI in all nine languages.
- [x] Collect public GHCR/release downloads daily and show totals, rolling 30-day counts and main-branch CI status in README without starting daily full CI runs.
- [x] Expose build time and source revision across release artifacts and unbuilt Git checkouts.
- [x] Distinguish an unspecified embed bin selection from an explicitly empty selection.

## Optional follow-up

- [x] Add Playwright WebKit as another functional compatibility signal; real Safari/device integration remains a manual check.
- [x] Reject unknown scan paths and Chrome's `/.well-known/appspecific/com.chrome.devtools.json` in proxy examples before Python. Direct Python access still returns/logs 404; no endpoint is needed.

## Working rules

[AGENTS.md](AGENTS.md) remains the canonical engineering guidance.
[TESTING.md](TESTING.md) records validation commands and CI selection.
Keep completed gates green; do not claim GitHub verification based only on local results.
Maintenance and documentation changes do not automatically create a release or change VERSION.
