# BiRAGAS Leukemia Walkthrough

BiRAGAS explained through the AML FLT3 inhibitor escalation model: a narrated film and an
interactive walkthrough.

**Live page:** https://mayasss-gif.github.io/biragas-leukemia-walkthrough/

## What is here

- `index.html` is the walkthrough. One file, no build step, no network calls.
- `BiRAGAS_Leukemia_Presentation.mp4` is the film, 9 min 47 s.
- `poster.jpg` is its opening frame.

## Three things on the page respond to you

- The escalation runs on a click and marks the arm that did not survive.
- The interferon chart plays the comparison flask climbing while the three drug arms stay
  flat, which is why four findings in the earlier record were withdrawn.
- The killing curve has a slider between tolerance and resistance. A tolerant population
  can have a completely unchanged IC50, so an experiment reporting only that number
  records tolerance as sensitivity.

## Provenance

Every figure on the page is computed from the delivered differential expression tables at
build time rather than typed: 82 workbooks, 24,204 gene results, 6,347 distinct genes,
138 sequencing libraries across two cell lines and three inhibitors.

Laboratory cell line work. Parts of the material describe proposed experimental designs
that have not been run, and are labelled as such on the page. Not clinical guidance.

Ayass Bioscience LLC.
