# bucketsave-site

Public marketing, privacy and support pages for the BucketSave iOS app, served by GitHub Pages.

This repo is deliberately separate from the app repo. App Review needs a privacy policy URL and a
support URL that stay reachable indefinitely, and those two facts shouldn't require publishing the
application source.

## Pages

| Path         | Purpose                                          | Used in App Store Connect as |
| ------------ | ------------------------------------------------ | ---------------------------- |
| `/`          | Landing page                                     | `marketingUrl` (optional)    |
| `/privacy/`  | Privacy policy                                   | `privacyPolicyUrl`           |
| `/support/`  | Support and FAQ                                  | `supportUrl`                 |

Each page is a directory containing `index.html`, so the trailing-slash URLs above work on any static
host without server rewrite rules. Do not rename these directories — the URLs are registered with
Apple, and a 404 on the privacy policy is grounds for removal after approval.

## Publishing

1. Create a public repo named `bucketsave-site` under the `lorikKastratii` account.
2. Push this directory to it.
3. Settings ▸ Pages ▸ Build and deployment ▸ Source: **Deploy from a branch**, branch `main`, folder
   `/ (root)`.

The site then serves at `https://lorikkastratii.github.io/bucketsave-site/`.

`.nojekyll` is present so GitHub serves the files as-is rather than running them through Jekyll.

## Keeping it accurate

The privacy policy describes real behaviour of the app and its API, not boilerplate. If any of the
following changes, the policy has to change with it — and it must keep matching the App Privacy
questionnaire answers in App Store Connect:

- adding an analytics, crash-reporting or advertising SDK (currently: none)
- collecting a new field on the user or item records
- adding a third-party processor beyond Railway
- changing how saved URLs are fetched for previews
