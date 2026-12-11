TAPER DESIGNER 1.0 PREVIEW — iPad web app

NO PAID API OR ACCOUNT REQUIRED BY THE APP
The app runs locally in the browser, with no external scripts or API calls. The included Ironstone example is based on V19. This is estimating software, not an approved shop drawing or order.

INSTALL ON IPAD
1. Unzip the package. The six app files (index.html, app.js, sw.js, manifest.webmanifest, icon-192.png, icon-512.png) must remain together.
2. Host those files on an HTTPS static site. One possible zero-cost option is GitHub Pages with a public repository: create a repository, upload the six files at the root, and under Settings > Pages choose Deploy from a branch, main, / (root). Use the published URL. The sample geometry and source code will be public on a public host; do not publish confidential project data. For private hosting, use an organization-approved HTTPS host if already available. The app stores user projects in the browser, not in the repository.
3. Open the published URL in Safari on iPad. Tap Share > Add to Home Screen. Enable Open as Web App if offered, then Add.
4. Open it online once, then test Airplane Mode. Offline caching is implemented but actual iPad installation and offline behavior have not been verified. Always export backups; browser data can be cleared or evicted.

CHATGPT WORKFLOW
Projects > Export to ChatGPT / backup downloads a JSON project. Upload that JSON here in ChatGPT (and upload the original architectural PDF separately when needed). Ask for changes and request the complete revised JSON file. Projects > Import revision / backup creates a new copy, preserving your original. The PDF attachment control records the filename only; it does not extract or store PDF content. For future application-level changes, share the source ZIP with ChatGPT and replace the hosted files with the revised version, retaining the same site origin. Back up projects first. Updates must change the service worker cache version as appropriate.

PDF EXPORT
Use Print / PDF from the desired view and the iPad print/share workflow to create a PDF. This is a printable preview, not a verified scaled shop drawing.

LIMITS
Roof geometry is represented by non-overlapping rectangles; crickets are symmetric triangular or half-triangular shapes facing up. New jobs can be entered manually or supplied via ChatGPT-generated JSON. Automatic PDF parsing, arbitrary rotated crickets, drainage zones, equipment opening deductions, scaled PDF shop drawings, and manufacturer-certified cut optimization are not implemented. Equipment and drain positions for Ironstone are approximate. Gross takeoff uses bounding-box offcut reuse and a minimum waste allowance; verify against supplier design. No automatic application code patch import; updates use the hosting workflow. No actual iPad Safari testing performed.
