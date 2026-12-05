# E-Bike Companion Website

Static website for E-Bike Companion, deployed from `main` to Cloudflare Pages.

## Pages
- `/` — homepage and genuine app screenshot gallery
- `/compatibility/` — compatibility status and verification criteria
- `/guides/` — setup and troubleshooting guides
- `/releases/` — official download and release information
- `/roadmap/` — public project roadmap
- `/contribute/` — safe contribution guidance
- `/privacy/` — privacy policy draft requiring release review
- `/support/` — help and troubleshooting
- `/404.html` — custom not-found page

## Cloudflare Pages settings
- Framework preset: **None**
- Build command: leave empty
- Build output directory: repository root
- Production branch: `main`

Connect this repository through Cloudflare Pages → Create application → Pages → Connect to Git. Commits to `main` should deploy automatically when Git integration is enabled.

## Custom domain
In the Pages project's **Custom domains**, add `ebike.magservers.org`. Follow the DNS instructions shown in the dashboard. Do not remove records for other services on `magservers.org`.

## Current app release

Version **1.0.0+60** is in Google Play closed testing, as confirmed by the app owner. More testers are needed before public production rollout. The public site sends applicants to the private tester intake and does not expose the closed-test opt-in link. Fiido M1 Pro 2025/26 is the only physically verified control profile; Fiido C11 Pro is telemetry-only, and other models remain experimental/read-only unless individually validated.

## Closed-testing website and privacy review
- [x] Update homepage, release page, roadmap and tester information for version 1.0.0.
- [ ] Add the public Google Play listing URL after production release; keep the closed-test opt-in link private.
- [ ] Review the privacy policy against the exact 1.0.0 build, SDKs, permissions, network behaviour, monitoring and report retention; the current page calls for owner review.
- [ ] Confirm the privacy page is linked from the live app and Play Console.
- [ ] Test each public route, responsive layout, keyboard navigation, contrast and accessibility.
- [ ] Publish the minimum Android version and supported Android versions after checking the release manifest.
- [ ] Configure the private tester intake by adding the `GITHUB_TESTER_TOKEN` secret in Cloudflare Pages, then test that applications appear only as issues in the private app repository. See `automation/PRIVATE_GITHUB_TESTER_SETUP.md`.
- [ ] Configure and test the account-free public report endpoint: add a fine-grained `COMMUNITY_GITHUB_TOKEN` Cloudflare Pages secret restricted to `mgaither98-boop/E-BikeCompanion-Community` with Issues: Read and write. The endpoint creates public issues from `/support/`; never expose the token in browser code. Text-only reports are supported by this endpoint; secure diagnostic ZIP upload needs a separately configured private object-storage flow.
- [ ] Add and test a monitored support/privacy email or another real contact route.
- [ ] Verify the privacy policy against the exact release APK, all SDKs, permissions and network behaviour; get appropriate legal review.
- [ ] Update the policy effective date after review and remove all draft/publisher checklist notices only after the checklist is completed.
- [ ] Link the privacy page from inside the app and in Google Play Console.
- [ ] Confirm compatibility claims against reproducible evidence. Do not mark a bike or capability verified based only on screenshots.
- [ ] Add actual release notes and known issues for each published version.
- [ ] Test every route and screenshot on mobile and desktop; validate links, keyboard focus, contrast and accessibility.
- [ ] Verify the custom domain, HTTPS and Cloudflare Pages production deployment.

## Important limitations
This site intentionally does not claim that the app is available in Google Play until the official listing is provided. The tester form uses a server-side Cloudflare Pages Function and requires the `GITHUB_TESTER_TOKEN` secret before it can accept applications. The account-free public bug/compatibility intake is implemented as `functions/api/community-reports.js` and requires the `COMMUNITY_GITHUB_TOKEN` Cloudflare Pages secret before it can create issues. Until the secret is configured and the deployed form is tested, use the email fallback. The public website contribution form accepts text summaries only. The Android app has a separate optional First Ride report upload that requires explicit consent and Turnstile verification and stores accepted packages for private project review; this does not make website form attachments available. Do not present the compatibility directory as a verified compatibility database until entries have been reviewed and documented.

## Design
The site uses the app's graphite, evergreen, Vela Mint and electric-blue palette, official launcher icon and genuine app screenshots. It is a static site with responsive layouts and reduced-motion support.

The privacy page was updated on 1 December 2026 to describe the v0.9.8+59 First Ride upload flow. It remains subject to owner review against the deployed endpoint, exact release build, retention practices, service-provider settings and applicable law before Play submission; it is not legal advice.


## User guide
The user guide lives under `/guides/` and uses the existing static HTML/CSS and Cloudflare Pages deployment. The landing page includes client-side search over published guide titles and summaries; search queries stay in the browser. When adding a guide, use the existing site header/footer, accessible headings, responsive styles, descriptive metadata, and links back to the guide index. Keep claims aligned with the released app and clearly distinguish verified capabilities from experimental or controller-dependent behaviour. Test all guide routes and search at mobile and desktop sizes before merging.
