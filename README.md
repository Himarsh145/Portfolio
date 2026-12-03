# Himarsh Pandya — Portfolio
Static HTML5/CSS3/JavaScript. No dependencies, build process, API keys or backend.

## Preview
Open index.html or run `python -m http.server 8000` in this directory, then open http://localhost:8000.

## Profile photo
The supplied banner is stored as `assets/profile-banner.webp`. The homepage uses the separately supplied square professional portrait at `assets/profile.webp`, resized for web performance without cropping or facial retouching.

## Publish on GitHub Pages
1. Create a public repository named `Himarsh145.github.io` in your GitHub account.
2. Upload the contents of this directory (not the enclosing directory), including `.nojekyll`.
3. In Settings → Pages, choose Deploy from a branch, main, / (root), Save.
4. After the deployment succeeds, visit https://himarsh145.github.io/.
5. In Google Search Console add the URL-prefix property https://himarsh145.github.io/ and complete verification using the supplied method. Submit sitemap.xml.
6. Check the published site with Lighthouse and the Search Console URL inspection tool.

## Maintenance
Edit HTML directly; all important content is visible without JS. Update sitemap.xml for new project pages. If the domain changes, update all canonical URLs, Open Graph URLs, JSON-LD, robots.txt and sitemap.xml. Review project claims, internship details and client count before publishing. No original résumé or certificates were provided; the printable résumé page uses the supplied profile facts and omits unconfirmed dates or qualifications. The two additional projects have no supplied public repository. The exam chatbot technology stack needs confirmation. Social preview is a local 1200×630 PNG. The job title is a target role; the About text identifies you as an aspiring engineer and student.

## V2 improvements
Premium responsive layout, exact supplied portrait, local conceptual project diagrams (not actual app screenshots), filterable project cards, persistent theme preference, mobile navigation, company section, experience timeline, copy-email action, and a printable résumé page based on the supplied details. No third-party runtime dependencies. Résumé dates, internship responsibilities, and implementation details not supplied should be added after verification. Use the résumé page's Print / save as PDF button to export it. The site is designed for the GitHub Pages user-domain root, not a project subdirectory. The contact action opens the visitor's email client; it does not use a server or silently submit a form.

## Local quality checks
All 10 pages passed local HTML structure, metadata, JSON-LD, sitemap and internal file/anchor checks. Chromium rendering was checked at 320, 390, 768 and 1440 px using embedded local assets because browser navigation is restricted in the test environment. Project filters, theme switching, mobile menu, no-JS content and print styles were exercised. Live hosting, external link availability, clipboard behavior, theme persistence across real navigations, Lighthouse scores and Google indexing remain to be verified after deployment.
