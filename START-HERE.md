# Portfolio integration

Extract the ZIP and open index.html to preview the saved Foster-Portfolio-v3 homepage with Summit first. Its previous photos and project links reference the existing website. The Summit project itself runs offline.

## Add to FosterCashe/FosterCashe.github.io

1. Create a branch from the currently published source. Put the summit folder in the same directory as the live portfolio index.html. Keep the four files together. The archive itself is not the website.
2. Compare the included homepage with the current one. If they differ, keep the live version and insert the markup from integration/card.html first inside the Projects grid. It uses the saved v3 card and filter conventions. Adjust the count and filter IDs if necessary. Otherwise use the supplied index.html. Preserve all other pages, assets and repository settings.
3. Review the diff. Test the project filter, the Summit card, Dashboard, How it was built, report and ZIP download. Merge when ready. Check the public site in a signed-out browser after deployment.
4. Expected project address after publication is https://fostercashe.github.io/summit/case-study.html

Only the homepage changes and summit folder need publishing. The source archive inside summit contains a README and the complete rebuildable project. Extract that separately for a standalone code repository if desired.
