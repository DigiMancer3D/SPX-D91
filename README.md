# SPX Dynamic 91

**An exploratory lossless compression research project about binary relationships, dynamic mathematical lookup tables and self-reconstructing representations.**

[Open the interactive research exhibit](SPX_Dynamic_91_Research_Exhibit.html) (download the HTML and open locally, or host it using GitHub Pages). No server or network connection is required by the exhibit. The original historical labs are embedded, not simulated. Start with small inputs; historical searches can be expensive.

## Why this research exists

What if a lookup entry did not need to store the whole object it represented? What if one entry could generate several binary objects through a mathematical relationship, and another entry could describe how that relationship changes? SPX Dynamic 91 explores these questions through a small, dynamically populated set of 91 mathematical seats.

The objective is lossless reconstruction of original binary from economical instructions. This is a research laboratory, not a claim that every binary string can be compressed. A reversible transformation may make a representation easier to predict, or may make it worse. The true comparison is the complete compressed representation—including all definitions, position instructions and overhead—not just a shorter intermediate string.

## Researcher's notebook

The following are selected design ideas from the project creator (paraphrased unless marked as a quotation). They are research questions, not proven universal properties.

- Keep the original bits recoverable; describe their relationships rather than altering their meaning.
- Derive the lookup population from the input itself. Let 91 seats represent mathematical functions as well as literal values. Avoid storing free rotations as separate entries.
- A starting position should not become prohibitively expensive as a file grows. Explore moving anchors, two historical points, velocity, shared offsets and overlapping boundaries.
- Try generating larger objects from a few smaller mathematical children. Do not restrict discovery to a 16-bit suffix or fixed alignment forever.
- Try a two-step in / two-step out architecture: replace useful objects with tokens, then predict that representation. Allow repeated mathematical simplification before final entropy coding, and stop when no further net gain is possible.
- Search for relationships between the instructions themselves. One rule could generate multiple references, parameters or correction functions.
- Consider the startup of each pipeline: models have little history at first, and programs may load or initialize data they do not immediately need. Try a smaller weight package that can expose parts without unpacking everything. This is the next research hypothesis, not an achieved optimization.

> “I think there is a way to determine the relationship of any binary string and we haven't fully discovered that” — project creator, December 2026.

A short description must earn its savings. Any arbitrary finite string can be named by some mathematical expression, but there is no guarantee that the expression plus its parameters is smaller than the string. There are fewer short descriptions than possible long inputs, so a lossless compressor cannot shorten every possible input.

## How 91 mathematical seats work

The classic laboratory arranges 91 entries as 13 × 7. A fixed rank uses seven bits; entropy coding can assign a frequently used rank less than seven ideal bits. A seat may be a canonical binary necklace (the same object under rotations), a literal phrase, a source address, an equation, a difference vector, or a prediction function. These mechanisms are experimental alternatives, not one all-purpose algorithm. Later releases keep separate context memory and byte literals; 91 is not a bound on all memory.

An example: 16-bit words `0x000F`, `0x00F0`, `0x0F00`, `0xF000` are rotations of the same circular bit string. A table can store one canonical representative and a rotation index. It must still encode the rotation and whether a reference or literal follows, unless that information can be independently inferred. The exhibit has a real toy bit-packed encoder and decoder for this example; it is explicitly separate from native SPX.

A second example uses three historical values A, B, C. A constant velocity can generate `E = 2A − B`; a constant acceleration can generate `E = 3A − 3B + C`. With modular arithmetic, both sides need the same word width, overflow rules and parent addresses. A sparse difference vector V can represent `E = A + kV (mod 256)` independently in each byte lane. Full-width carry-propagating arithmetic is a different experiment. The goal is to use the cheapest *complete* instruction, with an escape for values that do not match.

## The research trail

