# mascotpro-images

Static image mirror for the [mascotpro.cz](https://mascotpro.cz) product feed.

Some Mascot products are missing from the public Mascot CDN
(`pimage.mascotworkwear.ie`). For these we fetch the original from Mascot's
public [PicturePark](https://mascot.picturepark.com) and mirror them here,
served via GitHub Pages at:

    https://mascotpro-cz.github.io/mascotpro-images/<filename>

Filenames mirror the CDN convention: `<product_number>_P<page>_1000pxweb.jpg`.

Mirroring is automated by `mirror_missing_images.py` in the main
[mascotpro.cz](https://github.com/mascotpro-cz/mascotpro.cz) repo.
