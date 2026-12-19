# Authentik frontend compatibility

Last reviewed: **19 December 2026**

Target release: **authentik 2026.11.1** (tag `version/2026.11.1`). This review compared the 2026.11.1 frontend source, templates and documentation with 2026.8.2, the release covered by the previous review.

Layout findings were checked by rendering authentik 2026.11.1's own flow layout stylesheets (`web/src/styles/if/flow/*.css`, `FlowExecutor.css` and PatternFly's login styles) with the Cavanagh CSS in headless Chromium, using a shadow-DOM model of the flow executor, at 1440×900, 1180×820 (iPad 11-inch landscape), 1160×800, 1133×744 (iPad mini landscape) and 375×667 (iPhone SE). That harness is not a full authentik instance. Confirm the checklist below on a real 2026.11.1 server.

## Summary of changes in package revision 3.10

| Area | 2026.11.1 finding | Change |
| --- | --- | --- |
| Palette | 2026.11 documents semantic `--ak-*` tokens as the stable theming API. PatternFly variables are now generated from them. | The Cavanagh palette is now also set on the semantic tokens. PatternFly and older authentik variables remain as fallbacks. |
| iPad mini landscape | The correction had not applied since 2026.8 (see below), and the 2026.11 panel is wider. | The rule now targets the exposed `login` part and follows the panel width. |
| Phone breakpoint | The phone layout breakpoint moved from 35rem to 36.25rem. | Theme phone rules now use `36.25rem`. |
| Footer branding | `ak-brand-links` is unchanged. | No change needed. |
| Passkey and social sources | The markup is unchanged. | No change needed. |
| Source icons | Dark mode no longer inverts source icons. | README note added; no CSS change. |
| Flow background | Themed flow backgrounds now resolve for dark mode. | README install note updated. |
| Package archive | The committed `cavanagh-authentik-theme.zip` was truncated and could not be opened. | Rebuilt from the repository contents. |

## Compatibility findings

### Semantic colour tokens

authentik 2026.11 adds the `@goauthentik/theme` design-system package and adopts its tokens in the interface styles. The 2026.11 *Custom CSS* and *Design Language* documentation describe the semantic `--ak-*` tokens as the stable theming API and say that `--pf-*`, `--ak-c-*` and `--_*` names are implementation details that may change.

In the 2026.11.1 build, the generated stylesheet (`web/src/styles/global/theme/generated/theme.css`) defines the tokens as `--ak-global--color--*` (for example `--ak-global--color--primary`, `--ak-global--color--surface` and `--ak-global--color--ink`). It bridges them into PatternFly, for example `--pf-global--primary-color--100: var(--ak-global--color--primary)`. The documentation uses shorter names such as `--ak-color-primary`, but no stylesheet in the 2026.11.1 source defines or reads those names.

The theme therefore sets both:

- the `--ak-global--color--*` tokens that 2026.11.1 actually uses, so PatternFly-backed buttons, links, highlights and surfaces follow the Cavanagh palette consistently; and
- the documented `--ak-color-*` names, for forward compatibility once the interface reads them.

The previous PatternFly 4/5 overrides and the older `--ak-global--primary--*`, `--ak-global--BackgroundColor--100` and `--ak-global--Color--100` variables are retained as fallbacks for older installations. 2026.11.1 no longer reads the older `--ak-global--*` names. `--ak-accent` is still used by authentik's sidebar, tabs and bookmarks, so it is retained.

The brand Custom CSS is unlayered and authentik's own tokens are declared inside the `theme` cascade layer. The Cavanagh values therefore take precedence in both light and dark themes, including over authentik's dark-theme token overrides.

### Responsive content layout (iPad mini landscape)

authentik 2026.8 introduced a `<div class="pf-c-login" part="login">` wrapper inside the flow executor's shadow root. Since then, that wrapper has been the layout grid, while the `ak-flow-executor` host is a single-child flex container. The previous correction applied `display: grid` and grid templates to the `ak-flow-executor[data-layout^="content"]` host. From 2026.8 onwards this:

- placed the whole login wrapper into the first, narrow grid cell (about 560 px wide at 1133 px), instead of centring the form; and
- had no effect on the real grid, so `::part(main)` and `::part(footer)` placement was ignored.

The 11 September 2026 review missed this structural change, although it was already present in 2026.8.2.