| Era | What it explored | What we learned |
|---|---|---|
| Early SPX / SPX-QEC | Reversible rank/grid mapping and graph diagnostics | Exact addressing and error detection are separate from entropy reduction. Native rank and QEC integration remain pending in Dynamic 91. |
| Alpha 01–19 | Canonical necklaces, seat allocation, residuals, shared mathematical subwindows, predictive retention | Dynamic seats should retain useful mathematical descriptions, not just frequent literals. |
| Alpha 20–41 | Temporal table relationships, 3D coordinate maps, velocity, recursive dependencies and joint representation cost | A table can have relationships to another table. Targeted span-cache diagnostics are not fresh-input compression. |
| Alpha 42–53 | Fresh mixed-width discovery, affine/XOR/nonlinear equations, modular solving, parity/carry gates and indexed signatures | Mathematical discovery works on bounded populations; search costs and complete parameter costs matter. |
| Alpha 63–71 | Hierarchical tokens, stable conditional contexts, pooled families, 64-bit lookup and mathematical table splitting | Smaller definitions alone do not beat stronger context prediction; longer causal history helps. |
| Alpha 72–79 | Causal range coding, rolling empirical and linear/quadratic projections | Empirical matching was stronger on the measured Wikipedia sample. Alpha 79 holds the verified full enwik8 record. |
| Alpha 80–82 | Whole-object mapping, twin origins, recursive token preforms, phrase/address DAGs | Smaller preforms may cost more to compress. Address graph recursion gave a real isolated saving. |
| Alpha 83–84 | Cost-aware whole-object tokens and original predictor replay, sparse corrections, reusable difference vectors and two-parent generation | One stream preserves context; large changed objects can be generated from small instructions on suitable data. |
| Alpha 85–87 | Inverted signature search, distributed correction probes, canonical scalar families and independent learning | Fewer comparisons do not automatically yield faster runs or smaller output. Independently learned functions can be useful but may evict other useful seats. |
| SPX-CMIX research | Apply targeted SPX improvements to a strong existing compressor | Preliminary generic byte prediction is not promising against CMIX; focus on remaining uncertainty, weight representation and cold starts. |

## Actual results: what has been measured

### Complete enwik8 archives

| Version | Original bytes | Complete packed bytes |
|---|---:|---:|
| Alpha 71 | 100,000,000 | 26,093,179 |
| **Alpha 79 empirical** | **100,000,000** | **25,776,461** |
| Research soft target (not achieved) | 100,000,000 | 19,000,000 |

Alpha 79 reduction: **74.223539%**. Codec 234, 24 regions of at most 4 MiB. Independent reconstruction matched the original SHA-256 `2b49720ec4d78c3c9fabaee6e4179a5e997302b3a70029f30f2d582218c024a8`. The target remains 6,776,461 bytes away. These scores are complete standalone archives, not Hutter competition scores (which include executable costs and use enwik9). Later versions were not fully retested on enwik8. No full standalone enwik9 result has been achieved.

### Matched distributed sample (3,531,008 original bytes)

| Version/profile | Complete bytes |
|---|---:|
| Alpha 73 fast | 939,702 |
| Alpha 79 empirical | 936,299 |
| Alpha 83 unified graph + corrections | 935,825 |
| Alpha 84 reusable corrections | 934,997 |
| Alpha 85 wide / Alpha 86 adaptive-wide | 934,774 |
| Alpha 87 normalized | 934,777 |
| Alpha 87 independent learning | 934,785 |
| Alpha 87 best per region (mixed A86/A87) | **934,742** |

Same source offsets: 0, 32,505,856, 66,060,288 (1 MiB each), 99,614,720 (385,280 B). Includes 48 B framing. Concatenated sample SHA-256 `2ac47430c74b4cd75037ff68ebb222c33b8bd4905257271a395d711de573c6eb`. The best selected result saves 1,557 bytes over Alpha 79, not a full-file result. Selection runs multiple alternatives and pays framing, so it is not the fast default.

### Useful successes and useful failures

