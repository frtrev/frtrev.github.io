# NeoTheOne public documents

Static GitHub Pages site for public product, support, privacy, safety, and
technical documentation.

## Stable store and support URLs

Industrial Alarm Messenger documentation covers both Android and approved iOS deployments.

- Industrial Alarm Messenger privacy:
  `https://frtrev.github.io/apps/industrial-alarm-messenger/privacy/`
- Industrial Alarm Messenger support:
  `https://frtrev.github.io/apps/industrial-alarm-messenger/support/`
- Arthropod Invasion privacy:
  `https://frtrev.github.io/apps/arthropod-invasion/privacy/`
- Brick Breaker privacy:
  `https://frtrev.github.io/apps/brick-breaker/privacy/`
- NeoTheOne copyright:
  `https://frtrev.github.io/copyright/`

The legacy Arthropod Invasion Markdown policy remains at
`/privacy/privacy-policy.md` for backward compatibility.

## LandO

- Product: `https://frtrev.github.io/apps/lando/`
- Privacy (Play Console and App Store): `https://frtrev.github.io/apps/lando/privacy/`
- Support: `https://frtrev.github.io/apps/lando/support/`
- Account and local-data deletion help: `https://frtrev.github.io/apps/lando/support/#delete-data`
- Planning limitations: `https://frtrev.github.io/apps/lando/safety/`

These are static pages with no embedded forms, analytics or remote fonts. The
screenshots use a synthetic example property, not user data. No store badge or
live download claim is shown until the corresponding Play or App Store listing is available.

The LandO pages describe the current account-first flow: choose Free, Monthly or
Annual, create an account/sign in, confirm the selection, and open the map.
Free includes one property, two areas, two saved measurements and an unlimited
temporary ruler. Permanent first-property unlocks and additional property slots
exclude AI. Subscriptions include unlimited mapping and 5,000 monthly AI units,
without rollover. Purchases remain no-charge simulations with unset prices;
store billing is not active. Permanent rights survive subscription expiry.

Managed AI defaults to OpenAI, with Gemini available in the comparison build
without hosted web search. Each provider has separate account consent. There is
no personal-key setup, standalone AI-pack offer or on-device model flow.
Properties and conversations remain account-specific and local; restore access
and restore geometry from a backup are separate operations. Account deletion
currently uses support email at `/apps/lando/support/#delete-account`.

The screenshot gallery is refreshed from native synthetic-data captures dated
November 30, 2026, including mapping, saved layers, ruler, sign-in, dark mode,
plan selection, account creation and the account dashboard. Originals are in
`assets/lando/screenshots/`, grouped by device. Keep map attribution visible.
The public policy documents backend account records and local-data handling; review it alongside the bundled English app policy when data practices change. Older adapter setup
instructions have been removed from current product and support pages.

The policy describes the current FormSubmit reporting integration.
The owner approved a Google Form replacement, but its responder URL is still
needed. Update both the bundled app policy and this public policy when that
integration changes. Website email support does not replace in-app AI reporting.

Publishing: commit and push the reviewed site changes through the existing
GitHub Pages workflow, then confirm each public URL loads without a login before
using it in Play Console. Local files alone do not establish that hosting is live.

## LandO Password AutoFill

`/.well-known/apple-app-site-association` associates this domain with the
iOS app `C2M32YF6V7.app.neotheone.lando` for shared web credentials.
`_config.yml` includes the hidden directory in GitHub Pages output.

The app must include `webcredentials:frtrev.github.io` in its signed Associated
Domains entitlement. Enable Associated Domains for the app identifier in Apple
Developer and regenerate provisioning profiles if signing requires it. Install
a newly signed build after the file is live; Apple may cache association files.
Set the website on the saved LandO login in 1Password to
`https://frtrev.github.io`. This association does not enable universal links
or change authentication.

## December 2, 2026 update

LandO is now described as LandO Property Planner. Current product and support
copy covers Google/Apple/email sign-in, explicit provider linking, timestamped
credit activity and temporary usage-based cost diagnostics. The public privacy
page includes social sign-in and backend account disclosures.
Native map captures dated November 30 remain accurate; sign-in illustrations
are identified separately where refreshed. Google OAuth branding is configured
in Google Cloud, not controlled by this website. App store billing remains
simulated; these pages do not announce a commercial subscription launch.

## December 17, 2026 privacy update

LandO privacy now separates Firebase identity and backend account, entitlement,
consent and usage records from local property geometry and chat archives. It
also covers conditional Apple subscription verification, temporary response-cache
retention, native property geocoding and support-based account deletion. This
update does not announce that store billing is live.

## Sheet Music Rookie 1.0.5

The product overview links to the approved App Store listing and describes
on-device score/PDF scanning, lyric import, Karaoke Mode, saved MP3/WAV
recordings, countdowns and optional Test accompaniment. Support and privacy
pages describe the current recording and sharing behavior.

`assets/sheet-music-rookie/105-*.png` contains the updated promotional header
and five native iPhone simulator captures of the 1.0.5 app: home, score editor,
Karaoke Mode options, scan-source options and recording settings. The score is
an original C-major exercise, not user data. Earlier chord, volume and saved-score
captures remain in the gallery and are labeled as the earlier interface.

Verified with the app repository's local link checker (321 internal links,
no missing targets or fragments), desktop rendering and a 390px mobile viewport.
