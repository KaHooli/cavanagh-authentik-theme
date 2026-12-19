# Cavanagh Family Authentik Theme

A light/dark theme package for a self-hosted authentik instance using the Cavanagh Family visual identity.

Package revision: **3.10 — authentik 2026.11.1 compatibility (19 December 2026)**

Target release: **authentik 2026.11.1**. This revision moves the palette onto
authentik's 2026.11 semantic colour tokens (keeping PatternFly fallbacks),
repairs the iPad mini landscape layout correction for the flow executor
structure introduced in 2026.8, aligns the phone breakpoint with 2026.11's
wider login panel, and rebuilds the package archive. See
[`COMPATIBILITY.md`](COMPATIBILITY.md) for the full frontend review.

Earlier revisions: 3.9 (14 August 2026) added the inline FIDO and social-source
marks; the 11 September 2026 hotfix for authentik 2026.8.2 hid the generated
**Powered by authentik** flow-footer item while preserving configured Brand
footer links.

## Preferred authentik assets

- `branding/cavanagh-logo-light.svg`
- `branding/cavanagh-logo-dark.svg`
- `branding/cavanagh-icon-light.svg`
- `branding/cavanagh-icon-dark.svg`
- `branding/favicon-light.svg`
- `branding/favicon-dark.svg`
- `branding/FIDO_Passkey_mark_A_black.svg`
- `branding/FIDO_Passkey_mark_A_reverse.svg`
- `branding/background-light.webp`
- `branding/background-dark.webp`

The SVG wordmarks use a responsive 7:1 `viewBox`; the icon and favicon SVGs use
a centred 1:1 `viewBox`. They have no fixed `width` or `height` attributes and
retain their proportions with `preserveAspectRatio`. PNG and ICO files remain
in the package as compatibility and operating-system fallbacks:

- `branding/cavanagh-logo-light.png`
- `branding/cavanagh-logo-dark.png`
- `branding/cavanagh-mark-transparent.png`
- `branding/cavanagh-mark-light.png`
- `branding/cavanagh-mark-dark.png`
- `branding/favicon-light.png`
- `branding/favicon-dark.png`
- `branding/favicon.ico`
- `branding/icon-16.png` through `icon-512.png`
- `css/cavanagh-authentik.css`

## Brand palette

- Cavanagh Red: `#8F171B`
- Deep Oxblood: `#4A0C10`
- Antique Gold: `#C69A45`
- Warm Ivory: `#F5EFE3`
- Charcoal: `#151515`
- Near Black: `#0C0C0D`

## Install in authentik

These steps reflect the authentik 2026.11 documentation.

Before upgrading an existing instance to 2026.11, confirm **System > Settings >
Base URL** is set: authentik 2026.11 no longer starts without it.

1. Sign in as an authentik administrator.
2. Open **Customization > Files**.
3. In **Customization > Files**, create or open the `cavanagh-authentik`
   directory, then upload the package contents (or the contents of
   `cavanagh-authentik-theme.zip`) so the paths begin with
   `cavanagh-authentik/`. Do not upload only the files inside `branding`, as
   that drops the required package prefix.
4. Open **System > Brands**, edit the Brand used by your family domain, and set:
   - **Title:** `Cavanagh Family`
   - **Logo:** `cavanagh-authentik/branding/cavanagh-logo-%(theme)s.svg`
   - **Favicon:** `cavanagh-authentik/branding/favicon-%(theme)s.svg`
   - **Default flow background:** `cavanagh-authentik/branding/background-%(theme)s.webp`
5. Paste the contents of `css/cavanagh-authentik.css` into **Custom CSS** for the Brand.
6. Save the Brand.
7. Confirm the Brand's **Default authentication flow** is set to the intended
   default flow. Leaving this field empty previously caused the site to enter
   the Braavos Passkey Flow directly.
8. Open **Flows and Stages > Flows**, edit the authentication flow, then choose
   an **Appearance > Layout** that places the form/content on the right so the
   lion artwork remains visible on the left. Clear a per-flow background to
   inherit the Brand default, or set:
   `cavanagh-authentik/branding/background-%(theme)s.webp`.

   authentik 2026.11 renders a theme-aware flow background for both themes
   (it emits a separate dark-theme background URL), so the Braavos Passkey Flow
   can also use the `%(theme)s` value. The explicit
   `cavanagh-authentik/branding/background-dark.webp` value previously used as
   a workaround is only needed on older releases.
9. Test both light and dark themes in a private/incognito browser window and on mobile.

## Theme-aware paths

authentik supports `%(theme)s` in current shared file-picker fields, including
Brand Logo, Brand Favicon, Brand Default flow background, Flow Background,
Application Icon and Source Icon. It resolves `automatic` to either `light` or
`dark` on the backend before generating the asset URL.