- Alpha 69: on 48 matched alternative table trials, mathematical table definitions fell from 37,128 to 21,511 B. The direct lookup archive still lost to the contextual control (637,840 vs 586,186 B on the matched 1,958,144 B sample). Table savings are not the same as archive savings.
- Alpha 81: an eight-stage preform shrank 65,536 B to 322 B, but final output grew from 99 B after one pass to 139 B after eight (baseline 85 B). A different structured repeating-span fixture did improve from 82 B to 56 B. Select by endpoint cost.
- Alpha 82: same-span recursive address graph reduced a reference lane 728→646 B (11.26%). Complete archive still narrowly lost overall in its forced profile, while per-region selection improved the small sample.
- Alpha 84/85: a structured 6,336 B dense projection fixture went from 6,859 B (A79) to 4,989 B (A84) to 4,229 B (A85 wide), proving the mechanism can reconstruct changed populations. It does not prove equivalent gains on arbitrary files.
- Alpha 86: ~98.68% fewer extension attempts than A85 wide on the matched sample, but ~3% measured encoding-time improvement in a concurrent benchmark; many small probes remain. The payloads are identical.
- Alpha 87: independently promoted 210 correction families and used independently learned entries 80 times across the larger sample. The learning profile was 11 B larger than A86. Learning must be selective; more functions are not automatically more useful.

## Explore the actual historical labs

The [offline exhibit](SPX_Dynamic_91_Research_Exhibit.html) contains exactly six curated original releases. Open one at a time or save the original HTML separately. New toy experiments are clearly labeled. No historical codec is silently replaced with a simulation.

| Lab | Why it is included | Suggested first action |
|---|---|---|
| Alpha 19 | Classic dynamic lookup and predictive seat retention | Load a small demonstration, inspect the 91-seat table and compare policies. |
| Alpha 53 | Indexed mathematical discovery and nonlinear hypotheses | Use the fresh-input independent/indexed lab, not developer span caches. |
| Alpha 69 | Split mathematical table definitions | Explore 64-bit canonical objects and forced split lookup; compare complete cost. |
| Alpha 79 | Best verified full enwik8 compression method | Select empirical, compress a small file, save the packed result and recover it independently. |
| Alpha 84 | Reusable correction vectors and two-parent projections | Test a small structured population with the reuse profile. |
| Alpha 87 | Last standalone release before Hutter branch | Compare adaptive-wide, canonical and independent-learning profiles; keep the baseline if cheaper. |

Older browser labs have different formats and limits (often 512 KiB; advanced passes much smaller). Later apps support up to 32 MiB single regions, but use KiB-scale inputs first. For full file tests use the historical CLI package and separate verification, not a gigabyte browser upload. There is no external dependency for the original HTML tools; the CLI uses Node.js without npm packages. Verify actual output bytes rather than trusting a ratio. The exhibition launcher itself does not run all historical tests automatically.

Example using the separately released Alpha 79 research package:

```sh
node current79.cjs encode input.bin output.spx79 empirical
node current79.cjs decode output.spx79 recovered.bin
sha256sum input.bin recovered.bin
# Full enwik8: expensive; requires the original dataset and sufficient RAM.
node current79.cjs archive enwik8 full.spx79b empirical 4194304
node current79.cjs recover full.spx79b recovered-enwik8
sha256sum enwik8 recovered-enwik8
```

Alpha 87 `current87.cjs` additionally accepts `adaptive-wide`, `normalize`, `learn`; its optional compare flag compares against Alpha 79, not all historical alternatives. Codecs 239/240 differ; preserve matching decoder. Existing output filenames must not be overwritten.

## A new research branch: SPX-CMIX

The original goal was 19 MB enwik8 and below 96 MB enwik9. Competitive compression has progressed considerably, and these earlier goals do not guarantee a Hutter Prize result. Instead of replacing an entire mature compressor, the separate SPX-CMIX branch aims to improve part of a competitive system: mathematical residuals, expensive metadata, context startup, or the packed weight representation. It is informed by the work of Matt Mahoney, Byron Knoll and the CMIX lineage; Vladimir Ivanov (fx2-cmix-transformer), Marcus Wölk (cmix-neif), Vladimir Malinovskii (Beehive), David Freelan (cmix-obias) and other contributors identified in the upstream NOTICE and attribution. These are independent upstream projects; SPX is not endorsed by their authors.

The supplied cmix-neif 2.0 documentation reports 93,388,956 B as its complete score (89,346,392 B self-extracting archive + 4,042,564 B compressor), not an SPX achievement or assertion about current award status. Its already packed 3,744,629 B transformer weights are present in both executables. A better lossless weight container may offer an opportunity, but any additional index and decoder code must be counted and exact inference maintained. The startup hypothesis includes program load, model warm-up and data-type transitions; each needs a different measurement.

