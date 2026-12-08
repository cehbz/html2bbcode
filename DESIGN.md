# html2bbcode: design

## Model
- **Conversion:** turns an HTML fragment into the BBCode it was rendered from (`Convert`). It covers the markup a Gazelle site renders from BBCode: text, line breaks and paragraphs, bulleted, numbered and nested lists, links and bare URLs, images, bold, italic, underline, colour, alignment and padding, smileys, spoilers, quotes (plain, attributed and linked), `pre`, horizontal rules, the important-text style, and the site's own links (artist, tag list, record label, user, forum, collage, torrent and request ids). Names URL-encoded in a site link's query are decoded back to text.
- **Unrecognised markup:** markup the conversion has no rule for (an unknown span style or class, an unknown smiley, an unknown alignment) fails the whole conversion with an error naming it. Nothing is dropped silently.

TODO(user): The package exports its node helpers (`Node`, `AssertElement`, `PartOfHidden` and others). Confirm they are not part of the interface, so that `Convert` is the only domain operation.

## Tests
- Pending mark: `pending(t)`, called first in a model-level test, skips it unless `RUN_PENDING=1` is set; defined in `pending_test.go`.
- Model-level tests are the table in `html2bbcode_test.go`, one case per construct, run with `go test ./...`. Unit tests below `Convert` go in `*_unit_test.go`.