For an Application Icon or Source Icon, use:
`cavanagh-authentik/branding/cavanagh-icon-%(theme)s.svg`.

authentik 2026.11 no longer inverts source icons in dark mode. The built-in
Discord, Google and Plex icons now have light and dark variants and are
migrated automatically during the upgrade. Any custom source icon that relied
on the old inversion (for example a black logo) needs a light and a dark file
and a `%(theme)s` value.

## Image optimization

- SVG artwork has tightly bounded, responsive `viewBox` values.
- Fixed SVG dimensions are intentionally omitted.
- The wordmark uses the recommended approximate 7:1 ratio.
- Icons and favicons use a centred 1:1 ratio.
- Detailed 2560×1440 backgrounds remain WebP because they are raster artwork.
- The approved wording is **Family Single Sign-On**.
- The gold rule below **CAVANAGH** is half length, with its dot at the midpoint
  and the gold motto centred to the rule.

## Flow wordmark sizing

The supplied Custom CSS targets authentik's exposed `branding` part and retains
PatternFly fallbacks. authentik 2026.5 through 2026.11 apply an internal size
limit to the logo image, so the exposed branding component is scaled as a whole on desktop.
This makes the wordmark fill the available panel width while preserving the
SVG's 7:1 aspect ratio. A smaller scale is used on narrow screens, and the
spacing before the flow heading is reduced to keep the layout balanced.

## Responsive layout corrections

- The 1120–1176 px transition band uses a centred single-panel grid. authentik
  switches to its two-column content layout at 1120 px, but each 2026.11 panel
  is 580 px wide, so the form would otherwise run off the right edge of an iPad
  mini in landscape. The 1180 px iPad 11-inch and larger split layouts are
  unchanged. Since authentik 2026.8 this rule targets the exposed `login` part
  rather than the `ak-flow-executor` element.
- Phones up to 580 px wide (authentik 2026.11's phone breakpoint) and 704 px
  high use compact authentik spacing variables so the social sources, recovery link and footer remain reachable
  on devices such as the 375×667 iPhone SE. Form controls and tap targets keep
  their standard size.

## Passkey action

The passwordless action displays the official centred FIDO Alliance passkey
Mark A instead of the visible **Use a security key** label. Light mode uses the
official black SVG and dark mode uses the official reverse gold-and-white SVG.
Both files are included unmodified from the FIDO download package. The original
localized label remains in Authentik's document structure, so assistive
technology still announces the action correctly.

The passkey link is presented as an icon-only authentication option immediately
before the Discord, Google and Plex marks. Its former blue secondary-button box
is removed, while its 44 px clickable area and visible keyboard focus treatment
are retained. CSS anchor positioning associates the passkey link with the first
social-source button; this feature is Baseline 2026 in current browsers. On an
older browser, the safe fallback is a centred, unboxed passkey mark above the
social-source row.

Because authentik 2026.5 and later serve uploaded media through temporary signed URLs,
the same unmodified SVG bytes are embedded as base64 data URLs in the Custom
CSS. This keeps the icon reliable with local and S3 storage without creating a
modified or derivative mark. The standalone source SVGs remain in `branding/`
for provenance and verification.

The passkey icon is a trademark of FIDO Alliance, Inc. Its inclusion in this
package does not indicate endorsement, official status or any relationship with
FIDO Alliance, Inc. Use of the icon remains subject to the FIDO Passkey Icon
Usage Agreement and current FIDO Logo Usage Guidelines.

## Upgrade note

Custom CSS is an advanced authentik feature. The theme primarily relies on authentik's semantic `--ak-*` colour tokens and exposed parts, but a small number of PatternFly selectors and component-local variables are included for buttons/cards/inputs and targeted layout fixes. authentik 2026.11 documents the semantic tokens as its stable theming API and treats `--pf-*` and `--ak-c-*` names as implementation details. The CSS was rechecked against the authentik 2026.11.1 frontend source on 19 December 2026; see [`COMPATIBILITY.md`](COMPATIBILITY.md) for the findings and upgrade checklist. Continue reviewing the login flow and user library after major authentik upgrades.

## Suggested flow presentation

For the supplied 2560x1440 backgrounds, a right-aligned login/content layout works best. The right half intentionally has low visual detail for readability while the lion occupies the left side.

## Official documentation consulted

- https://version-2026-11.goauthentik.io/releases/2026.11/
- https://version-2026-11.goauthentik.io/customize/branding/
- https://version-2026-11.goauthentik.io/brands/custom-css/
- https://version-2026-11.goauthentik.io/brands/design-language/
- https://version-2026-11.goauthentik.io/customize/files/
- https://version-2026-11.goauthentik.io/customize/file-picker/
- https://version-2026-11.goauthentik.io/customize/interfaces/flow/
- https://github.com/goauthentik/authentik/tree/version/2026.11.1
