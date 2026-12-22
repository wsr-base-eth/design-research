# wsr.cantarell Design Research

Static English information site for a proposed personal MCP connector. No connector code, API calls, JavaScript, build tools or dependencies are included.

## Local preview

Open index.html in a browser. Follow Privacy Policy and return via Overview. Both pages use relative links and share styles.css and favicon.svg. The empty .nojekyll file disables Jekyll processing.

## Browser checks

Chrome was tested under /design-research/ at 320, 375, 390, 430, 720, 721, 768, 1024, 1440 and 1920 CSS pixels. Check the header, SVG, heading wraps and footer after edits. Use Tab to review focus order and Enter on the skip link. Keep screenshots outside the published directory.

## Before publishing

- Confirm that the public contact address in both pages is correct before publishing.
- Keep the policy marked as a draft until the operator details, email handling, retention criteria and applicable Russian privacy obligations have been reviewed. Check hosting and mail provider roles, localization, transfers and notification requirements. Confirm the effective date when finalizing.
- Review [GitHub Pages logging](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) and the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Before enabling the connector

- Check the [Pinterest Developer Guidelines](https://policy.pinterest.com/en/developer-guidelines) and [Developer and API Terms](https://developers.pinterest.com/terms/), including the rules for intermediary tools. Obtain review and approval before use.
- Limit reads to the owner's boards, sections and Pins. Exclude secret boards. Verify OAuth, Windows credential storage, revocation and local cleanup before describing these as working features.
- Keep API content out of caches, logs, prompts and third-party services unless separately authorized by Pinterest. Do not use Pinterest materials to train or improve AI models. Never commit secrets.
- Update the notice before any change in processing.

## GitHub Pages

1. After approval to publish, place index.html, privacy.html, styles.css, favicon.svg, README.md and .nojekyll at the root of a GitHub repository on the main branch. Commit and push.
2. Open Settings → Pages → Build and deployment. Choose Deploy from a branch.
3. Select main and /(root), then Save. Future pushes to this source can update the public site.
4. Wait for the Pages deployment to complete. Use Visit site and test navigation, styles and favicon on desktop and mobile.
5. Check the direct policy URL in a private browser window before submitting it to Pinterest. For a standard project site the URL is https://OWNER.github.io/REPOSITORY/privacy.html with the actual owner and repository names.

[GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