SPX-CMIX Alpha 0.2 compiled an instrumented research build, verified the enwik9 source and dictionary, and performed four raw 16 KiB auxiliary-mode round trips with only +0.608 ideal bits of generic mathematical gain total. A preprocessed prefix gave −0.095 ideal math bits. These are diagnostic shadow measurements, **not actual contest archive gains**, and did not reach the full transformer-driven pipeline. Research preprocessing produced 512,112,368 B rather than the documented 501,062,281 B; reproducing the upstream stream remains a blocker. No full competitive run or prize improvement is demonstrated. Next steps: exact preprocessing reproduction, per-zone cold/warm profiling, and lossless random-access weight-block experiments. The new branch does not supersede standalone SPX.

## Reproducibility and limitations

Primary evidence is original bytes → complete packed representation → independent blind recovery; compare checksums and exact bytes. Historical source is preserved in the exhibit. Earlier hypothesis and span-cache tools are explicitly diagnostic only. Keep structured fixtures, sample results, estimated entropy, isolated lane costs and full archive results separate. Bound memory and time, check malformed input handling, and avoid assuming that a valid mathematical relation is profitable. Strict 100 MB RAM, native rank/QEC integration, unrestricted nonlinear discovery, fully optimal parsing, full-width multi-parent equations in the unified predictor and complete enwik9 competition validation remain unfinished. Do not infer that any version has solved universal binary compression.

## Further reading and upstream sources

- [SPX-QEC repository](https://github.com/DigiMancer3D/SPX-QEC)
- [Hutter Prize rules](https://hutter1.net/prize/hrules.htm) and [records](https://prize.hutter1.net/)
- [Large Text Compression Benchmark](https://mattmahoney.net/dc/text.html) and [enwik9 dataset](https://www.mattmahoney.net/dc/enwik9.zip)
- [fx2-cmix-transformer-v1](https://github.com/astOwOlfo/fx2-cmix-transformer-v1), [cmix-neif 1.0](https://github.com/marwoelk/cmix-neif-1.0), [cmix-neif 2.0](https://github.com/marwoelk/cmix-neif-2.0), [Beehive](https://github.com/galqiwi/cmix-neif-beehive), [cmix-obias](https://huggingface.co/dfreelan/cmix-obias)
- [Published neif 2.0 entry files](https://marwoelk.de/cmix-neif-2.0/); its supplied `training/README.md`, `MANIFEST.tsv` and `ATTRIBUTION.md` describe the complete pipeline and provenance.

Source basis: archived original Alpha 19–53 HTML, Alpha 63–87 research READMEs and benchmark reports, Alpha 79 full-run JSON, Alpha 87 distributed verification and SPX-CMIX Alpha 0.1/0.2 reports, supplied upstream cmix-neif 2.0 documentation. Older claims without surviving benchmark files are not presented as new verified results. The exhibit embeds historical source unchanged; preserve its original provenance. Consult the repository's existing license before redistribution; CMIX-derived work must preserve upstream GPL-3-only and applicable third-party notices. No new standalone license is asserted here.

---

**Research is not only the experiments that win.** A negative result can rule out an attractive idea and reveal where the next question belongs. SPX Dynamic 91 remains a collection of working reversible mechanisms, tested mathematical hypotheses, and open research questions that other developers can inspect, reproduce and improve.

### Exhibit verification at publication

The exhibit was tested in Chromium page-content mode: all six embedded apps loaded, Alpha 19 original HTML download matched its source hash, and fresh 2,352-byte structured test inputs encoded and independently decoded exactly in Alpha 79 (130 B, codec 234), Alpha 84 (129 B, codec 239) and Alpha 87 (129 B, codec 240). The teaching codec passed 28 additional round trips and four malformed-input rejection tests, including downloaded archive-only decoding. Projection and weight calculators passed checks; the outer page fit a 390-pixel viewport without horizontal overflow. No JavaScript errors were observed. The environment blocked `file://` navigation, so direct local-file launch and other browsers were not newly verified; downloading an original lab separately is a fallback. Alpha 19/53/69 loaded successfully but their full historical search suites were not rerun. These are exhibit smoke tests, not new benchmark claims.
