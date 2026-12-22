# Tool and input evaluation

**Status:** Working assessment, not a selection of tools or a complete QC
specification. See [the decision log](decision-log.md) and
[project outline](project-outline.md) for the agreed project framing.
The [variant-input overview](variant-inputs.md) describes the observed
joint VCF and gVCF representations separately from this tool assessment.

## Evaluation framework

Choose a small set of initial scientific questions and QC metrics before
surveying tools. For each, compare a few plausible candidates rather than
trying to review every available tool. Record:

- The metric's meaning, unit, reference scope and denominator.
- Required inputs and metadata, including population labels, sample counts,
  ploidy, invariant sites and any reference or alignment requirements.
- Handling of missingness, masks and quality filters, and whether outputs
  retain the information required by later stages.
- Version and configuration dependencies, practical resource requirements,
  output formats and interoperability.
- Evidence, unresolved questions and a provisional recommendation, without
  mistaking documented support for validation on this project's data.

Prefer suitable existing upstream results to repeated computation, provided
their definitions, scope and provenance are sufficient. After the bounded
review, use a small representative practical spike to follow inputs through to
outputs and check the important assumptions. Expand the review when additional
metrics or analyses enter scope. Tool selection and the scope of any spike
remain open.

## Evaluation of supplied Sarek reports

This section assesses the supplied upstream Sarek reports, not a complete
specification of this project's QC. They cover read and alignment QC and,
for variants, the joint HaplotypeCaller call set. Reported values describe
the inspected inputs and processing stage; they are not automatic exclusions.
The separate assessment of a potential genome-wide MQ track follows this
section and is not an existing Sarek report.

### Alignment coverage

The first user-selected metrics are median coverage and percentage of the
genome covered at least 10x. Existing Sarek mosdepth and samtools reports are
the initial candidates. This is a focused start, not an exhaustive QC list.

#### Definitions to agree and preserve

- **Median depth:** the median per-base read depth across a specified set of
  reference positions, including zero-depth positions if they belong to the
  specified set. Specify the convention for an even number of bases and the
  precision available in the source.
- **Breadth at 10x:** 100 times the number of positions with depth **at least**
  10 divided by the number of positions in that same reference set. The 10x
  value is a user-supplied starting point, not an automatic exclusion rule.
- The reference set might be the full reference, selected chromosomes or
  another defined set. Its identity, included contigs and length affect both
  metrics. Do not mix genome-wide summaries with chromosome-only analyses
  without making the difference visible.

