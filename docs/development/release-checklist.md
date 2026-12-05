# Release Checklist

Use this checklist before creating a release tag.

> **There is no automated release or zip build in this repository.** No pipeline
> job builds `dist/uplinkportal.zip`, creates a release, or runs on tags. CI is the
> GitLab pipeline (see [CI Notes](ci.md)); the release steps in section 4 are
> manual. Do not look for a `release-plugin.yml` workflow: it does not exist.

## 1. Pre-Release

1. Confirm target scope is complete and merged to `main`.
2. Update `CHANGELOG.md` using `changelog-workflow.md`.
3. Verify docs updates for any user-visible behavior changes.
4. Confirm no blocked security items are unintentionally shipped.
5. Confirm the version matches in all three places:
   - `Version:` in the `uplinkportal.php` plugin header
   - `Stable tag:` in `readme.txt`
   - the new version heading in `CHANGELOG.md`

## 2. Local Validation

Run `composer install` first if `vendor/` is absent.

1. Run `composer lint` (PHPCS + cspell + UI placeholder scan).
2. Run `composer test` (PHPUnit).
3. Run `./infrastructure/scripts/repo-hygiene-scan.sh`. The GitLab pipeline does
   not run it, so this local run is the only check.
4. Run `cd infrastructure/worker && npm run typecheck`. The pipeline does not run
   it either.
5. Run `npm ci && npm run build` and confirm it finishes. This writes the minified
   JS and `asset-manifest.json` to `assets/js/dist/` (see `build.mjs`).
6. Confirm `readme.txt` and `docs/reference/wordpress-readme.txt` are identical and
   current. Both are committed files; nothing generates one from the other, so
   edit both by hand.

## 3. CI Checks

CI is defined in `.gitlab-ci.yml`, which extends the shared template
`templates/wordpress-plugin.gitlab-ci.yml` in `uplinksync/infra/ci-templates`.

1. Open the GitLab pipeline for the release commit on `main` and confirm every
   job in these stages is green:
   - `validate`: `php_lint`, `phpcs`, `phpunit`
   - `security`: `gitleaks_secret_scan`, `license_scan_composer`, `license_scan_npm`
   - `build`: `asset_build` (`npm ci` and `npm run build`)
2. The `review` stage (`review_deploy`, `review_stop`) and the `notify` stage
   (`notify_paperclip_on_failure`) run on merge requests and failures only. They
   are not release gates.
3. `owner_review_gate` (stage `owner-approval`) runs on merge request pipelines
   only. Confirm it passed on the MRs that make up the release.
4. Confirm no pending migration steps are missed for:
   - `infrastructure/wordpress/migrations/`
   - `infrastructure/supabase/migrations/`

## 4. Tag and Publish (manual)

1. Create the semantic version tag (`vX.Y.Z`) on the release commit on `main`.
   Tagging does not start a pipeline: the shared template only runs pipelines for
   merge requests and branches.
2. Build the plugin zip by hand from a clean checkout of the tag. Include only what
   the plugin needs at runtime, and keep the folder name `uplinkportal/` inside
   the zip. Leave out `.git*`, `.gitlab/`, `.github/`, `tests/`, `infrastructure/`,
   `docs/`, `node_modules/`, `vendor/` dev packages and `.env*`.
3. Sanity-check the zip contents:
   - `uplinkportal.php`
   - `assets/` (including `assets/js/dist/`)
   - `includes/`
   - `src/`
   - `readme.txt`
   - no `.env*` files or other secrets
4. Publish the zip by hand (for example a GitLab release or the WordPress.org
   flow). No job does this.

`.gitlab/ci/release.yml` defines `public_release_*` jobs, but `.gitlab-ci.yml` does
not include it and the scripts it calls (`scripts/publish.sh`, `policy/`) are not
in this repo. Treat it as inactive until someone wires it in.
`.github/workflows/deploy-wordpress.yml` is a deploy template for a live WordPress
host. It does not build or release the plugin.

## 5. Post-Release

1. Record release date/version in project tracking.
2. Open follow-up tasks for deferred items.
3. Start next `Unreleased` changelog section.
