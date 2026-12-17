# ixi audio / 2026 redesign

Base: da9f143750bb2c2b40642461039c2265f6215091 (master, 15 Dec 2026).

## Design and maintenance
- Open index.html directly in a checkout or serve the files statically. HTML5, CSS Grid/Flexbox, native JavaScript; no build, dependencies or runtime fetch required.
- Shared assets: redesign.css and redesign.js. The optional tools/redesign-migration.js is a historical one-off migration helper; it is not used at runtime. The original body pages retain their URLs. Main section aliases currently contain the same content as their body pages; edit both if changing those sections.
- Original orange/white logo, blue texture and application screenshots are retained. The homepage signal and FishTank illustration are new decorative graphics, not actual screenshots. Noiser has a non-screenshot placeholder.
- 32 application cards, including original download-index entries and historical projects. File index exposes 388 existing archival files by filename; it does not duplicate downloads.
- Production master, CNAME and Pages settings untouched. No original file removed and no changes in content/download/ in the branch comparison.
- FormSubmit action, POST method, original field names, required comment and honeypot retained; no actual submission performed.

## Verification
- Checked the homepage, seven primary section pages, Slicer detail and 2001–2004 archive in the GitHub tree. The generated navigation, stylesheet, script and image paths exist. No layout tables or framesets in these pages. Original news contains both Dec 2026 updates.
- Anchor counts preserved in the 70 separately migrated historical documents checked during conversion. This checks counts, not content equivalence or destination availability.
- Found two legacy unresolved links in the sample: content/archive/2001_2004.html referenced ../download.html (restored an alias); content/links.html used www.iua.upf.es without a scheme (restored http://, external site not verified).
- Original auxiliary microsites, legacy navigation files, multimedia, surveys and CGI/PHP/Director files remain intact; Shockwave/Director plugins and server-side CGI/PHP do not work in modern browsers/GitHub Pages. Historical external URLs and large file downloads were not exhaustively tested.
- Branch preview may be served through https://raw.githack.com/ixiaudio/ixiaudio.github.io/redesign-2026/index.html (third-party public repository proxy, not a second GitHub Pages deployment). Access could not be verified using available browser tools. Do not send personal information through a third-party preview.
- No interactive desktop/mobile browser test yet: network access from the local browser environment is unavailable. Static path checks do not prove actual rendering.

## Visual revision 2
- Replaced the oversized slogan and decorative animation with the project's original descriptive text and a restrained use of the original texture.
- Simplified the typography, navigation, software catalogue, historical pages and news; removed decorative panels and card backgrounds. The existing homepage destinations are all retained.
- Removed unused canvas animation code; catalogue and archive filters unchanged. JavaScript syntax checked. Actual browser rendering not verified.
