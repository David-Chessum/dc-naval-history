Batch 162 - 30 November 2026
Baseline: successfully deployed Batch 161.

DEPLOYMENT
1. Back up matching deployed files.
2. Copy these five files to the website root, replacing matching canonical filenames. Retain all other files and assets. README and SHA256SUMS are reference files and need not be uploaded.
hungary-river-monitor-leitha-budapest.html
naval-bibliographies.html
post-war-articles.html
search-index-comprehensive-v132.js
search.html
3. Commit as Batch 162 and push. Wait for the hosting deployment to succeed.
4. Hard-refresh and confirm the Bibliographies header is clean; check the three new Chough articles, paired pagination, Leitha feature image, italics and footer links, and search.

CHANGES
- Naval Bibliographies: restored the HTML document declaration to remove the stray html text and blank line above the header. All 223 subjects, citations, filters and pagination preserved.
- Post-War Articles: added Above Water Torpedo Tubes (Spring 2026, pp16-18), The Washington Naval Conference, 1922 (Part 2) (Summer 2022, pp21-22), and Part 3 (Winter 2022, pp14-16), all by DJ Chessum in Chough. Added Last updated 30 November 2026 above the footer. All 6,291 existing records preserved; total 6,294.
- River Monitor Leitha, Budapest: applied the Yasakuni Shrine layout with the first photograph as the feature image, italicised Leitha, retained the report and references, added Site Map to the footer and Last updated 30 November 2026 above it.
- Refreshed comprehensive search index to v132 and updated search.html, preserving search and duplicate-result handling. Sitemap hierarchy and canonical URLs are unchanged, so no sitemap replacements are required.

VALIDATION
Document declarations and JavaScript syntax checked. Bibliographies source preserved except for its corrected declaration. Post-War Articles has 6,294 records. Leitha photograph retained. ZIP integrity and SHA-256 checksums verified. No deployment performed.
