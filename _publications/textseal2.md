---
layout: publication_page
show: true
noheader: true

title: 'TextSeal2: Distortion-Free LLM Watermarking with Copula Mixing and Memoryless Races'
description: 

date: 2026-10-29

authors:
  - name: "Tom Sander*"
    url: "https://sandertom.github.io/"
    affiliations: [Meta Superintelligence Labs]
  - name: "Pierre Fernandez*"
    url: "https://pierrefdz.github.io/"
    affiliations: [Meta Superintelligence Labs]
  - name: Itai Gat
  - name: Haiming Bao
  - name: Jiaxin Shi
  - name: Jason Park
  - name: Valeriu Lacatusu
  - name: Sylvestre-Alvise Rebuffi
  - name: Hongyan Chang
  - name: Hady Elsahar
  - name: Tomáš Souček
  - name: Tuan Tran
  - name: Surya Parimi
  - name: Alexandre Mourachko

journal: arXiv preprint arXiv:2610.40613
bib: /assets/publis/textseal2/bib.txt
pdf: /assets/publis/textseal2/paper.pdf
arxiv: https://arxiv.org/abs/2610.40613
code: https://github.com/facebookresearch/textseal
img: /assets/publis/textseal2/splash.png

---

<small>* Equal contribution.</small>

<img src="/assets/publis/textseal2/splash.png" 
class="img-fluid thumbnail mt-2" alt="TextSeal2 - diversity-detection trade-off">

We present *TextSeal2*, a distortion-free watermark for large language models that keeps its signal under speculative decoding: tokens that replace rejected drafts remain watermarked with the same keys, and the acceptance rate is unchanged. It also preserves output diversity and adds no measurable inference latency.

Its predecessor, [TextSeal](/publications/textseal/), restores diversity in the Gumbel-max scheme by routing each token to one of two keys with a coin flip. TextSeal2 instead merges two or more keys into a single virtual key and couples it to fresh noise through AutoMark's Gaussian copula. Any number of keys, including publicly shared keys, can be merged this way without diluting detection. Under speculative decoding, TextSeal2 verifies keyed drafts with one more exponential race, run on the leftovers of the draft races. Because the race is memoryless, it reproduces block verification, so the output follows the target model exactly.

At equal output diversity, TextSeal2 detects 8 to 22 percentage points more 100-token answers than TextSeal at a false-positive rate of 10<sup>-3</sup>, and is comparable to textGrain without any post-logits optimization. Under speculative decoding, it detects 18 and 22 percentage points more 200-token answers than TextSeal and textGrain, at the same acceptance rate.

## Links

- [`arXiv`]({{ page.arxiv }})
- [`Code`]({{ page.code }})
- [`PDF`]({{ page.pdf }})
- [`BibTeX`]({{ page.bib }})
- [`Slides`](/assets/slides/textseal_1_2.html)
