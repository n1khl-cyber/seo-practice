# Tech Insights — SEO practice website

This is an original educational demo website, not a client project. It contains four main pages and two guide articles, responsive CSS, unique page titles and descriptions, canonical URLs, a sitemap and robots.txt.

## 1. Create the repository
Create a public GitHub repository named `seo-practice` under the account `n1khl-cyber`. This website is already configured for:

https://n1khl-cyber.github.io/seo-practice/

Use that exact repository name so the sitemap and canonical URLs remain correct.

## 2. Publish on GitHub Pages
Upload the HTML files, style.css, sitemap.xml, robots.txt and .nojekyll to the root of the public repository. In Settings > Pages, choose Deploy from a branch, main, /(root), then Save. Open the published URL once the deployment finishes. See https://docs.github.com/en/pages/quickstart for guidance.

## 3. Connect Google Search Console
1. Go to https://search.google.com/search-console/ and add a URL-prefix property using your actual site URL.
2. Choose HTML tag verification, copy the provided meta tag, and paste it into index.html inside the head element at the verification comment. Commit the change and wait for GitHub Pages to redeploy.
3. Click Verify in Search Console. Leave the tag in place.
4. Submit the full published sitemap URL in Sitemaps. Use URL Inspection to request indexing for the homepage and articles.
5. Save screenshots of actual verification, sitemap status and inspection results. Search impressions and clicks may take time or stay at zero. Report only real results as the outcome of a demo project.

## 4. Practical SEO work
Use PageSpeed Insights to test the published homepage; then review its title, meta description, headings and links. Document genuine results and changes in your internship task sheet.

For a local preview, run `python3 -m http.server 8000` in this folder and open http://localhost:8000. A local preview cannot be verified in Search Console.

Note: GitHub project sites live in a subdirectory, so the sitemap and on-page metadata are the principal controls for this demo; the robots.txt file is included as a practice asset, but crawlers normally read robots.txt at the domain root.
