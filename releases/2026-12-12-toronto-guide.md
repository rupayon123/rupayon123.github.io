# GTA Free STEM · Toronto guide

This release adds a Toronto streetcar scene, eight illustrated topics and filters for families who want to browse activities for more than one age.

[Website source](https://github.com/rupayon123/gta-free-stem-opportunities/commit/2973b05fb2609b80cb36dd99e971dcceb55c040f) · [Previous website source](https://github.com/rupayon123/gta-free-stem-opportunities/commit/3ef38fc7ad965f0b61516de019dc5a8c365972d1)

## Verify the rollout

1. Check [the Cloudflare release record](https://gta-free-stem.pages.dev/hosting-release.json). The expected source commit for this release is `2973b05fb2609b80cb36dd99e971dcceb55c040f`. A later catalogue update will advance this value.
2. Check [the Home illustration](https://gta-free-stem.pages.dev/artwork/v4/raccoon-city.svg). The raccoon holds a folded map in both paws. The SHA-256 for this version is `f4231f63cd05cee37ec64396a4dc2dd62025f175591348878946ed1a35067388`.
3. Open [Home](https://gta-free-stem.pages.dev/) in a fresh browser. Check the eight topics, the animated logo and the city and age fields. Choose Toronto and age 10, open the results and switch from Map to List.
4. In Filters, add age 4. Compare “All selected ages” with “At least one age”. The first count should be no larger than the second. Save the filter, return Home and reopen it. Check both ages, the city and the matching rule. The saved filter belongs to that browser.

5. For a concrete age check, look up “Winter Wonderland Scavenger Hunt” at Parliament Street. The library specifies ages 4–12. While the event is available, age 3 should exclude it and age 4 should include it. Check both the event panel and the linked programme page.

### Family filter follow-up

The [first rollout](https://github.com/rupayon123/rupayon123.github.io/actions/runs/48937856731) introduced the new Home page. The [family filter release](https://github.com/rupayon123/rupayon123.github.io/actions/runs/48938408939) uses explicit ranges from the original descriptions before shortening them for Browse. The December 11 catalogue contained 39 affected sessions across eight titles. Search and filter controls become available once the browser has read the saved settings.

### Topic checks

Open each Home shortcut in a fresh browser. Science, Coding, Making and Library select a category. Art, Nature and Music search the catalogue, including activities that the provider classified under Library & Community. Teens opens the four High School pathways.

The Art shortcut should open [art results](https://gta-free-stem.pages.dev/opportunities/?q=art#discover). The December 11 catalogue had no entries under the standalone Arts & Media category. Check for a relevant activity and open the provider link. Counts change as events expire.

## Hosting

Use the existing static Pages deployment. The site needs no Pages Functions or new accounts. The local export fits within the free file and individual asset limits. For a visual regression, revert just the website change in the source repository, preserve subsequent catalogue updates and run the existing publication workflow again.
