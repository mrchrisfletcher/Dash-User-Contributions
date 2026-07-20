# Liquid Docset

[Liquid](https://shopify.github.io/liquid/) is an open-source template language created by Shopify, used by Jekyll, Zendesk, and many other projects.

- **Author:** [Chris Fletcher](https://github.com/mrchrisfletcher)
- **Docs source:** https://shopify.github.io/liquid/
- **Generator:** https://github.com/mrchrisfletcher/dash-liquid-docset

## Generating the docset

1. Clone the generator repo above.
2. Run `python build.py` (Python 3.10+, Pillow required for icons).
3. Package with:

   ```
   tar --exclude='.DS_Store' -cvzf Liquid.tgz Liquid.docset
   ```

The build script mirrors the official documentation site, strips navigation
chrome and analytics, injects Dash table-of-contents anchors, and generates
the search index (filters, tags, objects, operators, types, and guides).
