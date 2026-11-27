# Cintecs site

The app's public pages, on GitHub Pages at https://nkontis046.github.io/cintecs-site/
(repository `nkontis046/cintecs-site`). Plain HTML and CSS, nothing to build.

| Page | English | Greek |
|---|---|---|
| Home (App Store Marketing URL) | `index.html` | `el/index.html` |
| Support (Support URL) | `privacy.html#support` | `el/privacy.html#support` |
| Privacy policy (Privacy Policy URL, and the app's Account > Privacy Policy) | `privacy.html#privacy` | `el/privacy.html#privacy` |

The screenshots in `assets/screens/` are the real app on the simulator with its demo data, the
same captures as the App Store frames (`marketing/app-store/raw/`).

## After the app is approved

Replace the "Coming soon to the App Store" pill in both `index.html` files with Apple's badge,
linking to `https://apps.apple.com/app/id6839691623`:

```html
<a class="badge" href="https://apps.apple.com/app/id6839691623"><img src="https://tools.applemarketingtools.com/api/badges/download-on-the-app-store/white/en-gb" alt="Download on the App Store" width="156" height="52"></a>
```

For the Greek page, use `/el-gr` at the end of the badge address and `alt="Λήψη από το App Store"`.

## Moving it to cintecs.com later

If Cintecs would rather have it at cintecs.com/app, copy this folder there (or point a domain at
GitHub Pages under the repository's Settings > Pages), then update `AppConfig.Contact.site` in the
app and the three URLs in App Store Connect.
