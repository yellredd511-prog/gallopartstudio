GALLOPARTSTUDIO BLOG PACKAGE

This folder contains:
- index.html (blog home)
- six individual article pages
- styles.css
- sitemap-blog.xml

UPLOAD:
1. Open the GitHub repository: yellredd511-prog/gallopartstudio
2. Click Add file > Upload files.
3. Upload the entire "blog" folder and its contents (keep the folder name "blog").
4. Commit the files to the main branch.

After upload, the blog home will be:
https://yellredd511-prog.github.io/gallopartstudio/blog/

IMPORTANT:
- The six articles are English-language first drafts with page titles, meta descriptions, canonical URLs, Open Graph metadata, Article structured data and image alt text.
- The current homepage navigation does not yet contain the Blog link. Add this link inside the existing <nav> in root index.html:
  <a href="blog/">Blog</a>
  Place it alongside the existing How it works / Shop paintings / Reviews / FAQ links.
- The article calls to action point to ../index.html#order and product links point to ../index.html#shop, matching the current homepage section IDs.
- sitemap-blog.xml is a blog-only sitemap. If the site already has a sitemap.xml, merge these URLs into it rather than replacing the existing sitemap. If there is no sitemap, it can later be renamed to sitemap.xml and referenced in robots.txt.
- The article images currently use external Unsplash image URLs. Replace them with approved GallopArtStudio artwork photos when available.
- Review factual details, fulfilment promises and product options before publishing.
