Batch 160 - 29 November 2026
Baseline: successfully deployed Batch 159.

DEPLOYMENT
1. Back up the matching deployed files and pull origin if needed.
2. Extract the ZIP separately. Copy the seven HTML/JavaScript/XML deployment files listed below to the website root, replacing matching canonical filenames. Retain all other files and assets, including robots.txt. README, Citation-Corrections and SHA256SUMS are reference files and need not be uploaded.
3. Commit as Batch 160, push origin and wait for GitHub Pages deployment to succeed.
4. Hard-refresh. Check footer Sitemap links, Book List corrections, the thesis title/link, Post-War Articles corrections and additions, filters, sorting, upper/lower pagination and search.

CHANGES
- Book List: corrected publishers for Behind the Japanese Mask (Hutchinson), Convoy Commodore (William Kimber) and My Naval Career 1880-1928 (Hutchinson & Co); set The Crisis of the Naval War to 1920; added the opening quote to 'Rosy' Wemyss; corrected Field Marshall to Field Marshal and set the author to Montgomer, BL exactly as requested.
- Book List: changed breadcrumb level separators to › and added Sitemap to the footer. All 1,607 books retained.
- Post-War Articles: removed one duplicate each for the Egan Lexington article, two Hill Arctic articles, Levy's Lost Leader, Rees's Beatty and the Big Cats, and Williams's Automatic Cannon. Exactly one copy of each remains (six duplicate rows removed).
- Post-War Articles: removed the trailing @ from the Midway article title and applied all 20 subsequent citation corrections to titles, authors, dates, volumes and page ranges. See Citation-Corrections-Batch-160.txt for the detailed before/after list.
- Post-War Articles: added the four supplied articles by Asada, Oh, Wheeler and Paxton. Wheeler page range left blank as supplied. Final table: 6,291 articles.
- Post-War Articles: added Sitemap to the footer; existing filtering, sorting and upper/lower pagination preserved.
- Academic Theses: corrected the English Channel thesis date range from 1870-1014 to 1870-1914, retained its hyperlink, and added Sitemap to the footer.
- Refreshed comprehensive search index to v130, retaining the existing search interface and duplicate-result handling. Revalidated sitemaps; their bytes are unchanged because no page URLs or hierarchy changed.

VALIDATION
All three data arrays parse; original records retained except six authorised duplicate removals; exactly one surviving copy verified for each deduplicated article. Post-War Articles has 6,291 records; Book List has 1,607. Embedded JavaScript syntax, unique IDs and paired pagination checked. Search rows rebuilt from current tables. Sitemap XML parsed and URLs validated. ZIP integrity, checksums and packaged bytes verified. Not deployed automatically.

DEPLOYMENT FILES
book-list.html
post-war-articles.html
academic-theses.html
search.html
search-index-comprehensive-v130.js
sitemap.html
sitemap.xml
