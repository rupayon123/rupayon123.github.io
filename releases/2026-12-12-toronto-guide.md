# GTA Free STEM · Toronto guide

This release adds a Toronto streetcar scene, eight illustrated topics and filters for families who want to browse activities for more than one age.

[Website source](https://github.com/rupayon123/gta-free-stem-opportunities/commit/173c43b949bb99eb831fa7d0b5e07a12cc411230) · [Previous website source](https://github.com/rupayon123/gta-free-stem-opportunities/commit/3ef38fc7ad965f0b61516de019dc5a8c365972d1)

## Verify the rollout

1. Check [the Cloudflare release record](https://gta-free-stem.pages.dev/hosting-release.json). The expected source commit for this release is `173c43b949bb99eb831fa7d0b5e07a12cc411230`. A later catalogue update will advance this value.
2. Check [the Home illustration](https://gta-free-stem.pages.dev/artwork/v4/raccoon-city.svg). The raccoon holds a folded map in both paws. The SHA-256 for this version is `f4231f63cd05cee37ec64396a4dc2dd62025f175591348878946ed1a35067388`.
3. Open [Home](https://gta-free-stem.pages.dev/) in a fresh browser. Check the eight topics, the animated logo and the city and age fields. Choose Toronto and age 10, open the results and switch from Map to List.
4. In Filters, add age 4. Compare “All selected ages” with “At least one age”. The first count should be no larger than the second. Save the filter, return Home and reopen it. Check both ages, the city and the matching rule. The saved filter belongs to that browser.

## Hosting

Use the existing static Pages deployment. The site needs no Pages Functions or new accounts. The local export fits within the free file and individual asset limits. For a visual regression, revert just the website change in the source repository, preserve subsequent catalogue updates and run the existing publication workflow again.
