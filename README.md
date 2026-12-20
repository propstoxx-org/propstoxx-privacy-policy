# PropStoxx privacy policy

The privacy policy of the PropStoxx builder dashboard, PROPSTOXX ADVISORS LLP:
[privacy-policy.md](privacy-policy.md).

It covers Google Ads and Meta (Facebook and Instagram) lead ads, as required by the Google
OAuth consent screen and Meta App Review. The section "Deleting your data" is Meta's data
deletion instructions.

## Publishing it

The page must be public, and for Google's OAuth verification it should be on a domain
PropStoxx owns (added under Authorized domains and verified in Google Search Console).

- **GitHub Pages:** make this repository public, then Settings → Pages → Deploy from a branch →
  `main`, folder `/`. The policy is served at
  `https://<account>.github.io/<repository>/privacy-policy.html`. To serve it on a PropStoxx
  address such as `privacy.propstoxx.com`, add it under Custom domain and create the CNAME
  record GitHub shows.
- **Google Cloud:** an HTML copy for Firebase Hosting is in the `propstoxx-site` folder
  (`public/privacy.html`). Keep both copies the same when the policy changes.

Use the published address as:

- Google Cloud → Google Auth Platform → Branding → Privacy policy link
- Meta app → App settings → Basic → Privacy policy URL, and the same address with
  `#data-deletion` as the User data deletion instructions URL

## Changing the policy

Update the text and the effective date at the top, publish, and tell builders about
important changes (the policy promises this).
