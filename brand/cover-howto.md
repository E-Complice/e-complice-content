# Cover for every blog post

Each article file gets two header lines, so the site can attach the cover by itself:

    cover: <link to the picture>
    cover_alt: <one short sentence describing the picture>

## How to make the cover (about 1 credit)

1. Read `brand/cover-template.html` from this repo.
2. Replace `[[KICKER]]` with `Car buying tips` (buyers) or `Car selling tips` (sellers).
3. Replace `[[TITLE]]` with a short headline, **60 characters or fewer** (shorten the article title if needed; plain text, no quotes or HTML). Check it fits in at most 3 lines.
4. Render it with the Creative Claw tool `render_html_image`: width 1200, height 630, and
   `inline_images = [{ "token": "logo", "url": "https://raw.githubusercontent.com/E-Complice/e-complice-content/main/brand/logo-light.png" }]`.
   Keep `{{logo}}` in the HTML exactly as it is.
5. Copy the `https://cdn.creativeclaw.co/...png` link from the result into the `cover:` line.

Only links on `cdn.creativeclaw.co` or in this repo are accepted. If the render fails or credits run out, leave the `cover:` line out: the article is still saved and the cover can be added later.