The preferred sample-QC view is to show **both** whole-reference and
selected-chromosome summaries. The chromosome selection must be explicit;
contig identities and the method for calculating subset summaries remain to be
established. Each summary retains its own denominator and provenance.
Sequence roles and named analysis sets will follow the reference-inventory
direction in [the project outline](project-outline.md#reference-inventory-and-analysis-regions);
automatic identification is subject to review.

Compare distributions across samples during review rather than automatically
excluding outliers. Neither metric alone establishes genotype quality or
callability. Median depth is not mean depth, and a high median does not ensure
uniform coverage. Read selection, duplicate handling, mapping quality, overlap
handling and the alignment processing stage can all affect comparisons.

#### Candidates

| Candidate | What the documentation supports | Assessment for the two metrics |
| --- | --- | --- |
| Sarek mosdepth distribution | Sarek documents per-sample global and regional distributions. Mosdepth's global distribution gives, by contig and total, the proportion of bases at or above each reported depth. | Leading reuse candidate: the 10x breadth can be read from the matching distribution if its scope and precision are adequate; median depth can be estimated from the cumulative distribution. Check actual files, precision and median convention before claiming exact values. Whole-genome totals cannot simply be relabelled as chromosome-only summaries. |
| Sarek samtools stats | `samtools stats` produces a `COV` depth distribution for covered reference sites, with configurable bins, alongside other alignment summaries. Sarek documents samtools stats reports. | Useful complementary QC, but a distribution over covered sites alone does not establish a median or 10x fraction over the whole selected reference. Check the actual version, bins, configuration and a compatible denominator before deriving either. Do not substitute `samtools coverage`'s default breadth: it counts positions at depth >=1, not >=10. |
| Recompute from alignments | Mosdepth can produce per-base, windowed, threshold and quantized outputs; `samtools depth` can report per-position depth, including zero-depth positions when appropriately requested. | Fallback if upstream reports lack the required scope, precision, provenance or spatial detail. Requires suitable BAM/CRAM inputs and, for CRAM, the appropriate reference. Match or explicitly document differences in read and depth definitions before comparing results. |

The mosdepth summary's mean depth is not the median. A global cumulative
distribution has no position-level information: it cannot itself produce a
genomic-window plot or a per-base accessibility mask. Window, threshold,
quantized or per-base output can provide different kinds of spatial evidence,
but their availability and suitability must be checked separately. A depth
threshold alone is not a validated callability mask.

Mosdepth reports cumulative proportions with finite precision. Rounding can
make the median ambiguous and limits the precision of the reported breadth;
check the actual output and tool version before reporting more precision than
it supports. If a desired subset of contigs is represented separately, a
combined distribution requires appropriate reference-length weighting; an
unweighted average of per-contig percentages or medians is not valid.

#### Initial inspection of supplied Sarek reports

The user supplied a temporary local copy of the reports for inspection. It
contains 22 mosdepth global distributions and 22 samtools stats reports. The
following observations are from one representative sample, not a validation
of all samples or of their provenance:

- The mosdepth global distribution contains a `total` row at 10x with
  proportion `0.98`: approximately 98% breadth for that report's total
  reference scope, limited by the displayed two-decimal precision.
- The same distribution reports `0.51` at 47x and `0.46` at 48x. These
  rounded proportions place both central bases at 47x, so the median is 47x
  for this sample and scope. This clarity will not necessarily hold for other
  distributions. The mosdepth summary reports a **mean** of 48.55x, not a
  median.
- The summary lists six reference sequences totaling 179,134,868 bases;
  its total therefore must not be assumed to represent only the chromosomal
  portion. Confirm the biological identities and desired reference scope.
- The sample also has a compressed regions file with 500-bp intervals and a
  shorter final interval on the inspected sequence. These are regional mean
  depths, not the fraction of bases at 10x and not per-base masks.
- The samtools stats header identifies samtools/htslib 1.21 and includes its
  command and reference filename; its COV section includes depth bins. This
  does not establish the mosdepth version, its command or the equivalence of
  the two tools' read-selection policies.

The 22 global reports all have a total 10x row; their displayed proportions
range from 0.81 to 0.99. These rounded values are illustrative QC observations,
not exclusion decisions. Sarek output layouts and parameters are version- and
run-dependent; the current documentation is not proof of this run's settings.

Before deciding whether reuse is sufficient:

1. Check the remaining samples' reference scopes, missing/zero-depth behavior,
   precision and median ambiguity. Confirm which contigs belong in the desired
   denominator and obtain the matching reference lengths.
2. Recover the Sarek and mosdepth versions, actual commands and parameters,
   reference identity, sample identity and alignment stage. Check read flags,
   mapping-quality threshold, paired-read overlap treatment and any regions
   selected. Multiple outputs per sample may represent different stages.
3. Check that the selected scope and precision suffice for the intended review
   plots and thresholds. Where feasible, compare derived values with an
   independent per-position calculation on a small, defined region using
   matched settings, including zero-depth positions and the chosen median
   convention. Explain any differences rather than assuming equivalence.
4. Verify the spatial outputs' scope and whether inputs needed to recompute
   them are retained. Decide on reuse or recomputation only after these checks.

### Other read-mapping metrics

Assessed from the same temporary copy of Sarek reports (22 samples): Picard
`MarkDuplicates` metrics, `samtools stats` (1.21, run on the duplicate-marked
CRAM with `--reference`), fastp JSON and FastQC. Values quoted are rounded
observations for evaluating metric definitions, not exclusion decisions.

#### Duplicate rate

Two sources report duplication with different denominators:

| Source | Definition | Observed range |
| --- | --- | --- |
| Picard `PERCENT_DUPLICATION` | Duplicate reads among examined (mapped, primary) reads: `(UNPAIRED_READ_DUPLICATES + 2*READ_PAIR_DUPLICATES) / (UNPAIRED_READS_EXAMINED + 2*READ_PAIRS_EXAMINED)` | 8.1-19.1% |
| `samtools stats` `reads duplicated` / `sequences` | Duplicate-flagged reads among **all** reads, including unmapped | 1.8-18.2% |

The samtools ratio is deflated whenever many reads are unmapped: sample
`...936` shows 10.7% by Picard and 1.8% by samtools. Use Picard's metric, or
divide samtools' count by mapped reads, and never mix the two.

Further points from the Picard metrics:

- `READ_PAIR_OPTICAL_DUPLICATES` is 42-87% of duplicate pairs with
  `OPTICAL_DUPLICATE_PIXEL_DISTANCE 100` (Picard's default). Optical
  classification depends on that setting and on the instrument, so record it
  with the metric. A high optical share means the rate reflects sequencing-side
  effects more than library complexity.
- `ESTIMATED_LIBRARY_SIZE` ranges from about 45 M to 1.3 G pairs. Two samples
  (`...935`, `...941`) combine about 19% duplication with estimates of about
  45-56 M, i.e. low-complexity libraries. Library size is the more
  interpretable quantity for review than the raw rate.
- fastp also reports a sequence-based duplication estimate on raw reads (6.2%
  for `...923` versus 8.1% by Picard). It is a different estimator and should
  not be compared directly.
- Duplicates are flagged, not removed. Mosdepth's default `--flag 1796`
  excludes duplicate, QC-fail, secondary and unmapped reads, so the coverage
  metrics above are post-duplicate if Sarek used defaults; `samtools stats`
  states it includes all reads. Confirm the actual arguments.

#### Error rate as a divergence proxy

`samtools stats` `error rate` is `mismatches / bases mapped (cigar)`, where
`mismatches` is the sum of `NM` tags, which count mismatches **and** inserted
or deleted bases. Observed range: 1.15-1.39%.

It is not a clean divergence estimate: it combines sequencing error, the
sample's heterozygosity, divergence of the sample's population from the
reference individual, and mis-mapping (including MQ0 reads in repeats and
contaminant reads that happen to align). With one shared reference it is
useful comparatively across samples; absolute values should not be reported
as divergence. There is no `MPC` (mismatch-per-cycle) section in these files,
so sequencing error cannot be separated by position.

One pattern for review: the sample with the lowest mapping rate (`...936`,
16.7%) also has the lowest error rate (1.15%). This is consistent with only
the most reference-like reads mapping, but it is a hypothesis, not a finding.

#### Other sample-level metrics available in these reports

| Metric | Source | Observed | Why it matters |
| --- | --- | --- | --- |
| Mapping rate (`reads mapped` / `sequences`) | samtools SN | 16.7-98.8%; 7 of 22 below 90% | Strongest signal in this cohort. Low values suggest non-target DNA or contamination and distort every all-reads denominator. Needs review, not automatic exclusion. |
| Properly paired % | samtools SN | 16.4-96.3%, tracks mapping rate | Little extra information here; useful when it diverges from mapping rate. |
| Insert size mean / SD | samtools SN (`IS` section for full distribution); fastp peak | Mean 271-665; SD splits into about 160-180 versus about 790-940 | Library or batch structure. Check whether the high-SD group reflects outlier pairs. Record as a batch covariate for later confounding checks. |
| MQ0 reads / mapped reads | samtools SN | 6.7-15.9% | Repeat and mappability burden; informs the MAPQ policy for accessibility masks. Per-sample outliers can flag contamination or repeat expansions. |
| Pairs on different chromosomes | samtools SN | 0.5-0.9% of pairs | Chimera or structural signal; unremarkable here. |
| GC-depth curve | samtools `GCD` | 30 rows per sample | Per-sample GC bias; explains coverage non-uniformity in review plots. |
| Read GC content | samtools `GCF`/`GCL`; fastp `gc_content` (about 31% for `...923`) | Available for all samples | Cross-sample comparison is a strong contamination indicator, complementary to mapping rate. |
| Raw read count, Q30 rate, adapter trimming | fastp JSON (per lane) | Available | Pre-alignment yield and base quality; explains low coverage that is not a mapping problem. |
| Per-contig mean depth | mosdepth summary | 16 kb contig `OY974085.1` at about 2043x versus 48.6x total in `...939` | Likely organelle; organelle:nuclear ratio is a sample-level metric. Sex-chromosome ratios become available once the reference inventory (D-011) annotates them. |

Out of scope for the pipeline but a natural follow-up when mapping rate is
low: taxonomic screening of unmapped reads.

#### Verification before reuse

- Recover the Sarek version and the exact mosdepth, `samtools stats` and
  `MarkDuplicates` arguments (flag filters, MAPQ threshold, pixel distance,
  tool versions; the metrics header does not record the GATK/Picard version).
- Confirm whether `samtools stats` counts include duplicate-flagged and MQ0
  reads in `bases mapped (cigar)` and `mismatches`.
- Check the `IS` distributions behind the high-SD insert-size group.
- Decide which denominators each reported ratio uses and label them in the
  QC tables; do not present samtools and Picard duplication side by side
  without the denominator.

Open questions include the reference scope, median convention, sufficient
precision, other coverage cutoffs, and which genomic-window summaries are
needed. Coverage thresholds for exclusion and the construction of accessibility
masks remain separate decisions.

### Joint HaplotypeCaller variant reports

The supplied joint-call reports consist of one `bcftools stats` file and
VCFtools `FILTER.summary`, `TsTv.count` and `TsTv.qual` files. They describe
the joint HaplotypeCaller VCF, not the single-sample calls in the other
caller directories. Those single-sample results might support a later
technical benchmark, but are not equivalent population call sets.

The bcftools report records version 1.23.1 and the command `bcftools stats
joint_germline.vcf.gz`. The VCFtools version, exact commands, Sarek version
and complete report provenance remain to be recovered. Check input identity,
reference scope and processing stage before reusing the reports or comparing
them with regenerated outputs.

#### Observed cohort summaries

The joint VCF contains 22 samples and 6,779,622 records; bcftools reports
5,389,402 SNP-containing and 1,487,734 indel-containing records. These
categories can overlap, so their counts must not be added as independent
records. There are 704,975 multiallelic records (10.4%) and no reference-only
records. The FILTER summary contains only `FILTER=.`; this is not `PASS` and
does not establish that downstream filters were applied.

| Report | Observation | Interpretation |
| --- | --- | --- |
| bcftools `TSTV` | 0.92 across ALT alleles; 0.94 for first ALT | Cohort-level variant QC baseline, not a universal biological benchmark. |
| VCFtools `FILTER.summary` | Ti/Tv 0.938 in the `.` category | Uses a different reported count from bcftools; match allele and site definitions before comparison. |
| VCFtools `TsTv.count` | Biallelic SNP Ti/Tv is 0.879 at ALT count 1 and about 1 at many higher counts | Investigate rare-call quality, but differences can have biological and technical explanations. ALT count is not frequency when called sample counts vary. |
| VCFtools `TsTv.qual` | For biallelic SNPs above the reported thresholds, Ti/Tv is about 0.950 at QUAL 50 and 0.969 at QUAL 1,000 | A diagnostic of quality-dependent patterns, not a basis by itself for choosing a QUAL cutoff. QUAL also depends on cohort evidence. |

These are descriptive observations, not exclusion thresholds. Ti/Tv varies
with species, sequence context and call-set composition as well as errors;
do not apply a human benchmark to this dataset. The VCFtools Ti/Tv-by-count
and Ti/Tv-by-quality reports use biallelic SNPs. Undefined ratios appear as
`-nan`, and quality-table counts can be rounded in scientific notation.

#### Suitability for project QC

- **Cohort baseline:** Reuse the bcftools summaries where input identity and
  scope match, retaining the command and filter stage. Recompute after
  reviewed sample or site changes. The VCFtools Ti/Tv curves are useful
  secondary diagnostics for rare-call and filtering sensitivity.
- **Depth:** The supplied bcftools command did not request per-sample
  statistics; its genotype-depth columns are zero by construction, not
  evidence of zero coverage. The site-depth histogram puts 97.5% of records
  in its `>500` bin, so it has little resolution for this joint call set.
  Site depth aggregates evidence across samples and is not per-sample
  alignment coverage.
- **Missing project QC:** These reports do not provide the per-sample
  missingness, genotype depth and quality, heterozygosity and rare-variant
  summaries needed for review. Evaluate their definitions, genotype and
  site filters, and suitable tools separately; bcftools and VCFtools are
  candidates, not yet validated selections.
- **Callability:** A variants-only VCF and summaries restricted to its
  records cannot establish invariant-site callability or effective
  denominators for genome-wide diversity.

## Variant-site QC and evidence for callability masks

**Status:** Scope a descriptive baseline for all emitted records in the
joint call set. GATK's generic hard filters are reference lines for review,
not adopted filters. No new extraction, threshold assessment or tool
benchmark has been performed here; threshold choice, downstream propagation
and mask construction remain open.

In the [planned pipeline](project-outline.md#human-review-and-interpretation),
this baseline belongs to automated QC before interactive review. Its
per-statistic tables and plots are review evidence, not a filtered callset or
a callability mask. This extends the requirements-led evaluation in
[D-010](decision-log.md#d-010-requirements-led-tool-evaluation); it does not
select a tool or change the stage boundaries in
[D-009](decision-log.md#d-009-iterative-analysis-stages-and-requirements).

### Scope and interpretation

The target includes novel taxa without curated truth sets or functional
annotations. GATK's [hard-filtering guidance](https://gatk.broadinstitute.org/hc/en-us/articles/360035890471-Hard-filtering-germline-short-variants)
is therefore a practical starting point for the current HaplotypeCaller
joint calls, rather than a validated quality model. VQSR normally needs
suitable training resources; distributions alone cannot identify true and
false calls or establish sensitivity and specificity. No gene annotation or
known-variant database is required for the proposed baseline.

Use the complete joint VCF, all samples and all input contigs for the first
baseline; retain its existing FILTER states, including `.`. This means all
records actually supplied, not sequences absent from an upstream-restricted
VCF. It does not override the pipeline's configurable analysis regions:
where a selected sequence set is also summarized, identify it separately and
retain its own counts. A site here is one original VCF record, not an ALT
allele or a genomic base. Report separate
biallelic SNP, multiallelic SNP and indel-only distributions, with mixed,
symbolic or other records explicitly counted separately. Define the precise
classification and account for every input record. Do not assign a mixed
record both SNP and indel cutoffs without a separately justified policy.
Record-level INFO annotations generally combine evidence across alleles:
splitting a multiallelic record and repeating those values does not make
them allele-specific. No record class is discarded by this comparison.

Summaries cover **emitted variant records**, including their observed site
depths, not all reference positions. They cannot establish invariant-site
callability or a genome-wide accessibility mask. Regions with no records
are not necessarily low quality or callable. The supplied VCF is unfiltered
(`FILTER=.`), has 6,779,622 records and 22 samples, and contains substantial
multiallelic content; the joint-call report above and the
[separate MQ inspection](#inspection-of-supplied-gatk-outputs) provide
partial baselines, not a complete annotation assessment.

### Annotations to examine

The following comparisons reproduce the directions and strict inequalities in
GATK's [generic recommendations](https://gatk.broadinstitute.org/hc/en-us/articles/360037499012-I-am-unable-to-use-VQSR-recalibration-to-filter-variants).
A dash means that source does not recommend that annotation for that class,
not that the metric is unavailable or unimportant. Values exactly equal to a
reference line do not match its expression.

| Site annotation | Evidence described | SNP reference line | Indel reference line |
| --- | --- | --- | --- |
| `QD` | Variant confidence normalized by depth of samples contributing variant evidence | `< 2.0` | `< 2.0` |
| `FS` | Fisher-test measure of strand bias | `> 60.0` | `> 200.0` |
| `SOR` | Alternative strand-bias measure | `> 3.0` | `> 10.0` |
| `MQ` | RMS read mapping quality at the site | `< 40.0` | — |
| `MQRankSum` | Relative mapping qualities of ALT- and REF-supporting reads | `< -12.5` | — |
| `ReadPosRankSum` | Relative read positions of ALT- and REF-supporting reads | `< -8.0` | `< -20.0` |
| `InbreedingCoeff` | Cohort-level departure from expected genotype proportions | — | `< -0.8` |

GATK notes that `InbreedingCoeff` requires at least 10 samples; inspect
whether it is present and meaningful for each record, not just the total
cohort size. Population structure, relatedness and ploidy complicate its
interpretation in this setting. Rank-sum annotations can be absent when
suitable REF- and ALT-supporting evidence is insufficient. Missing values
are unavailable, not zero or passing. Check field headers, caller version
and definitions before applying these lines to any other caller.

Also summarize site `QUAL`, `INFO/DP`, and genotype missingness as
complementary diagnostics, without implying GATK recommends a generic cutoff
for them here. `QUAL` is site confidence, not genotype GQ; `INFO/DP` is
caller-defined pooled site evidence, not median sample coverage or
necessarily the sum of FORMAT/DP. Record the actual header definition.
For missingness, count missing and partially missing GTs among eligible
samples and retain numerator and denominator; make ploidy and eligibility
explicit. An absent GT is not a reference call, and a zero denominator is
undefined. Subsetting samples does not automatically make existing
caller-produced INFO annotations describe the subset.

### Baseline outputs and depth investigation

For each annotation and record class, report eligible records, present,
missing and invalid/non-finite values, and the denominator used for every
summary. Plot full-range counts or empirical cumulative distributions,
plus readable tail views with any truncation or transformation stated.
Overlay applicable GATK reference lines; report both the number and
percentage on the matching side among records with a usable value, alongside
the number unavailable. Record per-annotation overlaps or combinations
separately rather than adding failure counts as if they were disjoint.
Keep existing FILTER states visible; a reference-line comparison is not a
new FILTER assignment. Distinguish counts from normalized densities.

The candidate pipeline output is an inspectable per-statistic table with
scope, counts, denominators, missing-value handling and provenance, plus
plots rendered from those summaries for QC review. Preserve input and sample
identity, caller and tool versions, configuration and reference scope;
the exact table schema, storage and plotting interface remain open. No
population labels are required. If a field or metric is unavailable, report
that explicitly without making the whole baseline look successful for that
metric.

For `INFO/DP`, inspect an adequately resolved distribution, empirical
quantiles and both tails; the existing `bcftools stats` depth histogram has
97.5% of records in its `>500` bin and cannot resolve this cohort's shape.
The 5th/95th or 10th/90th percentiles can illustrate tail sizes, not label
those proportions as erroneous or mandate their exclusion. State the
quantile convention and how ties affect observed tail counts. A normal fit
is at most an exploratory comparison: check skew, multimodality and fit
against the empirical distribution before interpreting it. Pooled depth
depends on sample number, coverage, caller and genomic composition; repeated
sequence or copy-number variation may contribute high-depth tails. GATK
discusses a dataset-specific upper depth filter for whole genomes, but its
guidance is not a universal 5% or 10% rule and warns against transferring
the same approach to exome capture.

Compare distributions by record class and, where useful, contig and called
allele-count or missingness bins, with counts and defined bin denominators.
Consider paired views such as DP versus QD or MQ to expose relationships
hidden by pooled plots. Interpret differences as hypotheses, not proof of
artifacts: biological composition, chromosome type, cohort structure and
calling behavior also change these distributions. Ti/Tv may be a
complementary SNP diagnostic, but is not a truth set or a universal taxon
benchmark.

### Extraction candidates and bounded evaluation

| Candidate | Contribution | Checks before selection |
| --- | --- | --- |
| [GATK VariantsToTable](https://gatk.broadinstitute.org/hc/en-us/articles/54698706144667-VariantsToTable) | Extract named site fields into a plotting table; its documented default retains `PASS` and `.` records. | Include filtered records explicitly when present; check missing-field representation, version, record classification and output size. Avoid splitting records for the primary record-level baseline. |
| [bcftools query](https://samtools.github.io/bcftools/howtos/query.html) plus a streaming summarizer | Extract VCF fields and compute histograms, quantiles, completeness and GT missingness; bcftools is already used in the supplied report. | Verify header-defined field types, missing values, ploidy, record classifications and any streaming/quantile approximation. A custom summarizer must define and test each denominator. |
| Existing `bcftools stats` report and separate MQ inspection | Reuse record counts, Ti/Tv and previously inspected MQ observations where provenance matches. | Insufficient for the requested annotation distributions and depth resolution; do not treat genotype-depth zeros from the existing stats command as zero coverage. |

Before selecting a tool, inspect header declarations and completeness across
the whole file, preserving chromosome, position, REF, ALT and FILTER along
with the relevant values and provenance. Compare candidates on a small
fixture containing missing annotations, FILTER states, exact cutoff values,
multiallelic and mixed records, partial GTs and duplicate coordinates;
reconcile record counts and a few independently checked quantiles and tail
counts. Then benchmark a representative subset and a full streaming pass for
runtime, memory and output size, and confirm the existing MQ counts against
the separate inspection. Keep raw values or sufficient reproducible summaries
and the input identity, caller and tool versions, commands, cohort and
reference scope. Report unsupported or absent annotations explicitly.
Evaluate scalability against the project's typical 20-100-sample cohorts and
larger cohorts, where representative inputs are available; the supplied
22-sample dataset alone does not establish support across the target envelope.

This evaluation does not decide which quality cutoffs to apply, whether to
remove sites, or how site evidence combines with invariant-site callability
evidence. The [shared view contract](variant-qc-views.md) records how a
defined variant selection connects to sample QC; quality policies and
downstream use remain open. If samples are later excluded, distinguish statistics
recomputed from the selected genotypes from original joint-call INFO values;
do not relabel the latter as recomputed evidence. How such changes affect
later results remains part of the deferred interaction design.

## Per-sample genotype QC metrics

**Provisional direction:** Compare `bcftools stats -s -` plus a streaming
FORMAT-field summarizer against PLINK 2 and VCFtools on a controlled fixture
and a representative subset. Reuse an existing tool's output where its
definitions match; do not assume any one report supplies all the requested
metrics. A streaming VCF/BCF reader such as cyvcf2 is a candidate for
DP/GQ and allele-balance distributions and any precisely defined counts not
otherwise available. This is not yet a dependency or tool selection.

The supplied joint VCF is a useful test input: its header declares `GT`,
`DP`, `GQ` and `AD`, and the compressed file is approximately 1.5 GB.
Inspection of an early record also found a missing GT with non-missing DP
and GQ. Field declarations do not establish completeness across records or
samples; the distinction matters when choosing denominators. The existing
joint report did not request sample statistics. The VCF has 22 samples and
substantial multiallelic content, while future datasets may contain
thousands of samples. No runtime or memory benchmark is available.

### Input validation strategy

The optimal starting validator is the EBI/EVA
[VCF validation suite](https://github.com/EBIvariation/vcf-validator),
because it provides both the basic VCF standards checks and publication-
oriented EVA compatibility. It checks lexical, syntactic and semantic
consistency and includes a separate assembly checker against a reference
FASTA. Enable evidence requirements and the GenBank contig requirement for
EVA-preparation runs where applicable. A known assembly and assembly-report
mapping are required; publication-readiness must not be inferred from a
filename or accession string.

Use the suite as the standards/submission layer, not as the only
production check:

- run bcftools for independent parsing, compressed/indexed access,
  coordinate ordering and structural summaries;
- run GATK `ValidateVariants` when the input was produced by GATK, for
  GATK-aware and reference-aware strict checks;
- keep project-specific production validation in a small typed contract
  validator for sequence configuration, diploid GT representation, required
  FORMAT fields, duplicate keys and shared SNP positions.

This is preferable to developing a broad VCF parser or standards engine.
Custom code should validate the project's scientific and operational
contract, while invoking established tools for format, reference and
submission rules. The first implementation should preserve separate
pass/warn/fail results for standards validation, assembly validation,
index/structural parsing and project-policy checks.

### Definitions for a comparable first review

These are proposed definitions to test, not exclusion thresholds or final
filter decisions. Apply them to an explicitly identified sample set and
record set, and retain counts as well as ratios. The working primary
missingness input and its denominator are specified in the
[raw biallelic-SNP view](variant-qc-views.md#initial-view-raw-diploid-biallelic-snps).

| Metric | Proposed review summary | Important limitations |
| --- | --- | --- |
| Missingness | Missing or partially missing diploid GTs divided by eligible records, per sample; also retain the numerator and denominator. Report raw and genotype-filtered missingness separately. | Site selection, ploidy and treatment of partial calls affect the result. A variants-only record denominator is not the fraction of the genome uncallable. A zero denominator is undefined. |
| Genotype depth | For each sample, summarize FORMAT/DP among fully called genotypes at eligible records: usable, missing and invalid counts, distribution or quantiles and fractions below selectable cutoffs. Summarize DP for missing GTs separately. | DP is caller-specific read evidence at emitted variant records, not genome-wide alignment depth. A mean alone can hide tails. Report unavailable values rather than treating them as zero. |
| Genotype quality | For each sample, independently summarize FORMAT/GQ among fully called genotypes at eligible records: usable, missing and invalid counts, distribution or quantiles and fractions below selectable cutoffs. Summarize GQ for missing GTs separately. | GQ is genotype confidence, not site QUAL or base quality; GATK documents a GQ cap of 99. Interpret values at missing GTs separately and in the caller's context. |
| Allele balance | On the raw biallelic-SNP view, summarize `AD_alt / (AD_ref + AD_alt)` per fully called diploid heterozygous genotype with usable FORMAT/AD. Retain eligible, usable and missing/invalid/undefined counts. | Each genotype contributes one fraction, not a pooled read count. Missing, malformed or zero-sum AD is unavailable, not zero balance. AD and DP can differ; multiallelic `1/2` needs a separately defined measure. |
| Heterozygosity | On the same raw view, count fully called heterozygous genotypes divided by fully called diploid genotypes. Retain eligible, missing, called and heterozygous counts; an empty called denominator is undefined. | This is heterozygosity *among selected variant records*, not per-base nucleotide diversity. SNP-only and all-variant summaries differ. A heterozygote/non-reference-homozygote ratio has a different denominator and is undefined when the latter count is zero. |
| Rare variants | Report cohort-recomputed ALT singleton-carrier counts and private doubletons, with per-sample eligible/called genotype counts and per-site called allele numbers. Treat this as a secondary, cohort-relative diagnostic rather than a standalone quality call. | ALT singletons are not necessarily true private variation, and may be false calls or sample-specific discovery. Missingness and cohort membership change singleton status. The count is sparse and highly sensitive to sample size, population structure and calling error; no universal threshold or contamination interpretation is justified. |

For a reproducible initial comparison, use a defined diploid chromosome set
and an explicitly selected biallelic SNP record set; assess multiallelic
and indel summaries separately. This is a comparison scope, not a decision
to discard other variants from downstream analysis. Specify normalization,
duplicate records, region overlap, phased calls and the handling of partial
or non-diploid GTs before computing. Validate ploidy rather than silently
coercing it. `FILTER=.` in this input means unfiltered, not `PASS`; don't
use a PASS-only selection as if it represented the supplied data.

For the primary DP and GQ summaries, consume the same
[raw biallelic-SNP view](variant-qc-views.md#initial-view-raw-diploid-biallelic-snps)
as missingness, with no additional site-quality or genotype mask. Calculate
DP and GQ independently: a called genotype with usable DP but missing GQ
still contributes to DP, and vice versa. A zero value is not a missing
field. Keep called and missing-GT groups, field-specific usable, missing and
invalid counts, and their denominators separate. A missing GT can still
have DP or GQ in this input.

DP and GQ are related but answer different questions; their computation may
share a VCF pass without making them one metric or requiring separate
workflow jobs. Do not mask by DP or GQ before their primary summaries: this
would hide the tails being evaluated. A separately identified
site-quality-selected view can later provide a sensitivity comparison
alongside the raw view. Its policy is not yet selected. A DP-versus-GQ view
may help interpret their relationship, but requires paired summaries or a
rescan; independent marginal histograms cannot reconstruct it.

For allele balance and heterozygosity, likewise use the raw view without
additional site-quality, DP, GQ, AD-support or allele-balance masking.
Their eligibility differs: allele balance is conditional on a called
heterozygote and usable AD, while heterozygosity uses all fully called
diploid genotypes in its denominator. They are separate metrics and may
share a computation pass. Retain the raw results when later comparing a
reviewed site-quality or genotype-masked view; no such policy is selected
here. Report how many genotypes and records each view retains so a change in
the fraction is not mistaken for evidence of improved accuracy.

For post-filter summaries, explicitly decide which site filters are applied
and which genotype-level DP/GQ/other failures become missing, including
what happens when a field is absent. Calculate missingness over the
pre-genotype-mask eligible records so failed genotypes do not disappear
from its denominator. Show unmasked DP/GQ as well: summarizing only calls
that passed a DP/GQ cutoff conceals the filtered tail. Recompute cohort
allele counts from the selected, masked GTs rather than trusting stale INFO
AC/AN after exclusions; retain per-site called allele counts to interpret
rare calls. Record whether ALT and reference alleles, or sites, are counted.
Even without sample exclusions, changing the genotype mask can change which
alleles are singletons.

Allele balance around 0.5 is a useful diploid heterozygote reference, not a
universal pass criterion. Low read support widens the expected distribution;
mapping/reference bias, local sequence, genotyping and site selection can
also affect it. Even the raw summary is conditional on which genotypes the
caller labelled heterozygous. Compare distributions and support across
samples, including raw and filtered views, rather than diagnosing
contamination from an imbalance alone. Record any later minimum AD support,
its effect on the denominator, and genotype/site filters. AD is
caller-specific: GATK notes that uninformative reads may contribute to DP
but not AD. Do not divide ALT AD by DP or substitute one for the other. The
inspected header declares AD, but its availability and values across the
full input still need verification.

### Candidate comparison

| Candidate | Relevant documented output | Fit and caveats |
| --- | --- | --- |
| **bcftools stats** | `-s -` enables all-sample statistics. Its section-tagged text includes per-sample counts, average depth, singleton and missing counts; site and cohort summaries are also available. | Natural baseline for the supplied BCF/VCF and a compact, machine-readable starting point. PSC reference/heterozygote/homozygote counts are SNP-specific, not counts across all records; indels have separate statistics. It is not a complete per-sample GQ or DP distribution. Verify depth, missing and singleton denominators, multiallelic and filtered-genotype behavior for the exact version before mapping fields into the proposed table. |
| **VCFtools** | `--missing-indv` produces `.imiss`, `--depth` per-individual mean depth, `--geno-depth` per-genotype depth, `--het` an inbreeding-oriented summary, and `--singletons` identifies singleton and private-doubleton locations and individuals. | Familiar tabular, independently useful comparison, including rare-call locations. Mean depth alone is insufficient for tail review; `.gdepth` can be very large and GQ summaries need another route. Check each option's supported alleles, filters, denominators and singleton definition; its reported private doubletons are not singletons. Multiple passes and conversion/aggregation may be needed. |
| **PLINK 2** | `--missing` produces sample missingness, `--sample-counts` per-sample variant counts, and `--het` observed/expected counts and an inbreeding estimate. | Strong complement if already used for PCA and relatedness, with compact outputs. It does not replace a FORMAT DP/GQ distribution from the original VCF. Import, sample IDs, non-model chromosome handling, variant representation and filtering need validation. `--het` and a simple observed heterozygote fraction answer different questions; check its eligible variants and allele-frequency assumptions. PLINK documents different treatment of `1/2` counts from bcftools. |
| **Streaming VCF/BCF reader**, e.g. cyvcf2 | Exposes GT and per-sample FORMAT arrays, including AD, for a custom single-pass aggregator. | Flexible enough to retain exact defined counts and bounded per-sample DP/GQ and allele-balance histograms, but scientific definitions, AD indexing and missing sentinels, ploidy, multiallelic cases and tests become our responsibility. Cyvcf2 defaults to classifying partial calls such as `0/.` as heterozygous; use and test strict missingness if it is chosen. A streaming design avoids retaining the full genotype matrix but still needs measured performance at larger sample counts. |
| **Hail `sample_qc`** | Provides sample call rate, genotype/variant counts and, when available, DP and GQ summary statistics. | Broad integrated alternative, but its exact allele, entry-filter and denominator semantics still need comparison. Distributed infrastructure and operational overhead are not justified by documentation alone for the typical 20-100-sample cohort. Reconsider only if measured scale warrants it; thousands of samples do not automatically require Hail. |

Existing tools can report statistics with similarly named but different
units and scopes. In particular, do not equate bcftools SNP-only PSC
heterozygote counts, PLINK's variant counts, VCFtools singleton records and
the proposed allele-based rare count without a controlled comparison.
Expected heterozygosity or inbreeding coefficients add assumptions about
allele frequencies, structure and marker selection; they are optional
additional analyses, not substitutes for observed counts.

None of the standard reports listed above has yet been established to
produce the proposed per-sample allele-balance distribution. The streaming
summarizer is therefore the leading candidate for a spike, not a validated
implementation; compare its output with hand calculations.

### Outputs for interactive QC

Generate a sample-keyed, machine-readable table with metric values, raw
counts, denominators and missing/undefined reasons, linked to the sample
manifest. Preserve the exact input identity, sample set, reference/contig
scope, variant representation, genotype and site filters, tool versions
and commands. Keep stable sample IDs and distinguish analysis runs.

The interactive report is the evidence and configuration-preparation stage
before downstream biological analyses, not only a collection of
independent plots. For each sample, make it possible to evaluate
missingness, genotype DP/GQ, allele balance, heterozygosity and rare-variant
burden alongside alignment coverage, mapping rate and other read-level QC;
site-quality distributions and pooled variant coverage on the same resolved
record set; and, when motivated, PCA, sex-calling, relatedness and
contamination evidence. Preserve the analysis scope and denominator used by
every linked result.

The report should support joint review of, for example, a high-missingness
or low-GQ sample against the variant sites and site-quality bands carrying
that signal, an unusual rare-variant burden against carrier-site evidence,
and a coverage or mapping pattern against sample and sequence coverage.
Cross-metric joins must use stable sample IDs and explicit metric-specific
eligibility; a shared sample ID does not imply that the metrics used the same
marker set, mask or called-genotype denominator.

The first review output is an interactive evidence report, not an approved
or automatic exclusion, population assignment or downstream rerun system.
It should distinguish candidate flags, proposed sample exclusions, genotype
and site masks, sequence or interval exclusions, population or batch
assignments, and analysis-specific settings. Retain exact threshold or
predicate candidates, source rationale and provenance, but do not infer
approval from report interactions. A machine-readable review-decision format
is deferred until representative report results and post-QC analysis scope
are known. It may later link approved settings to affected views and analyses.

The downstream stage must consume the approved record and reproduce:

- exact input and reference identities, sample and sequence scope;
- raw and resolved/sensitivity view IDs and their record/genotype counts;
- site and genotype predicates and missing-value behavior;
- sample exclusions and any optional population assignments;
- rederived cohort allele counts and denominators after exclusions or masking;
- tool versions and effective configuration.

Never infer a downstream threshold from a single distribution percentile,
outlier flag or biological cluster. Retain the pre-review state and both raw
and selected results. If PCA, sex inference or relatedness motivates a
sample decision, link it to the underlying evidence and recompute affected
analyses rather than silently changing a marker panel or population label.

Keep metric computation and plotting in separate modules. Computation
produces reusable tables and distribution summaries; the interactive QC
renderer consumes those outputs rather than embedding calculations in plots.
This boundary does not require one workflow job per metric. Changing only a
display setting should not require recomputation; changing a view or a
statistical definition does. The precise module and output formats remain
open.

For review, join these summaries to existing alignment metrics and
available batch/population metadata. Offer sortable distributions and
sample-linked views of missingness, DP/GQ tails, allele balance,
heterozygosity and rare counts, with denominators and filter context visible.
Examine associations with depth, mapping, missingness and batch rather than
applying a universal cutoff or treating biological population differences as
failures. Where supported, retain per-sample DP/GQ and allele-balance
histograms and their bin edges, missing counts and overflow bins; fixed bins
only answer thresholds at their boundaries. Arbitrary threshold changes,
different site masks or drill-down to individual rare calls require retained
finer-grained data or a recomputation, not interpolation presented as exact.

Excluding samples or changing genotype/site filters requires regenerating
affected summaries; rare counts must be recomputed for the new cohort.
Keep earlier results and review decisions distinguishable, and expose
stale results until recomputation completes. Per-sample histograms and
tables are small compared with a sample-by-record matrix, but their actual
size, full-scan latency and the feasibility of interactive recomputation
must be measured. Interactive review need not mean rescanning the VCF on
every UI action.

### Bounded validation before selection

1. Construct a tiny VCF with hand-calculated expected results: complete and
   partial missing GTs, missing DP/GQ with and without a called GT, low
   values and filter failures, `1/2`, an indel, ALT singleton, private
   doubleton and a rare reference allele. Include empty denominators and
   invalid/non-diploid calls. Include heterozygotes with balanced and
   imbalanced AD, missing or malformed AD, zero AD sum, low support and
   DP different from the AD sum. Check raw and masked summaries
   independently, including support thresholds and undefined denominators.
2. Compare candidate outputs on matching biallelic SNP records and sample
   sets, documenting every discrepancy in counts, denominators, missingness
   and allele definitions. Test multiallelic handling separately, including
   whether splitting changes counts. Verify sample and contig identifiers.
3. Run a small representative region of the supplied joint VCF, including
   missing and multiallelic records, then measure full-file runtime, peak
   memory and output size if the subset is correct. Capture versions,
   commands and resource settings; assess a larger-sample representative
   input before claiming suitability at thousands of samples.
4. Repeat with one sample excluded and a genotype mask changed. Verify
   recalculated AC/AN and singleton counts, retained denominators, and
   that a review table can be joined to the alignment reports without
   losing or duplicating samples. Decide which metrics and histograms to
   retain only after this spike.

### Rare-variant burden evaluation

A rare-variant summary is not a direct measure of sample contamination,
coverage, genotype accuracy or relatedness. It asks whether a sample carries
an unusual number or fraction of alleles that are rare in the current cohort,
after an explicitly resolved view and genotype policy. It is therefore
cohort-relative and can identify a sample for triangulation, but it cannot
establish why the sample is unusual.

The primary first implementation should be the number of ALT singletons
carried by each sample on the [raw diploid biallelic-SNP view](variant-qc-views.md#initial-view-raw-diploid-biallelic-snps),
with a clear distinction between a singleton record and a singleton allele:

- Count a site as singleton ALT evidence when its cohort-recomputed `AC` for
  that ALT is exactly 1 among fully called diploid genotypes.
- Assign that allele to the sample carrying the sole copy. A heterozygous call
  contributes one allele; a homozygous call cannot occur for an ordinary
  biallelic singleton under exact AC=1.
- Retain the site's called-allele number (`AN`) and the sample's eligible,
  called and missing genotype counts for the same view.
- Optionally report private doubletons separately: the sample carries both
  copies at a site and the cohort recomputed `AC` is exactly 2. This is a
  separate count, not an additional singleton.
- Keep ALT and reference/ancestral burden separate unless a deliberately
  defined folded or alternate-allele measure is reported. Record whether the
  statistic counts alleles, heterozygous sites or homozygous private sites.

Compute these counts after every sample exclusion and genotype mask change;
the original joint-call `AC/AF/AN` fields are not automatically the new
cohort evidence. Missing calls change `AN` and can turn an absent copy into
an apparent singleton even before a site-quality filter. A record must not
be dropped only because it is rare: rare status is an observation derived
from the cohort, not a filter.

#### Utility compared with other scoped QC outputs

| Question | What rare-variant burden can add | What a more direct output already does better |
| --- | --- | --- |
| Is a sample missing many calls? | It can expose a shift in apparent unique or private variation caused by differential missingness or discovery. | Missingness directly measures missing GTs and is a preferable primary denominator and causality check. |
| Is read or genotype evidence weak? | It can flag a sample disproportionately represented among cohort-rare ALT calls, especially false calls concentrated in a sample. | DP/GQ distributions and allele balance directly describe the evidence and support of that sample's calls. |
| Is mapping or callability poor? | A new cluster of rare calls or a high private burden can accompany poor caller performance, but has many biological explanations. | Mapping rate, alignment depth, missingness and variant-site annotations provide more direct alignment or call evidence. |
| Is a sample genetically isolated or highly private? | It provides a simple, coarse cohort-relative private-variation summary. | Relatedness and PCA are more suitable for population structure and identity, though they need matched marker policies and sufficient cohorts. |
| Is a sample contaminated? | It can provide a weak, indirect supporting signal if an unusual rare-allele pattern persists across QC views. | Heterozygote allele balance and homozygous-ALT reference-read burden, where calibrated, are more directly sample-specific; read-level VerifyBamID2 is stronger if a suitable panel exists. |
| Is a cohort allele frequency stable? | Cohort SFS counts show the joint distribution at low frequencies, including the doubleton and broader tail. | The spectrum is cohort-level and cannot localize an outlier to a sample. |

The strongest reasonable benefit is **localization**: a small, inexpensive
per-sample rare-call burden summary can indicate where to inspect when
another metric already looks unusual. It can also provide a compact record
of sample-specific residual variation after missingness and genotype-quality
review. It is weak as an independent QC screen because it is sparse, discrete
and sensitive to every sample added or removed.

#### Raw baseline and quality/coverage sensitivity views

Do not add per-site or per-genotype quality and coverage filters to the
default biallelic-SNP view. The default view has a representation and
sequence policy, and is intentionally unmasked by site `QUAL/FILTER`,
FORMAT `DP/GQ/AD`, genotype mask or alignment coverage. It provides a
comparable denominator for missingness, DP/GQ, allele balance,
heterozygosity and rare-variant burden. Applying quality criteria to that
shared view would make the raw distributions disappear and would make
evidence-dependent QC dependent on thresholds before their effects are known.

Rare-variant evaluation does benefit from one or more separately identified
quality/coverage-selected sensitivity views. A per-site view may remove sites
by defined `QUAL`, existing `FILTER`, GATK or custom site annotations, or
excess/low depth at the record level. It should not relabel an existing
`FILTER=.` or an unavailable annotation as passing. A per-genotype view may
convert genotypes failing DP, GQ, AD support or allele-balance criteria to
missing rather than removing their source records. Per-sample coverage masks
derived from alignment data or gVCF reference blocks answer callability but
are generally different from FORMAT DP and must not be substituted for it.

Keep the raw and selected views distinct and report for each sample:

- source record count and eligible genotype count;
- called, missing and newly masked genotype counts;
- recomputed cohort `AC`, `AN` and singleton/private-doubleton counts;
- exact site and genotype predicates, threshold comparisons and missing-value
  behavior;
- whether all records remain in missingness denominators or failed genotypes
  become missing before recomputation.

This is a sensitivity comparison, not a requirement to define the “best”
mask first. At minimum, compare an unmasked view with a documented
site-quality-selected view and, if aligned coverage or gVCFs are available,
a callability-selected view. A FORMAT DP/GQ mask is a genotype policy in
another sensitivity view, not an adjustment to the default raw view.
Unfiltered ALT singletons and filtered calls may be different evidence:
their persistence across policies is more informative than agreement with
one preselected threshold.

Do not interpret a lower singleton count after filtering as improvement
without checking whether masking removed real private variation or simply
changed `AN` and missingness. Likewise, do not compare counts normalized by
different called-allele denominators or combine site-filtered and
genotype-filtered counts. Escalate an apparent rare-variant excess only when
carrier sites also show a coherent pattern in direct QC evidence and remain
unusual under the agreed sensitivity views.

The weakest inference is a universal "high rare burden means contamination"
or "low rare burden means good quality" rule. Low burden can reflect low
diversity, relatedness, low detection power, a common-origin sample set,
or exclusion by filtering. High burden can reflect genuine private variation,
population structure, low depth, a batch effect, reference bias, an overly
lenient callset, or missingness. In a 20-100-sample cohort, one or few
singletons can be several percent of a sample's count but are not statistically
extraordinary without an explicitly selected null or empirical distribution.
With only a handful of samples, singleton status is often equivalent to
membership rather than rarity: it should not be plotted as a sensitive
continuous score.

#### Small-cohort and denominator safeguards

Do not report only a per-sample singleton count. Also retain:

- number of fully and partially called diploid genotypes;
- number of usable and missing genotypes for the chosen view;
- sum of called allele copies (`AN`) or called genotype denominator;
- normalized count, for example singleton alleles divided by eligible called
  ALT alleles or fully called diploid genotypes, with the chosen denominator
  visible;
- private doubleton count and the number of carrier sites;
- sample set and cohort size; reanalyse status after any leave-one-out or
  sample-exclusion sensitivity check.

A normalized count can hide as much as it reveals: a sample with few called
genotypes may have a high fraction despite a small absolute count, and a
sample with many called genotypes may contribute a large absolute count
despite a low fraction. Keep absolute and normalized outputs, and mark
extreme values as sparse evidence rather than automatically classifying
them. Bootstrap-style resampling or model-based nulls should not be defaulted
in at cohort sizes too small to estimate the relevant background.

For the first release, rare variants should be **secondary supporting QC**:
produce reproducible cohort-size, cohort-membership and denominator tables;
offer linked carrier-site review; compare sensitivity across an unmasked and
a documented quality-selected view; and never convert a tail value into an
automatic exclusion or contamination estimate. Escalate rare counts to action
only when joint review shows concordant direct evidence such as missingness,
low GQ/DP, allele imbalance, mapping loss or identity/relatedness conflict.

## Relatedness and duplicate-sample evaluation

**Provisional module boundary:** Keep this separate from per-sample
genotype summaries. Its primary outputs are *pairs* of samples, it uses a
distinct marker set and estimator, and all-pairs output grows quadratically
with sample count. It can share prepared genotypes with PCA only when the
marker selection is appropriate for both; tool choice and the final module
boundary remain open. No automatic exclusion or fixed relationship threshold
is proposed.

### Evidence and interpretation

For each evaluated pair, retain both sample IDs, the kinship or similarity
estimate, estimator and marker set, and the number of jointly usable
genotypes where available. Complement a putative duplicate with genotype
concordance or discordance over jointly called sites, reporting both the
count and denominator. No usable shared sites means undefined evidence, not
zero discordance. Where available, compare independently generated data or
sample metadata; a highly similar pair alone cannot distinguish a duplicate
from genetically indistinguishable individuals or establish which sample
identity is correct.

Kinship, genotype concordance and read-duplicate rates answer different
questions. Close relatives can be legitimate biological samples. Population
structure, admixture, inbreeding, missingness, genotype error and marker
ascertainment can affect results; calibrate interpretation for the taxon
and data rather than importing human relationship cutoffs as exclusion
rules. Relatedness can affect PCA, while PCA-based ancestry adjustment can
depend on relatedness: record the sequence of analyses and review their
assumptions.

### Candidates

| Candidate | Relevant output | Assessment |
| --- | --- | --- |
| **PLINK 2 KING-robust** | `--make-king-table` writes pairwise kinship estimates and optional count columns; `--make-king` writes a matrix. | Leading initial candidate within the existing proposed toolkit; no separate KING installation is necessarily required. PLINK documents autosome-only analysis and REF-allele handling at multiallelic sites. Its KING-robust estimate is designed to be useful in mixed populations but can underestimate kinship when parents come from very different populations. Validate non-model chromosome coding, diploidy and sample IDs. |
| **bcftools gtcheck** | Cross-checks samples within a VCF/BCF or against another genotype file and reports discordance evidence. | Useful complementary identity/concordance check, not a kinship estimator. Its score depends on the selected comparison mode and available GT/PL annotations; only GT-versus-GT discordance is a genotype mismatch count. Verify jointly compared site counts, matching alleles and missing-call behavior. |
| **GENESIS PC-AiR / PC-Relate** | PC-AiR estimates structure accounting for relatedness; PC-Relate uses ancestry-representative PCs to estimate recent relatedness. | Alternative when structure or admixture makes the simple screen insufficient. Additional R/Bioconductor infrastructure, PC selection, sufficient samples and marker assumptions require validation; not a default dependency. |

Start the comparison with explicitly chosen, high-quality biallelic diploid
SNPs from confirmed autosomal regions, with recorded genotype and site
missingness and quality criteria. Evaluate marker count, allele-frequency
selection and genomic coverage; do not assume the PCA marker set is suitable
without checking. LD treatment is estimator-specific: test sensitivity
instead of assuming universal pruning is required. Avoid silently assigning
unknown contigs as autosomes or applying mammalian chromosome conventions
to another taxon.

### Interactive outputs and validation

Produce a pair-keyed table with scope, counts and provenance, and a linked
sample view highlighting pairs for review alongside missingness, allele
balance, coverage and available metadata. Keep raw estimates and explicit
undefined/failed states; user-set flags are not exclusions. Record any
reviewed decisions and recompute affected analyses after sample or marker
changes. With fewer than two usable samples or inadequate markers, report
the analysis as unavailable rather than a negative result. At scale,
measure runtime, memory and storage for the number of pairs; a thresholded
pair table omits unreported pairs and must not imply they were evaluated
with sufficient evidence.

Before selection, validate on a small fixture with identical, discordant and
missing genotype pairs and known jointly called counts, plus duplicate,
unrelated and known-relative samples where available. Check allele and ID
matching, multiallelic exclusions, non-model contigs, and empty marker
sets. Compare marker and missingness policies and, where suitable, a
structure-aware alternative; confirm that a duplicate screen does not
silently classify relatives as duplicates. Benchmark representative
20-100-sample and larger cohorts before committing to a full pairwise
interactive output. No such validation has yet been performed.

### Provisional conservative PLINK panel

Use the [conservative PLINK base-view template](variant-qc-views.md#conservative-plink-base-view-template)
for PCA and relatedness as a sensitivity and downstream-analysis view, not
as raw descriptive genotype QC. It starts from the
[raw diploid biallelic-SNP view](variant-qc-views.md#initial-view-raw-diploid-biallelic-snps)
and adds only explicit site/genotype and missingness policies.

The provisional site policy uses GATK SNP guidance: `QUAL >= 30`,
`QD >= 2`, `FS <= 60`, `SOR <= 3`, `MQ >= 40`,
`MQRankSum >= -12.5` and `ReadPosRankSum >= -8`. Existing caller `FILTER`
states should be handled explicitly. These values are reference points, not
validated truth thresholds for a novel taxon or another caller.

Do not apply a universal FORMAT/DP or INFO/DP cutoff to this first panel.
INFO/DP is pooled site evidence, not sample coverage, and FORMAT/DP is
filtered, caller-dependent genotype evidence. Neither is a median alignment
coverage metric. Use GQ 20 and GQ 30 as paired sensitivity candidates,
masking calls that fail and preserving raw DP/GQ distributions. Missing
annotations remain unavailable. Evaluate site missingness at 5%, 10% and
20%; evaluate sample missingness only after review of the data, not as an
automatic sample exclusion.

For this panel, retain original VCF/BCF provenance and stable sample IDs;
normalize and convert only explicit biallelic A/C/G/T SNP records; confirm
sequence role and diploid analysis regions; stop on duplicate keys and
exclude positions with distinct SNP keys; preserve allele REF/ALT order
through PGEN/PVAR/PSAM conversion; recompute frequencies, AC/AN and all
missingness summaries after masking; and retain raw and masked marker counts
and pairwise jointly usable genotype counts.

PCA and relatedness should begin with the same conservative panel, then
apply separate analysis-specific MAC/MAF and LD policies. This makes quality
review reusable without making PCA pruning or frequency conventions silently
define kinship.

## PCA outlier review (candidate: hard-filtered biallelic SNPs)

**Status:** Record PLINK 2 as an evidenced candidate for exploratory sample
review, not a final tool selection or an automatic exclusion procedure.
The alternatives below are documentation-based candidates, not locally
validated replacements. Reuse suitable upstream PCA
outputs when their sample set, marker set and provenance match the intended
review.

### Purpose and input scope

PCA summarizes genetic variation among samples. Separation can reflect
population structure, relatives or duplicates, technical effects, or unusual
samples; it does not by itself diagnose contamination, mislabelling or poor
quality. Review positions alongside coverage, missingness, heterozygosity,
relatedness and available biological and batch metadata before making
decisions.

The proposed starting input is high-quality biallelic diploid SNPs with
explicit genotype/site filters and a recorded reference-region selection.
Remove very-low-frequency variants and evaluate LD pruning so that a few
linked regions do not dominate the axes. Thresholds, chromosome scope and
small-cohort sensitivity remain to be agreed; the example settings below
are provenance, not recommended defaults. `--allow-extra-chr` accepts
nonstandard contig names but does not establish that they are autosomes.

### MAC/MAF and small-cohort sensitivity

With 22 fully called diploid samples, one minor allele copy has frequency
1/44 = 2.27%, so `--maf 0.01` retains singletons. Prefer an explicit, optional
**minimum minor allele count (MAC)** over automatically adjusting MAF:
MAC >=2 excludes singletons while retaining doubletons that meet the other
filters. If both MAC and MAF thresholds are configured, require both.
Calculate counts from called alleles in the selected PCA samples, with the
sample/founder policy recorded; missing calls change the frequency denominator.

Apply this proposed filter after sample selection and before PCA-panel LD
pruning, not silently to every downstream analysis. Recalculate counts and
rebuild the affected panel when samples change. Compare MAC >=2 against the
current panel before selecting a default; no such comparison has been run.
This reduces sensitivity to rare variants but does not eliminate sampling
uncertainty: the same small cohort supplies the frequencies used for PCA
centering and scaling. Many markers do not make each site's frequency
precise. Cohort-frequency PCA remains useful for exploration; neither MAC
filtering nor switching software guarantees population-representative axes.

### Inspection of the supplied run

The local [example results](../work/popgenetics_sylvicola_cinctus/) contain
a completed PCA of the same 22-sample cohort. The
[QC summary](../work/popgenetics_sylvicola_cinctus/qc/cohort_snps.qc_summary.tsv),
[run parameters](../work/popgenetics_sylvicola_cinctus/pipeline_info/params_2026-12-22_09-09-52.json)
and [PCA log](../work/popgenetics_sylvicola_cinctus/pca/cohort_snps.pca.log)
record:

| Stage or setting | Observed value |
| --- | --- |
| Input PLINK panel | 4,926,766 variants; 22 samples |
| Sequential genotype QC | `--geno 0.1`, then `--mind 0.1`, then `--maf 0.01` |
| Post-QC panel | 4,627,585 variants; all 22 samples retained |
| LD pruning | PLINK 1.9 `--indep-pairwise 50 5 0.2` (50-variant window, 5-variant step, r-squared threshold 0.2) |
| PCA panel | 575,192 retained variants; 22 samples, all recorded as founders |
| PCA engine | PLINK v2.00a5.10LM, 64-bit Intel, 5 January 2024 |
| PCA settings | Exact `--pca 10 scols=fid,maybesid`; `--allow-extra-chr`; no explicit chromosome subset |
| Resources in the PCA log | 1 thread; 6,144 MiB requested workspace; completion within the logged one-second interval |

These are panel-level observations, not verification of the upstream VCF
hard-filtering, biallelic SNP selection or VCF-to-PLINK conversion. The
reported completion interval excludes preceding QC, pruning and conversion
and is not an end-to-end benchmark.

The [PC1/PC2 plot](../work/popgenetics_sylvicola_cinctus/pca/plots/cohort_snps.pca_PC1_PC2_by_FID.png)
appears to show one isolated point on PC1. However, the
[sample scores](../work/popgenetics_sylvicola_cinctus/pca/cohort_snps.pca.eigenvec)
resolve **three nearly overlapping samples**, rather than a single sample:

| IID | PC1 | PC2 |
| --- | ---: | ---: |
| `7784STDY16508935_7784STDY16508935` | -0.533339 | -0.0311761 |
| `7784STDY16508941_7784STDY16508941` | -0.534143 | -0.0309098 |
| `7784STDY16508943_7784STDY16508943` | -0.532376 | -0.0307772 |

The other 19 samples have PC1 scores from 0.0346963 to 0.119343. This is a
separated group for review, not evidence that these three samples should be
removed or that they are duplicates. All supplied population labels are `0`,
so colouring by population provides no biological explanation. The separate
k-means view uses user-selected K=4 on standardized PC1/PC2, seed 42 and
50 initializations; those assignments are not independently validated
populations or outlier calls.

The displayed PC1 11.98% and PC2 10.73% are shares of the **ten supplied
eigenvalues**, not percentages of the full genetic variance. Preserve that
denominator in any reused scree plot or axis labels.

### Exact PLINK implementation and the small-cohort safeguard

The inspected [subworkflow](../work/popgenetics/subworkflows/local/plink_qc_pca/main.nf)
applies QC with PLINK 2, prunes and extracts markers with PLINK 1.9, then converts the
retained binary panel to PLINK 2 `.pgen/.pvar/.psam`. Its locally modified
[PCA module](../work/popgenetics/modules/nf-core/plink2/pca/main.nf) estimates
frequencies on that panel before running PCA. The two successful commands,
as recorded in the supplied logs, are:

```sh
plink2 --pfile cohort_snps.pruned --freq \
    --allow-extra-chr --memory 6144 --threads 1 \
    --out cohort_snps.pruned.freq

plink2 --pfile cohort_snps.pruned \
    --read-freq cohort_snps.pruned.freq.afreq \
    --pca 10 scols=fid,maybesid \
    --allow-extra-chr --memory 6144 --threads 1 \
    --out cohort_snps.pca
```

The [frequency log](../work/popgenetics_sylvicola_cinctus/pca/cohort_snps.pruned.freq.log)
confirms founder-only estimation on the same 22 samples and 575,192 variants;
the PCA log confirms loading frequencies for all 575,192 variants. These
are pooled PCA-panel frequencies, not the pipeline's separate
population-stratified frequency output.

PLINK 2's documented safeguard explains the reported problem: operations
requiring reliable allele frequencies normally fail without `--read-freq`
when fewer than 50 founders are available for internal estimation. This is
**not a mathematical minimum of 50 samples for PCA**, nor a popgenetics
configuration requirement. The original failing log is not supplied, so its
exact invocation has not been reconstructed; the successful logs and official
documentation support this explanation.

Explicit `--freq` followed by `--read-freq` allows this run to complete, but
estimating on the same small cohort does not add information or resolve
frequency uncertainty. PLINK recommends frequencies from an appropriate
larger, similar-population reference dataset where available. Record the
frequency source and founder/sample membership rather than treating successful
execution as validation. The generated `.afreq` is not present in the copied
PCA results; retain it with both logs for a reproducible implementation.

### Alternative tools and provisional assessment

| Candidate | Main benefit | Fit and caveats for this cohort |
| --- | --- | --- |
| **SNPRelate (R/Bioconductor)** | Established genotype PCA with exact computation, SNP/sample selection, loadings and variance proportions; PLINK/VCF import into GDS. | First independent implementation to compare with PLINK 2. Adds R/GDS infrastructure; explicitly match missingness filters and chromosome scope rather than accepting autosome defaults. |
| **EIGENSOFT / smartpca** | Population-genetics PCA with SNP loadings, reference-panel projection and a PCA-of-missingness diagnostic. | Disable automatic outlier removal with `numoutlieriter: 0` for review-first use. Requires format/configuration work and adjustment of human chromosome defaults; ordinary PCA can still reflect relatives. |
| **scikit-allel (Python)** | Genotype-array integration, Patterson scaling, loadings and projection. | Convenient for a Python-based interactive workflow, but requires explicit missing-genotype handling and sample/marker provenance. Plain scikit-learn PCA is not a genetics-aware substitute without appropriate preprocessing. |
| **EMU** | EM-based PCA modelling random and non-random missingness; reads binary PLINK files. | Targeted comparison if missingness appears to drive separation. Assess model rank and convergence; modelling missingness does not repair erroneous genotype calls. |
| **GENESIS PC-AiR** | Fits population-structure PCs on an ancestry-representative unrelated subset and predicts PCs for related samples. | Consider if relatedness distorts ordinary PCA. Requires kinship/divergence estimates; a 22-sample cohort may leave a limited representative unrelated subset. |
| **PCAngsd** | Genotype-likelihood-based covariance estimation for low-depth sequencing; also accepts PLINK input. | Prioritize if depth/genotype uncertainty undermines hard calls. Its likelihood-based advantage requires actual likelihood data, not conversion of hard calls alone. |

Keep PLINK 2 as the evidenced baseline and shortlist SNPRelate for a first
independent comparison; add problem-specific methods only when QC evidence
motivates them. For the initial engine comparison, hold the 22 samples and
575,192 markers fixed, with matched scaling, frequency and missingness policies
or explicit differences. Compare sample geometry and leading PC subspaces,
not identical coordinates: signs and scales can differ, and nearby
eigenvalues can allow axis rotation. Test marker-filter sensitivity separately,
including whether the three PC1-separated samples remain separated. At this
cohort size, these assumptions take priority over approximate-PCA speed.

### Review outputs and remaining validation

Retain sample-keyed PC scores, eigenvalues, marker/sample counts, QC and LD
settings, chromosome scope, tool version and frequency provenance. An
interactive view should support axis selection, sample identification and
selection of **all** overlapping points, linked to the sample-QC table.
Store review flags and reasons separately from exclusions; record and
recompute affected analyses after any approved sample or marker changes.

Before adopting this option, verify sample-ID matching to the original VCF
and QC table, upstream filtering and region scope, and sensitivity to
frequency/LD choices and relatedness. The supplied run establishes successful
execution and a reviewable PC1 separation, not the cause of that separation,
a calibrated outlier threshold or a validated automatic filtering policy.
No new PCA or exclusion analysis was run for this assessment.

## Sex inference using chromosome annotations

**Status:** Preliminary assessment; no tool or calling rule has been selected
or validated locally. The agreed direction is coverage-primary evidence with
heterozygosity as supporting evidence. This step reports evidence only;
thresholding belongs in the later interactive QC review. A complete
off-the-shelf solution matching the proposed inputs and evidence was not
identified.

### Biological scope and terminology

The proposed initial target is a diploid species with a known XY/XX, X0/XX,
ZW/ZZ or Z0/ZZ system and a reference interval representing sequence shared
between sexes but present in one copy in the heterogametic sex. X or Z is the
**shared sex chromosome**; the sample is **hemizygous** in such an interval.
Do not call the chromosome or organism "haplodiploid": haplodiploidy describes
a different sex-determination system involving different whole-genome ploidies.
Y and W are **sex-limited chromosomes**; the zero in X0 or Z0 denotes the
absence of a second sex chromosome, not another chromosome. U and V are also
described as sex-limited, but their systems typically involve sex determination
in a haploid life stage and are not interchangeable with Y/W
([review](https://pmc.ncbi.nlm.nih.gov/articles/PMC9261002/)).
Y/W/U/V-based evidence is outside this assessment.

The minimal reference annotation is at least one explicitly identified
autosome and one X or Z chromosome. Labels alone are not sufficient: the
selected X/Z sequence must contain enough reliably mapped, genuinely
hemizygous sequence. Reference composition matters: Y/W reads can map to X/Z,
especially in homologous regions, and a heterogametic reference can contain
both sex chromosomes, collapsed sequence or separate haplotypes. Pseudoautosomal
regions and repetitive or low-mappability sequence can dilute the signal.
Morphologically homomorphic sex chromosomes do not automatically imply a
local ploidy difference; a narrow differentiated locus may still have both
homologous copies mapping to the reference. Region-level support is a possible
extension only where an appropriate signal exists.

### Evidence and interpretation

For each sample, compare depth on the eligible X/Z sequence with depth on
eligible autosomal sequence using the same read filters and compatible region
definitions. Under an ideal single-copy reference and equal mapping efficiency,
the X/Z-to-autosome depth ratio is approximately 1 for XX/ZZ and 0.5 for
XY/X0 or ZW/Z0. These are expectations, not validated thresholds: GC,
repeat content, alignability, copy-number variation and reference composition
can shift them. Inspect chromosome or window-level consistency, not just one
pooled value. A zero or inadequate autosomal denominator is undefined.

At suitable X/Z-only variant sites, a hemizygous sample is expected to have
few genuine within-individual heterozygotes; XX/ZZ samples may have more.
Low diversity, inbreeding, missingness and site selection can make the groups
overlap. Conversely, reads from homologous Y/W sequence or paralogs can create
apparent heterozygotes in a hemizygous sample. Record eligible and called
site counts and missingness; a heterozygote fraction in a variants-only VCF is
not per-base diversity. Check genotype ploidy, filtering and upstream calling
assumptions: [GATK HaplotypeCaller defaults to diploid calls](https://gatk.broadinstitute.org/hc/en-us/articles/360035890511-Assigning-per-sample-genotypes-HaplotypeCaller),
so a diploid GT on X/Z is not proof of two biological copies. Heterozygosity
and depth are complementary evidence, not guaranteed independent tests.

Only translate a one-copy/two-copy pattern to male/female when the taxon's
sex-determination system is supported by independent evidence: XY/X0 implies
one-copy males, while ZW/Z0 implies one-copy females. DNA dosage alone is not
a definitive phenotype, karyotype or proof of sex-determination mechanism.
Ambiguous, discordant or insufficient evidence should remain reviewable rather
than trigger automatic metadata changes or sample exclusions. A cohort need
not contain both sexes; forcing two clusters is not generally justified.

### Existing software

| Candidate | Fit and limitations |
| --- | --- |
| [SATC](https://github.com/popgenDK/SATC) | Strong coverage-only candidate for non-model taxa: normalizes scaffold read counts, performs PCA and two-group clustering, and reports X/Z-like scaffolds and homogametic/heterogametic groups. It accepts a list of normalization scaffolds but infers sex-linked scaffolds rather than using a specified X/Z as the sole target. Its documented input is `samtools idxstats` counts per length, not mosdepth base depth; its R implementation forces two groups, rejects singleton groups and requires an approximately 0.5 normalized-depth difference. No heterozygosity evidence. It therefore does not meet the complete proposed scope. |
| [findZX](https://github.com/hsigeman/findZX) | Uses depth and heterozygosity for X/Z discovery across whole chromosomes and windows, but requires known males and females, a homogametic reference and paired-end reads. It is not a general unknown-sex caller from the existing Sarek outputs. |
| [SDRscan](https://github.com/hafizmtalha/SDRscan) | Documents XY/ZW discovery and unknown-sample sexing using known sex-linked loci, but requires FASTQs and uses known-sex samples to calibrate sexing. Its broad pipeline and claimed applicability have not been independently validated here. |
| [PLINK 2 sex check](https://www.cog-genomics.org/plink/2.0/basic_stats#check_sex) | Uses X-genotype inbreeding coefficients and/or Y-genotype call rates with human-oriented sex and chromosome conventions; it is not a combined alignment-depth and heterozygosity caller for arbitrary X/Z systems. Non-model chromosome coding, sex assumptions and ploidy treatment require particular care. |
| [mosdepth](https://github.com/brentp/mosdepth) plus a VCF/BCF summary | Reusable building blocks rather than a complete classifier. Mosdepth produces per-contig and BED-region depth summaries; a separate component must define genotype counts, integrate evidence, handle uncertainty and map copy states to sex. |

The supplied Sarek output includes per-contig mosdepth summaries for all 22
samples. One inspected summary contains chromosome, length, covered-base
depth sum and mean, along with separate `_region` and total rows. Their
presence does not establish autosome/X/Z identities or validate read filters,
region suitability or sex calls. Reuse requires matching reference and sample
IDs, documented settings and the correct row and region scope.

Before implementation, discuss the exact evidence and output formats, required
inputs and masks, and validation on known-sex XY and ZW datasets. No assessment
above establishes universal thresholds or validates the target datasets.

## Contamination assessment using the site-frequency spectrum (low priority)

### What the spectrum can and cannot show

The site-frequency spectrum (SFS) describes cohort allele counts or
frequencies, not the fraction of a sample's reads originating from another
individual. Contamination can introduce false low-frequency alleles or alter
genotypes, but neither an excess of singletons nor another SFS shape is
specific to contamination: sequencing and calling errors, low coverage,
population structure, admixture, relatedness, demographic history and
callability differences can produce similar changes. A cohort SFS alone
cannot identify which sample is contaminated or estimate its contamination
fraction.

The supplied joint VCF has 22 samples, substantial multiallelic content and
no reference-only records. A spectrum computed from it is therefore
conditional on variant discovery, not a genome-wide SFS with an invariant-site
denominator. Missing calls also give sites different called allele numbers.
For a fair comparison, define the sample set, ploidy, genomic mask, variant
and genotype filters, multiallelic policy and allele-count denominator first.
Use a folded spectrum if ancestral alleles are not reliably known; either use
a common set of fully called sites or project counts to a common allele
number. Recompute counts after any sample exclusion, since the spectrum and
singleton status change with cohort membership.

### Candidate approaches

| Candidate | What it can contribute | Fit and limitations |
| --- | --- | --- |
| Cohort SFS from called genotypes, using a streaming VCF/BCF summary or [VCFtools `--freq`](https://vcftools.github.io/man_latest.html) followed by explicit binning | A compact cohort baseline for singleton, doubleton and broader frequency-bin counts; compare raw and consistently filtered views. | Useful for detecting a cohort-wide change or a disproportionate rare-call burden, but does not localize the cause to a sample. With 22 samples, frequency bins are coarse and sensitive to missingness and cohort composition. The variants-only input lacks invariant sites, so it cannot supply a genome-wide denominator or an unbiased demographic SFS. |
| Read-likelihood SFS, e.g. [ANGSD `realSFS`](https://angsd.miraheze.org/wiki/SFS_Estimation) | Estimates a folded or unfolded SFS from genotype likelihoods rather than hard genotype calls. | Can reduce hard-call sensitivity to low depth, but still estimates a cohort spectrum, not contamination; needs aligned reads, appropriate model/settings and callable-region control. It is an additional analysis, not a contamination detector, and is likely unnecessary for this first QC question. |
| [Per-sample rare-allele contribution](#rare-variant-burden-evaluation), e.g. [VCFtools `--singletons`](https://vcftools.github.io/man_latest.html) or a precisely defined streaming count | Flags samples carrying unusual numbers of cohort-singleton or private rare alleles, retaining per-site called allele number and sample denominators. | More localizing than a cohort histogram, but remains an indirect, cohort-relative flag. True private variation, missingness, sample size and variant-calling artifacts can create the same pattern; a contaminant from within the cohort may instead carry alleles already present in its source. Verify the tool's singleton definition and recalculate after changing the sample set. |
| Per-sample heterozygous allele-ratio distribution | Summarizes deviations from the expected balance near 0.5 at high-quality diploid heterozygotes. A published method used a cohort-derived reference distribution and reported clear detection around 20% contamination, with a limit near 10% and increasing false positives below that. | Directly sample-level and compatible with FORMAT/AD when present, but not a universal estimator: low depth, mapping/reference bias, local sequence and genotype selection affect the distribution. The cited validation used human targeted-sequencing data and a much larger reference set; do not transfer its thresholds to this cohort. |
| Homozygous-alternate reference-read burden, e.g. [CHARR](https://pmc.ncbi.nlm.nih.gov/articles/PMC10716339/) | Uses reference reads observed at high-quality homozygous-alternate calls as a sample-level contamination signal; the published method can use VCF/gVCF AD rather than rereading BAM/CRAM. | More directly connected to contamination than SFS shape and potentially suited to the available AD field. CHARR adjusts for reference-allele population frequency and was validated on large human WGS/WES cohorts; no suitable non-model population frequencies are established here. Without them, treat the raw burden only as a candidate score and calibrate it against clean samples and simulated mixtures. It also needs enough eligible sites and robust AD values. |
| Read-likelihood contamination estimator, e.g. [VerifyBamID2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7050530/) | Estimates sample contamination from BAM/CRAM reads using a marker reference panel and jointly models ancestry and contamination. | A stronger candidate when compatible species-specific marker and reference resources exist. Its published resources and validation are human-focused; without a suitable panel and matching reference coordinates it is not an off-the-shelf option for these non-model taxa. |

### Provisional direction and validation

Keep the SFS as a low-priority, cohort-level supporting diagnostic, not a
primary contamination call. For sample review, prioritize a per-sample
allele-balance distribution and, if enough high-quality homozygous-alternate
sites are available, a CHARR-like reference-read burden; interpret both
alongside mapping rate, GC content, missingness, depth and sample identity or
relatedness evidence. These signals have different failure modes and should
not be collapsed into a single unvalidated score. The joint VCF header
declares `AD`, but its completeness and values across all records still need
verification.

Before setting thresholds, build read-level mixtures from representative
samples at known contamination fractions, rerun variant calling, and measure
sensitivity and false positives across depth, relatedness and population
backgrounds. Include clean controls and samples mixed with both in-cohort and
out-of-cohort donors where available. Compare the SFS, per-sample rare-allele
counts, heterozygote balance tails and homozygous-alternate reference-read
burden under identical callability and genotype filters. Until this is done,
report counts, denominators and uncertainty for review; do not automatically
exclude samples or interpret a particular SFS distortion as proof of
contamination.

## Read mapping quality along the genome

**Provisional priority:** Low for a dedicated implementation. Retain
variant-site MQ for variant QC and prioritize callability and effective
denominators. An optional alignment-derived MQ track may add useful spatial
evidence, but its incremental value and computational cost have not been
evaluated on this dataset. This does not make callability itself low priority
or rule out a later MQ-based mask.

This proposed spatial analysis is distinct from the existing Sarek
`samtools stats` sample-level MQ0 proportion in the read-mapping metrics
above. The latter is a genome-wide read summary, not a track; the lower
implementation priority here does not defer evaluation of that existing
sample-QC metric. The joint-VCF inspection below also concerns variant
calling output, not a Sarek alignment-MQ track.

### What the different evidence can and cannot show

- Joint-VCF `INFO/MQ` is a cohort-level root mean square (RMS) mapping
  quality at an emitted variant, not a per-sample or per-read distribution.
  A high RMS can conceal a minority of low-MQ reads. `MQRankSum` compares
  mapping qualities for reads supporting alternate and reference alleles;
  it answers a different question. Neither is equivalent to QUAL or GQ.
- A variants-only VCF does not describe mapping at invariant, uncalled or
  inaccessible positions. Filtering its MQ cannot establish the callable
  genome or an appropriate denominator for diversity statistics.
- Reference blocks in HaplotypeCaller gVCFs provide reference-confidence
  evidence, including GQ and depth summaries, but do not by themselves
  provide a genome-wide read-MQ distribution. Block compression and caller
  read filters must be considered when evaluating callability.
- An empirical alignment-derived track can reveal spatial concentrations
  of low-MQ mapped reads, including outside called variants. It depends on
  the aligner, sample, sequencing and read-selection policy; it cannot
  describe reads that failed to map, and high MQ does not guarantee a
  correct alignment. A reference-derived uniqueness track, such as a
  k-mer mappability track, answers a distinct question and depends on the
  reference, read length and mapping model. Neither is a validated
  callability mask on its own.

### Inspection of supplied GATK outputs

The local joint `joint_germline.vcf.gz` was inspected across all 6,779,622
records, representing 22 samples. These are counts of **variant records**,
not genomic bases or reads, and are not exclusion decisions:

| Observation | Result |
| --- | ---: |
| Records with `INFO/MQ` | 6,779,622 (100%) |
| Records with MQ <30 | 44,223 (0.65%) |
| Records with MQ <40 | 172,493 (2.54%) |
| Records with MQ <50 | 285,088 (4.21%) |
| Records with MQ =60 | 5,519,561 (81.41%) |
| Records with `MQRankSum` | 6,581,729 (97.08%) |

Observed MQ values range from 20 to 60. The cutoffs above are descriptive,
not proposed filters. Every record has `FILTER=.`; this is not `PASS` and
must not be interpreted as evidence that downstream filters were applied.
The file has no reference-only records and no per-sample MQ FORMAT field.
One early record has MQ 20 and QD 24.65, illustrating that a high value of
another annotation does not establish high MQ.

One inspected per-sample gVCF header records HaplotypeCaller 4.7.0.0 with
`--minimum-mapping-quality 20` and
`--mapping-quality-threshold-for-genotyping 20`. Its variant records include
`RAW_MQandDP`; the inspected reference blocks instead include `DP`, `GQ`
and `MIN_DP`. A block with zero depth and zero GQ is labelled `0/0`, so the
genotype label alone is not evidence that the bases are callable. These
observations are not a validation of all gVCFs or of the complete calling
provenance.

### Bounded follow-up before implementation

If spatial mapping evidence becomes a priority, inspect a few samples spanning
the observed mapping-rate range and representative genomic windows. Compare
the fraction of eligible aligned bases contributed by low-MQ reads and
high-MQ depth with depth, gVCF reference-confidence evidence, variant MQ,
missingness and windows with unusual diversity. Define read flags, MAPQ
threshold, overlapping-read handling, reference scope and denominators;
report windows with no eligible aligned bases as missing rather than zero
low-MQ. Avoid pooling away sample differences.

Assess whether the track reveals concerns not already visible from
callability and depth, and whether a reviewed mask meaningfully changes
callable fractions and downstream estimates. A correlation alone does not
establish biological bias. Evaluate runtime and storage before making a
genome-wide track a routine input or output. No such comparison or mask
validation has yet been performed.



## Future caller comparison: GATK HaplotypeCaller and FreeBayes

GATK HaplotypeCaller and FreeBayes remain future comparison candidates rather
than competing recommendations for the initial vertical slice. The primary
GATK/Sarek joint-call path is established for implementation, while a later
caller comparison may assess whether format, genotype and annotation
differences change QC or downstream population-genomic results.

| Aspect | GATK HaplotypeCaller | FreeBayes |
| --- | --- | --- |
| Core approach | Identifies active regions, locally reassembles reads into candidate haplotypes, and scores read/haplotype evidence for joint genotyping. | Uses haplotype observations from aligned reads over dynamic windows and a Bayesian model to infer variants and genotypes across samples. |
| Common cohort workflow | Per-sample gVCFs followed by joint genotyping with GenotypeGVCFs; the actual Sarek configuration and intermediate settings must be checked. | Can call multiple individuals together from alignments and emit a joint VCF; this is not the same gVCF-plus-joint-genotyper workflow. |
| Practical implication | gVCFs can retain reference-confidence evidence. A final variants-only VCF still does not enumerate every callable invariant base. | A variants-only output reports polymorphic positions rather than a genome-wide callable-reference track. Callability needs separate evidence. |

Both tools are haplotype-aware and probabilistic; the difference is not simply
"haplotype caller versus non-haplotype caller." They differ in local haplotype
generation and evaluation, how multi-sample evidence enters the workflow, and
the resulting representations and annotations. The same samples may therefore
produce different records or genotypes. VCF/BCF format alone does not guarantee
equivalent caller semantics or fields.

A matched caller comparison should use the same samples, reference, sequence
scope and, as far as possible, equivalent input evidence and read/analysis
filters. Check representation, including multiallelic and complex variants,
genotype and quality fields, missingness, allele-frequency spectrum and
genotype concordance. Then assess effects on QC, PCA, relatedness and
genome-wide/windowed signatures. Do not treat callsets as interchangeable or
combine them without a defined harmonization and validation procedure.
Benchmark throughput and memory separately for larger cohorts; caller choice
cannot be settled from model descriptions alone.

## Sources

- [Sarek output documentation, development version](https://nf-co.re/sarek/dev/docs/output)
- [Mosdepth documentation](https://github.com/brentp/mosdepth)
- [samtools stats documentation](https://www.htslib.org/doc/samtools-stats.html)
- [samtools coverage documentation](https://www.htslib.org/doc/samtools-coverage.html)
- [samtools depth documentation](https://www.htslib.org/doc/samtools-depth.html)
- [bcftools documentation](https://samtools.github.io/bcftools/bcftools.html)
- [bcftools stats implementation and output definitions](https://github.com/samtools/bcftools/blob/develop/vcfstats.c)
- [VCFtools documentation](https://vcftools.github.io/man_latest.html)
- [PLINK 2 basic statistics](https://www.cog-genomics.org/plink/2.0/basic_stats)
- [PLINK 2 output formats](https://www.cog-genomics.org/plink/2.0/formats)
- [PLINK 2 distance and KING-robust kinship](https://www.cog-genomics.org/plink/2.0/distance)
- [PLINK 2 PCA](https://www.cog-genomics.org/plink/2.0/strat#pca)
- [PLINK 2 allele-frequency input and small-cohort safeguard](https://www.cog-genomics.org/plink/2.0/input#read_freq)
- [SNPRelate PCA reference](https://github.com/zhengxwen/SNPRelate/blob/master/man/snpgdsPCA.Rd)
- [EIGENSOFT smartpca documentation](https://github.com/chrchang/eigensoft/blob/master/POPGEN/README)
- [scikit-allel PCA documentation](https://scikit-allel.readthedocs.io/en/stable/stats/decomposition.html)
- [EMU documentation](https://github.com/Rosemeis/emu)
- [PCAngsd documentation](https://github.com/Rosemeis/pcangsd)
- [cyvcf2 documentation and genotype strictness](https://brentp.github.io/cyvcf2/)
- [Hail sample QC documentation](https://hail.is/docs/0.2/_modules/hail/methods/qc.html)
- [GATK genotype likelihoods and GQ](https://gatk.broadinstitute.org/hc/en-us/articles/360035890451-Calculation-of-PL-and-GQ-by-HaplotypeCaller-and-GenotypeGVCFs)
- [GATK allele depth and uninformative reads](https://gatk.broadinstitute.org/hc/en-us/articles/360035532252-Allele-Depth-AD-is-lower-than-expected)
- [GENESIS PC-AiR and PC-Relate](https://bioconductor.org/packages/release/bioc/vignettes/GENESIS/inst/doc/pcair.html)
- [MultiQC VCFtools report definitions](https://docs.seqera.io/multiqc/modules/vcftools)
- [GATK RMS mapping quality annotation](https://gatk.broadinstitute.org/hc/en-us/articles/30332003370267-RMSMappingQuality)
- [GATK gVCF format and reference blocks](https://gatk.broadinstitute.org/hc/en-us/articles/360035531812-GVCF-Genomic-Variant-Call-Format)
- [Umap and Bismap: quantifying genome and methylome mappability](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6237805/)
- [Dallavilla et al., within-species contamination detection from heterozygous allele ratios](https://pmc.ncbi.nlm.nih.gov/articles/PMC8023143/)
- [Lu et al., CHARR contamination estimation from homozygous-alternate reference reads](https://pmc.ncbi.nlm.nih.gov/articles/PMC10716339/)
- [Zhang et al., ancestry-agnostic contamination estimation with VerifyBamID2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7050530/)
- [ANGSD site-frequency spectrum estimation](https://angsd.miraheze.org/wiki/SFS_Estimation)
- [EVA VCF validation suite](https://github.com/EBIvariation/vcf-validator)
- [GATK HaplotypeCaller documentation](https://gatk.broadinstitute.org/hc/en-us/articles/360037225632-HaplotypeCaller)
- [GATK GenotypeGVCFs documentation](https://gatk.broadinstitute.org/hc/en-us/articles/13832766863259-GenotypeGVCFs)
- [FreeBayes README](https://github.com/freebayes/freebayes/blob/master/README.md)
- [Garrison and Marth, Haplotype-based variant detection from short-read sequencing](https://arxiv.org/abs/1207.3907)
