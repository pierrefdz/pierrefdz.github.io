---
layout: publication_page
show: true
noheader: true

title: 'Could LLM Watermark Detection be Public?'
description:

date: 2026-10-08

authors:
  - name: "Georgios Milis"
    affiliations: [Meta Superintelligence Labs, University of Maryland]
  - name: "Tom Sander"
    url: "https://sandertom.github.io/"
    affiliations: [Meta Superintelligence Labs]
  - name: Tomáš Souček
  - name: Heng Huang
  - name: "Pierre Fernandez"
    url: "https://pierrefdz.github.io/"
    affiliations: [Meta Superintelligence Labs]

journal: arXiv preprint arXiv:2610.12106
bib: /assets/publis/public-detection/bib.txt
pdf: /assets/publis/public-detection/paper.pdf
arxiv: https://arxiv.org/abs/2610.12106
code: https://github.com/facebookresearch/textseal
img: /assets/publis/public-detection/splash.png

---

<img src="/assets/publis/public-detection/splash.png"
class="img-fluid thumbnail mt-2" alt="Split-key public and private LLM watermark detection">

Providers keep LLM watermark detectors private because an attacker could use the detector's feedback to remove or forge a watermark. We ask how much risk a public detector would actually add, at access levels that range from token-level scores to a binary verdict.

We also introduce a split-key method that publishes one key through a public detector and keeps the other private. An informed attacker can only move the public signal, so the imbalance between the public and private scores reveals the tampering. A statistical test combines that imbalance with the full-key verdict for verification and forensics.

Public detection helps removal only when the edit budget is small, since ordinary rephrasing already removes the watermark at a lower cost in quality. It does enable forgery, but the private pipeline can identify those texts. Releasing half of the watermark therefore gives transparency and interoperability while keeping attacks on the released half detectable.

## Links

- [`arXiv`]({{ page.arxiv }})
- [`Code`]({{ page.code }})
- [`PDF`]({{ page.pdf }})
- [`BibTeX`]({{ page.bib }})
