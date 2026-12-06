# Project improvement suggestions

This is a lightweight static site made from `index.html`, `contact.html`, and `style.css`. The ideas below are ordered by their likely impact on visitor confidence and the studio's ability to receive inquiries.

## Recommended next steps

### 1. Make project inquiries dependable

The form in `contact.html` validates fields and builds a `mailto:` link to a hard-coded Gmail address. It depends on each visitor having a working email app configured, and the page cannot tell whether an inquiry was actually sent.

- For reliable submissions, connect the form to a hosted form endpoint or a small server-side handler.
- Show a clear success state only after the submission service confirms receipt, and provide a visible email fallback.
- Keep the current email-app flow only if that is an intentional constraint; explain that it opens the visitor's email app before they submit.

### 2. Add evidence of the work

The home page explains services and process, but gives visitors no examples with which to assess the studio's work.

- Add one or more case studies with the client's permission, including the problem, work delivered, and outcome.
- If client work is not available, show clearly labeled concept projects or a sample of the studio's own site work.
- Add testimonials only when they are real and approved for publication.

### 3. Clarify fit and expectations

The service descriptions are broad, and the site does not say who is a good fit, what a typical project includes, or what happens after an inquiry.

- Describe the kinds of businesses and project sizes the studio serves.
- Add a concise FAQ or project overview covering likely timelines, client inputs, revisions, launch, and ongoing support.
- Consider a starting price or typical range if the studio is comfortable publishing one; otherwise state how pricing is scoped.

## Quality and maintenance

### 4. Consolidate the stylesheet

`style.css` begins with an older set of generic landing-page rules, then redeclares variables and adds the current PG Studio styles. Some earlier selectors appear unused by the current HTML, which makes it harder to tell which rules are active.

- Remove obsolete selectors and duplicate variable declarations after confirming they are not needed.
- Group the remaining rules by shared layout, home page, contact page, and responsive behavior.
- Keep color and spacing tokens in one `:root` block.

### 5. Complete sharing metadata

`index.html` has Open Graph title and description but no preview image or canonical URL. `contact.html` has no Open Graph tags.

- Once the production domain is known, add canonical URLs to both pages.
- Add an Open Graph image with an absolute public URL and suitable dimensions, then add matching metadata to the contact page.
- Add a `twitter:card` tag if social sharing on X is a target.

### 6. Review image assets

The page currently references `assets/images/hero2.svg`; the other SVGs are not referenced by either HTML page.

- Remove assets that are no longer needed, or note which planned pages use them.
- Check that the selected hero illustration matches the brand and remains legible at mobile sizes.
- Preserve or add attribution where required by the asset's license.

### 7. Document preview and publishing

The README says to open the HTML file or use any static server, but does not give a concrete preview command or publishing steps.

- Add a simple local preview command, such as `python3 -m http.server 8000`, and the local URL.
- Document the chosen hosting target, domain setup, and any form-service configuration when those decisions are made.
- Keep the no-build, no-dependency setup if it continues to meet the site's needs.

## Suggested order

1. Decide how inquiries should be delivered and make the form behavior explicit.
2. Add real work samples and clarify who the studio serves.
3. Consolidate CSS and unused assets.
4. Add production metadata and publishing instructions after the domain and host are selected.
