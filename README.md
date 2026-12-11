# sensable.fyi

The public homepage for [Sensable](https://github.com/sjlxndr/sensable), served at
https://sensable.fyi.

One static page with no build step: `index.html`, plus the app's icons copied from Sensable's
`web/public/`. The text is drawn from Sensable's README and CHANGELOG; when a feature there
changes, change it here too.

## Preview

Open `index.html` in a browser.

## Deployment

GitHub Pages serves `main` from the repository root; `CNAME` names the domain. DNS for
`sensable.fyi`, set at the registrar:

| Name | Type | Value |
|---|---|---|
| `sensable.fyi` | `A` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| `sensable.fyi` | `AAAA` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| `www.sensable.fyi` | `CNAME` | `sjlxndr.github.io` |

Turn on **Enforce HTTPS** under Settings → Pages once GitHub has issued the certificate.
