# Release order

This file is not part of the site: `mkdocs.yml` has no `docs_dir`, so only the `docs/` folder is published.

**This branch goes live only after package 5.0.3 is on nuget.org.** Until then 5.0.2 is the newest package, its
package page still tells readers a container image exists, and the sentences below are not true.

## The one check to make first

Open the package page of `sankshep` on nuget.org. It must show version **5.0.3** as the latest version. If it
shows 5.0.2, do not publish this branch.

## Sentences that are false while 5.0.2 is the newest package

- `docs/changelog.md:3`: "The current release is **5.0.3**."
- `docs/changelog.md:11-15`: the whole `## 5.0.3` section, dated 2027-01-01.
- `docs/changelog.md:24`: in the 5.0.2 entry, "From 5.0.3 no container image is published."
- `docs/changelog.md:301`: "of that chart, which is no longer published".
- `docs/deployment.md:8-9`: "From version 5.0.3 the container image is no longer published."
- `docs/upgrading-2.0.md:64-65`: "the Kubernetes chart, which is no longer part of what is published".

## When it goes live

Set the date on `docs/changelog.md:13` to the day the 5.0.3 tag was made.
