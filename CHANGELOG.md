# Website changes

The website is distributed as source. A full Git commit SHA identifies each
revision; no packaged or SemVer-tagged releases are currently published.

## Unreleased

- Custom work: add an Enterprise section. Enterprise is custom work from busnes.app llc, on a dedicated server that we host or you host.
- Privacy policy: cover Enterprise hosting. Section 3 now explains separately what applies if you host the server and if busnes.app llc hosts it for your organization, and the other sections follow that split. The short summary at the top is gone, and audit logs can go to the organization’s own logging platform.
- Security summary: list Enterprise hosting among the services we run.
- Write the company name as busnes.app llc on every page.
- Privacy policy and security summary: KyIdentity no longer stores the IP address or browser of sessions and successful sign-ins (failed attempts keep a daily-rotating keyed hash), and KyPost's device approval page no longer shows the request's IP address.
- Name the company as busnes.app LLC in the privacy policy, About page and footers; Busnes.app is no longer a d/b/a. The privacy policy now points Krotri users to the separate Krotri Privacy Policy.
- Refresh the suite directory, product pages and installation guidance against default-branch source reviewed on 2026-11-17: Calendar tasks/bookings/resources, Drive Android and search, cross-app workflows, Identity replicas/HR, DNSSEC/IPv6 advertisements, and KyPulse certificate/email alerts.
- Add a task-based suite connections guide and a dated source-revision review to the manual directory. Keep 19 product snapshots intact; refresh and repin the KyPost book to use the current identity product name.
- Correct the security/privacy summaries for signed device requests, certificate rollover, proof-bound sign-on and QR pairing, meeting guests and colleague status. Add manual links throughout the site.

- Publish 20 public Ky app/client/installer mdBook manuals at `/manuals/`, with a searchable directory, pinned source catalog and offline checks for every book link. Keep internal KyDash documentation private.

- Link the AlternativeTo About listings from KyYard, KyCalendar, KyNotes, KyDNS,
  KyIdentity, KyDrive and KyPost product pages.

- Bring every page in line with the apps' default branches as of 2026-11-03:
  - KyAuth is on Google Play and the App Store, and its Android pushes are now end-to-end encrypted.
  - KyIdentity uses its own KyAuth relays by default, and KyPost's relays moved to `*.relay.kypost.busnes.app`.
  - KyPost has published Android releases, device approval and contact-sync consent; the iPhone tip jar was removed.
  - KyDrive Desktop is released, and KyCalendar invitations through KyPost now work.
  - KyMessages has calls on by default and an optional meeting-notes bot.
  - KyRecovery restores with each app's own command.
  - KyDNS lost its health-check UI and gained an MCP agent endpoint.
  - KyQuickStart publishes releases, and KyQuickStart AI supports Kubernetes clusters.
  - KyPulse is now spelled with a capital K.
  - The privacy policy names every AI agent integration.
- Add the KyDash gauge icon (`kydash-icon.svg`, `kydash-icon.png`, `icons/kydash.png`) to the
  icon family. KyDash is an internal tool, so no page shows it.
- Link the @busnesapp@mastodon.social account in every page footer, with
  `rel="me"` so Mastodon can verify the site.
- Point the Bluesky footer link at the new `@busnes.app` handle.
- Add public, dependency-free checks for root-page links and local assets,
  including a guard against misspelled suite repository links, and run them in CI.
- Document the website interface, verification command and source-version policy.

## 2026-10-25

- Publish the existing suite MIT license in this repository.
- Add local-preview and contribution guidance and a website-specific private
  vulnerability-reporting policy.