In 2026.11 the login panel width (`--ak-c-login--MaxWidth`) grew from 35rem to 36.25rem (580 px). The content layout still starts at 70rem, with a height threshold of more than 27.5rem (previously 17.5rem). Two 580 px columns therefore overflow every viewport between 1120 px and 1160 px. Without a correction, the form on an iPad mini in landscape (1133 px) extends past the right edge.

The correction now:

- targets `ak-flow-executor[data-layout^="content"]::part(login)` (the host still reflects `data-layout`);
- sizes the single centred column from `--ak-c-login--MaxWidth`, falling back to 36.25rem; and
- uses a `min-height: 27.5rem` condition that matches authentik's content-layout threshold.

The rule still applies only between 70rem and 73.5rem (1120–1176 px). In the harness, the iPad mini landscape layout is centred with no horizontal overflow. At 1180 px and 1440 px the two-column layout matches upstream for both `content_left` and `content_right`.

The `--ak-c-login__*` spacing variables used by this rule and by the compact-phone rule still exist in 2026.11.1. They remain component-local implementation details.

### Phone layout

authentik 2026.11 moved its phone breakpoint from 35rem to 36.25rem. Below this width the card fills the viewport and the background is masked. The theme's narrow wordmark scale and compact-height phone rules now use `max-width: 36.25rem`, so they change at the same width as authentik's own layout.

### Flow executor parts

The flow executor still exposes `login`, `main`, `branding`, `content`, `footer` and `locale-select`, plus `challenge-source-icon` and the other `challenge-*` parts. The `branding` part still contains `img.branding-logo`, and authentik 2026.11 still limits that image's maximum width internally. The theme's whole-component wordmark scaling therefore remains necessary and behaves as it did on 2026.8.

authentik 2026.11 documents `ak-flow-executor::part(locale-select)` for hiding the language selector. This is the same selector as the optional rule in the theme.

### Flow footer branding

`ak-brand-links` is unchanged in 2026.11.1. It renders in the light DOM and still appends a generated **Powered by authentik** item with `data-kind="text"` as the last list item. The existing rule still hides only that item, so configured Brand footer links stay visible.

### Passkey and social-source placement

The Identification stage markup is unchanged:

- The passwordless action is still `a.pf-c-button[data-ouia-component-id="passwordless"]`.
- Sources still render in `fieldset[name="login-sources"]` as `.source-button` elements.
- `--ak-c-login-sources-padding-inline` is still defined.
- Stage elements still reflect the `theme` attribute that `:host([theme="dark"])` relies on.

The FIDO mark replacement and the CSS anchor-positioning enhancement therefore remain compatible.

### Source icons

authentik 2026.11 no longer applies `filter: invert(1)` to source icons in dark mode. The built-in source icons now have separate light and dark files, and the upgrade migrates them. The theme never depended on the inversion. Any custom Discord, Google or Plex icon that did depend on it needs `%(theme)s` light and dark variants.

### Flow backgrounds

The 2026.11 flow template emits a separate `:root[data-theme="dark"]` background URL whenever the flow background uses `%(theme)s`. The theme-aware `background-%(theme)s.webp` value therefore works for per-flow backgrounds such as the Braavos Passkey Flow. The explicit dark-background workaround is only needed on older releases.

### Other 2026.11 frontend changes reviewed

- Brand Custom CSS is still applied to the document and to each component's shadow root. It is now parsed once per page, which only affects performance.
- Changing the language now reloads the page. The theme is unaffected.
- The interfaces now use path-based routing, and the flow page template reads its configuration from `<meta>` and JSON script elements. The theme does not depend on either.
- The admin and user interfaces' primary actions remain PatternFly 4 `.pf-c-button.pf-m-primary` buttons. The `.pf-v5-*` selectors in the theme are inactive fallbacks.

## Upgrade test checklist

After each authentik major frontend update, verify:

- desktop `content_right` / `content_left` login layout;
- iPad mini landscape (single centred panel, no horizontal scrolling) and larger iPad landscape layouts;
- compact-height phone flow scrolling;
- light and dark Cavanagh wordmarks and backgrounds, including per-flow `%(theme)s` backgrounds;
- primary button, link, form-control, card and focus styling in both themes;
- FIDO passkey mark placement before the first social source;
- Discord, Google and Plex source alignment and icon colours in dark mode;
- configured Brand footer links, if any; and
- absence of the generated **Powered by authentik** text on the Cavanagh artwork.
