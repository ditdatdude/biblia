# Reference data and sources

## pericopes-gospels.csv
- **What:** 355 Gospel pericopes with title and verse ranges in Matthew, Mark, Luke and John (KJV-compatible numbering for these passages).
- **Source:** Composite Gospel Pericope Index, Semantic Bible, built 2004-11-28 from the Composite Gospel Index v1.2. https://www.semanticbible.com/cgi/2004/11/pericope-index.html
- **Retrieved:** 2026-12-01 (copied from the page's table; ids and titles as given).
- **Licence:** not checked. Check before any public use.
- **Notes:** it is a harmony of the Gospels, so units are sized to line up parallels. Gospels only; nothing for Acts, epistles or Revelation.

## masoretic-parashot.csv and masoretic-parashot-source.txt
- **What:** the Masoretic paragraph breaks (parashot) of the Hebrew Bible as listed in the English Wikipedia article "Parashah": https://en.wikipedia.org/wiki/Parashah . `masoretic-parashot-source.txt` is the article's wikitext for the Torah, Nevi'im and Ketuvim book sections, unedited. `masoretic-parashot.csv` is my extraction of it.
- **Retrieved:** 2026-12-01. The article's revision id was not captured.
- **Licence:** Wikipedia text is CC BY-SA 4.0. Keep this attribution with any copy or reuse.
- **CSV columns:** group (Torah, Nevi'im, Ketuvim); book; part (1Sam/2Sam, 1Kings/2Kings, Ezra/Nehemiah and the Twelve Prophets' names); weekly_portion (Torah only); break_before (open `{P}`, closed `{S}`, none; the marker applies to the range that FOLLOWS it, as in the source; "none (first or unmarked)" means no marker was found before the range); reconstructed_from_Kimhi (an asterisk in the source, where the Aleppo Codex is missing and the break is reconstructed; Daniel is wholly reconstructed and is not asterisked in the source); range (as written in the source).
- **Numbering:** Hebrew verse numbering, which differs from the KJV in places (e.g. Psalm titles, Exodus 20, Joel, Malachi).
- **Reliability:** Torah, Prophets and Proverbs parse cleanly (spot-checked: Gen 12:1-9, 15:1-21, 37:1-36, 38:1-30; 2 Sam 7; Isa 52:13-54:1). Psalms, Job, Song of Songs, Ruth, Lamentations, Ecclesiastes and Esther use special layouts (titles, centered speech headings, special symbols) and the CSV is partial or noisy for them; use the source text for those.

## nt-segments-opentext.csv and nt-moves-opentext.csv
- **What:** the discourse annotation of the Greek NT from the OpenText `context-annotation` repository (Nestle 1904 files, `n1904/`): 607 titled turn segments (`nt-segments-opentext.csv`) and 7,489 moves (`nt-moves-opentext.csv`, the smaller units inside each segment) for the top-level narrator or author of all 27 books. Columns: book, segment title, start (chapter:verse), end (chapter:verse), word count. https://github.com/OpenText-org/context-annotation (commit d9f159c, 2023-02-27).
- **Retrieved:** 2026-12-01, extracted from the XML by script (first and last word of each unit give its start and end verse).
- **Licence:** CC BY-SA 4.0. Keep this attribution with any copy or reuse.
- **Notes:** the README says segments mostly correspond to traditional pericopes; their titles' origin is unchecked. Moves are clause-complex units of 1-3 verses, not paragraphs, so a move edge is necessary but not sufficient for a paragraph edge. Segments exist only for top-level discourse (not nested speeches). Verse numbering is that of the Nestle 1904 text, which mostly matches the KJV. The SBLGNT files in the repository have no segments and were not used.

## Basis tags (how boundary sources are labelled)
Every boundary source cited in a reading's note carries a basis tag, because the sources rest on different grounds and none of them is "the text's own boundary" by itself.
- **[Basis: scribal tradition]** Spacing and section marks in manuscripts (Masoretic open/closed parashot; also the Eusebian sections). An old, continuous tradition, not a theory of origins.
- **[Basis: liturgical]** Units made for public reading (lectionaries, the weekly Torah portions, daily-office lessons). Their size reflects reading time. Not used so far.
- **[Basis: Gospel harmony, editorial]** Units sized to line up parallel passages (the Semantic Bible index, Gospel synopses). Their provenance (which synopsis) is unchecked.
- **[Basis: form-critical]** Units defined as independent pieces of oral tradition (Gunkel for the OT; Schmidt, Dibelius and Bultmann for the Gospels). Modern editions' section headings are largely editorial and were shaped by this scholarship, but they are not themselves form-critical claims. Not used so far.
- **[Basis: discourse-linguistic]** Units from a linguistic model of discourse (the OpenText turn/segment/move annotation; Longacre). Used for the six non-Gospel NT readings (Gal 3:6-14, 1 Cor 15:1-11, Acts 1:1-11, Acts 2:37-42, Eph 2:11-22, Rev 21:1-8).
- **Untagged reasoning** in a note (change of speaker, place or time; repeated words; a new heading in the text) is text-internal: my own reading of the KJV text, not yet checked against a source.

**Order of use:** text-internal signals first (the project's "particle" and edge-finding method); scribal tradition second, as corroboration; editorial, harmony and form-critical units last, and a note should say "an editors' division", not "the text's boundary".
