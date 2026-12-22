# Variant-QC views for sample QC

**Status:** Working scientific contract, not an implemented schema or a
tool selection. This connects the observed [variant inputs](variant-inputs.md)
to the [QC evaluation](tool-evaluation.md#variant-site-qc-and-evidence-for-callability-masks).
The agreed initial consumers use the raw diploid biallelic-SNP view for
missingness, genotype DP/GQ, allele balance and heterozygosity. Quality
thresholds, genotype-masked sensitivity views and rare-variant normalization,
carrier-site output and sensitivity views remain open.

## Shared view contract

A **view** specifies a sample set, a set of original variant records and a
genotype policy. Variant QC first summarizes the complete supplied callset;
its aggregate plots and distributions alone cannot identify the records or
genotypes a sample metric must use. A shared selection/masking step can then
produce a view descriptor and a reproducible record selection or materialized
data. Its consumer must reference that exact resolved view, not independently
interpret a label such as "high quality."

| Contract element | What must be recorded |
| --- | --- |
| Identity and provenance | A unique resolved view ID; immutable input callset identity, reference identity, sample IDs or an identifiable sample-set artifact, software versions and effective configuration. |
| Sequence and ploidy scope | The reviewed named sequence set and its exact membership, reference version and evidence/uncertainty for applying a diploid analysis to those samples and regions. |
| Site policy | Record-type criteria, region and existing FILTER treatment, normalization and multiallelic policy, duplicate-record handling, and any site-quality or cohort-derived predicates with their definitions and missing-value behavior. |
| Genotype policy | Expected ploidy, which original calls are missing, any masking criteria and how absent/invalid fields are handled. Distinguish original missing calls from calls masked by the policy. |
| Selection and counts | An identifiable record set or reproducible selector tied to the exact input; counts of input, eligible and excluded records with reasons, including existing FILTER states. Specify whether reason counts overlap so totals can be reconciled. Preserve duplicate occurrences according to the resolved policy. |
| Consumer | Metric name and definition, resolved view ID, sample IDs, supporting counts and denominators where applicable, and undefined/error status; retain any additional metric-specific requirements. |

These are logical requirements, not prescribed file formats. A descriptor can
reference the original indexed callset and a reproducible selector; a
separately written VCF/BCF or mask is optional if a consumer can reproduce
the same view. If records are identified by coordinates and alleles, also
disambiguate duplicate occurrences against the exact input; coordinates alone
are not a unique key. Record counts and reasons must make the selected scope
auditable.

## Initial view: raw diploid biallelic SNPs

The following is a **policy template**, not an executable configuration or
resolved view ID. Values marked `unresolved` must be supplied and validated
before this view is produced:

```yaml
policy: raw-diploid-biallelic-snps
view_id: unresolved             # unique ID after resolving this template
input_callset: unresolved       # exact joint VCF/BCF identity
reference: unresolved           # exact reference identity
samples: all-input-samples
sequences: unresolved           # configured common diploid sequence set
excluded_intervals: unresolved  # explicit set, possibly empty, and provenance
record_selection: unresolved    # identifiable set or reproducible selector
site_selection:
  representation: original-records
  alleles: one-ref-one-alt-distinct-acgt
  split_multiallelic: false
  existing_filter: retain-all-states
  additional_site_quality_filters: none
  site_missingness_filter: none
  duplicate_key_policy: error
  different_snp_keys_at_same_position: exclude_all
genotypes:
  expected_ploidy: diploid
  additional_mask: none
```

In this template, REF and the sole ALT must each be one A/C/G/T base and
must differ, compared case-insensitively. Exclude ambiguous alleles,
multiallelic records, indels, `*` and symbolic alleles; do not split
multiallelics. Use the same reviewed record set for every included sample.
Retain all existing FILTER states, including `.` and previously filtered
records, without relabelling them as `PASS`. No MAF, LD, site-missingness or
new quality filter is applied.

### Sequence configuration

The user supplies sequence-level chromosome roles and inclusion in named
analyses, alongside available annotations. Reference inventory facts and
analysis choices remain logically distinct even if supplied in the same file.
For this diploid workflow, a user-designated autosome implies expected
ploidy 2 for the cohort; no separate ploidy value or status field is needed
for it. Retain the source and uncertainty of the role assignment in run
provenance. Do not infer that an X, Y, Z, W or unknown-role sequence is
diploid in every sample merely from its role or encoded GTs.

Every sequence with records in the joint VCF/BCF needs an explicit
include/exclude decision; a record-bearing sequence absent from the
configuration must fail validation rather than disappear silently. Explicitly
excluded sequences need no chromosome role for this metric; included
sequences must satisfy its diploidy requirements. Reference
sequences with no VCF records need no per-sequence configuration, even if
declared in the VCF header. Their absence from a variants-only file does not
establish that those sequences were uncalled or uncallable. Preserve the
reference and VCF identities, selected sequence set and counts of records
excluded by configuration. Determine record-bearing sequences over the whole
input, using a complete scan or a verified index; checking only selected
regions would miss unconfigured records.

Reviewed interval exclusions may remove known exceptions within a sequence
from the common panel. Record their reference identity, coordinates,
coordinate convention and provenance, and validate IDs and bounds. For
biallelic SNPs, test the SNP position against each exclusion interval; an
excluded position contributes to no sample's denominator. An empty exclusion
set must not imply that no biological exceptions exist. If exception
coordinates are unknown, retain a visible uncertainty warning. A requested
but unavailable or invalid interval set is an error, not an empty set.

Validate called genotypes and allele indexes; two encoded GT alleles do not
prove biological diploidy. Do not silently coerce non-diploid or invalid
calls to diploid calls or ordinary missingness. Report unsupported inputs
and the affected metric as unavailable until resolved.

For the example cohort, the user reports that joint calling was restricted
to the three chromosomal sequences below, excluding mitochondrial and
non-chromosomal sequences. The user proposes treating all three as
**autosomes** for this analysis; this is a provisional role assignment, not
an independently validated biological classification. The diploid
expectation follows from that role:

| Sequence | Chromosome role | Expected ploidy for this analysis | Biallelic SNP candidates |
| --- | --- | ---: | ---: |
| `OY974082.1` | Autosome, provisional | 2 | 2,038,135 |
| `OY974083.1` | Autosome, provisional | 2 | 1,434,833 |
| `OY974084.1` | Autosome, provisional | 2 | 1,453,798 |

The user reports a sex-determination locus on one chromosome, not spanning
the whole chromosome; its sequence and interval coordinates have not been
provided. Do not infer its location or assume a particular ploidy there.
Until coordinates and an exclusion are supplied, the provisional sequence
settings include the full called portions of these three sequences, with
that uncertainty reported. The candidate total is 4,926,766 original
biallelic A/C/G/T SNP records. This is not a validated final panel count:
reference, genotype and any later interval checks still need to run.

For illustration, a configuration could describe the three record-bearing
sequences as follows. The name and accession were supplied by the user; the
actual reference file still needs to be identified and checked. This is not
a finalized file schema:

```yaml
reference:
  name: idSylCinc2.1
  assembly_accession: GCA_963854165.1
  reference_file_identity: unresolved
sequences:
  OY974082.1:
    chromosome_role: autosome
    include_in: [raw-snp-missingness]
  OY974083.1:
    chromosome_role: autosome
    include_in: [raw-snp-missingness]
  OY974084.1:
    chromosome_role: autosome
    include_in: [raw-snp-missingness]
role_provenance: "user-proposed autosome assignments; provisional"
interval_exclusions: []          # none provided, not proof of no exceptions
exception_locations: unknown
```

### Duplicate and shared-position policy

Apply these rules to original biallelic SNP candidates after selecting
sequences and excluding configured intervals, before any sample metric:

1. Define a record key as exact sequence ID, position, REF and ALT, comparing
   the A/C/G/T alleles case-insensitively. If a key occurs more than once,
   **stop and report the duplicate**; do not silently retain or collapse
   records, even if they are identical. The affected view and metric are
   unavailable until the input or policy is resolved.
2. Among the remaining candidates, if two or more distinct keys share a
   sequence and position, **exclude all candidate SNP records at that
   position** and report the positions and excluded-record counts. Other
   record classes at the same position do not by themselves trigger this
   rule.

Record counts at each step and the duplicate/shared-position findings with
the view. These checks do not claim that excluded sequences or other record
classes are duplicate-free. A scan of the example joint VCF found no repeated
positions among its 6,779,622 records, so neither conflict rule excludes
records in that input before any interval exclusions.

### Consumer: per-sample raw missingness

For each sample, consume this resolved view and report:

- **Denominator:** the number of eligible records in the view, before any
  genotype mask.
- **Numerator:** records with a fully missing GT (`.`, `./.` or `.|.`) or
  partially missing diploid GT such as `0/.` or `0|.`. Complete phased and
  unphased diploid GTs are called. A missing GT is still missing even if DP
  or GQ is present. `GT` must be available in FORMAT; if it is absent,
  report the affected metric as unavailable rather than assuming a call.
- **Value:** numerator divided by denominator; zero eligible records gives
  an undefined value, not zero. Retain the sample ID, counts, resolved view
  ID and status.

This is missingness among selected emitted variant records, not genome-wide
callability. No population labels are needed and the metric does not itself
exclude samples.

For example, consider these original records in an already reviewed diploid
sequence set with no duplicate keys:

| Position | REF | ALT | FILTER | Sample A GT | Sample B GT |
| --- | --- | --- | --- | --- | --- |
| 10 | A | G | `.` | `0/0` | `./.` |
| 20 | C | T | `PASS` | `0/.` | `1/1` |
| 30 | G | A | `LowQual` | `0/1` | `.\|.` |
| 40 | T | C,A | `.` | `1/2` | `0/0` |
| 50 | A | C | `.` | `0/1` | `0/0` |
| 50 | A | G | `.` | `0/0` | `0/1` |

The view retains the first three records regardless of FILTER, excludes the
fourth as multiallelic and excludes both records at position 50. A consumer
referencing this resolved view reports 1/3 missing for sample A and 2/3 for
sample B. Neither the `LowQual` record nor the partial GT disappears from
the raw denominator. Repeating an identical key instead would stop view
generation rather than remove or deduplicate it.

### Consumers: per-sample genotype DP and GQ

DP and GQ are separate metrics using this same raw view, without additional
site-quality, DP or GQ filters. For each sample and field:

- Summarize usable FORMAT values at fully called diploid genotypes; report
  the number of eligible called genotypes and the field's usable, missing
  and invalid counts. Zero is a value, not missing. If no value is usable,
  report the distribution as unavailable rather than zero.
- Summarize values for fully or partially missing GTs separately, with their
  own counts and denominators. Interpret GQ for missing GTs in the caller's
  context; it is not confidence in a called genotype.
- Evaluate field availability independently: missing GQ does not remove a
  usable DP value, or vice versa. Preserve the resolved view ID and sample
  identity in both outputs.

DP describes genotype-level read evidence at emitted variants, not
genome-wide coverage; GQ describes confidence in the genotype, not site QUAL.
Compute both in a shared pass where useful, but retain independent metric
definitions and outputs. A future site-quality-selected view may provide a
separate comparison; its policy remains open.

Computation should provide machine-readable counts and distributions for
separate interactive plotting modules. Record bin definitions and overflow
where applicable; a renderer cannot recover arbitrary exact thresholds or
paired DP/GQ relationships from marginal fixed-bin histograms alone.

### Consumers: per-sample allele balance and heterozygosity

These are separate metrics on the same raw view, without additional
site-quality, DP, GQ, AD-support or allele-balance masking. Their different
genotype eligibility and denominators must remain visible:

- **Allele balance:** for each fully called diploid `0/1`, `1/0`, `0|1` or
  `1|0` genotype, use the two non-negative integer FORMAT/AD values in REF,
  ALT order. When their sum is positive, calculate
  `AD_alt / (AD_ref + AD_alt)`. Each usable genotype contributes one
  fraction, not a pooled read count. Report eligible heterozygotes and
  usable, missing, invalid and zero-sum AD counts; zero-sum balance is
  undefined, not zero. If no balance is usable, the distribution is
  unavailable. Retain read-support information for interpreting the
  distribution.
- **Heterozygosity:** divide the number of fully called diploid
  heterozygous genotypes by the number of fully called diploid genotypes.
  Include either phase or allele order; count missing and partially missing
  GTs separately. Retain eligible, called, missing and heterozygous counts.
  If no genotype is called, the fraction is undefined.

The raw allele-balance summary is still conditional on the caller's
heterozygous GTs and usable AD; it is not an unbiased sample of all
genotypes. Low read support, mapping bias and calling errors may affect the
distribution. Heterozygosity is conditional on emitted variant records,
not per-base diversity. Neither metric alone diagnoses sample quality.

A reviewed site-quality or genotype-masked view can later provide a
separately labelled sensitivity comparison. Report its record and genotype
counts alongside the raw results; no thresholds or such view are selected
yet. Compute machine-readable summaries independently of interactive
plotting, while allowing both metrics to share a VCF pass. Preserve the view
ID and sample identity, bin definitions and missing/undefined states;
support-dependent or arbitrary-threshold plots require suitable retained
joint data or recomputation.

### Consumer: per-sample rare-variant burden

Rare-variant burden is a secondary cohort-relative consumer of the same raw
view. It is not a different or additional view: it is a statistic recomputed
from the resolved sample set and fully called diploid genotypes.

- Recompute each site's cohort `AC`, `AN` and called-allele count after
  masking or sample changes; do not reuse original joint-call INFO values.
- Count ALT alleles observed exactly once among fully called genotypes and
  assign the sole copy to its carrier.
- Report private doubletons separately at `AC=2` sites where the full two
  copies occur in one fully called homozygous sample.
- Retain eligible, fully called, partially missing and fully missing
  genotype counts, plus carrier-site and allele counts. Record
  ALT/reference, allele/site and genotype units explicitly.
- Preserve both absolute and defined normalized counts. An extreme normalized
  count must not be interpreted as a quality failure because a small call
  denominator can itself drive the result.
- Optionally retain carrier-site identifiers or a cohort-indexed carrier
  table for review, but do not require per-site rows for every default
  machine-readable summary.

No threshold or automatic exclusion is defined for the default raw view.
Do not add site `QUAL/FILTER`, FORMAT DP/GQ/AD, allele-balance or alignment
coverage filters to this shared view.

A later per-site quality view, per-genotype DP/GQ/AD view or
coverage/callability view may provide sensitivity. Each is a separate
resolved view with explicit predicates and missing-value behavior. Per-sample
coverage from BAM/CRAM or gVCF reference blocks is not equivalent to
FORMAT/DP. Recompute cohort allele counts and denominators for every selected
view; do not reuse original joint-call INFO values.

Linked carrier sites can support review of missingness, DP/GQ, AD balance,
mapping evidence and relatedness across raw and sensitivity views; they do
not diagnose a cause.

## Reuse and change

For interactive QC, retain the raw resolved view and each explicitly approved
or proposed sensitivity view. The review interface should join sample metrics
to alignment, site-quality and coverage evidence, and may later surface PCA,
sex-calling, relatedness or contamination results only with their own marker
and sample scopes. It must not present a threshold or outlier as a combined
cross-metric finding unless the underlying joins and denominators are
auditable.

The first interactive QC report does not itself finalize a machine-readable
review-decision format. If or when a downstream handoff is implemented, a
review decision should identify, for each downstream use: sample exclusions,
sequence or interval scope, site and genotype predicates, population
assignments and the resolved view ID. The downstream workflow could then
consume that record and recompute affected allele counts, sample summaries,
masks and biological analyses. Changing a display setting alone should not
change downstream inputs; changing the resolved view or approved decision
should.

Each later metric should name its required view and add only its own
measurement-specific conditions. Reuse a resolved view only when its input,
sample set, record selection, genotype policy and ploidy scope match. For
example, a later PCA panel may add reviewed quality criteria and LD pruning;
it is a different view. Keep the raw view available when comparing a
quality-selected or genotype-masked alternative, and label their distinct
denominators.

A sample-set, sequence, site or genotype-policy change creates a distinct
resolved view and requires recomputation of affected metrics. Cohort-derived
allele counts must be recomputed from the selected GTs; original joint-call
INFO annotations are not automatically recalculated by subsetting. The
algorithm for a quality-selected view, numerical thresholds, decision-record
format and materialization strategy remain open.

## Conservative PLINK base-view template

This is a **provisional downstream-analysis sensitivity view**, not a change
to the raw panel and not an established hard-filtering default. It prepares a
strict but auditable panel for PCA and relatedness; it must be resolved and
compared with the raw view before downstream use.

```yaml
policy: conservative-plink-biallelic-snp
base_view: raw-diploid-biallelic-snps
site_quality:
  qual: keep_if_greater_equal 30
  qd: keep_if_greater_equal 2.0
  fs: keep_if_less_equal 60.0
  sor: keep_if_less_equal 3.0
  mq: keep_if_greater_equal 40.0
  mq_rank_sum: keep_if_greater_equal -12.5
  read_pos_rank_sum: keep_if_greater_equal -8.0
  existing_filter: fail_only_explicitly_reviewed_fail_states
  unavailable_annotation: no_pass_or_fail_assignment
genotypes:
  expected_ploidy: diploid
  gq_primary_sensitivity: [20, 30]
  dp: no_fixed_cutoff_pending_distribution_review
  ad: no_fixed_support_cutoff_pending_distribution_review
  failed_or_missing: missing
missingness_sensitivity:
  site_missing_rate: [0.05, 0.10, 0.20]
  sample_missing_rate: [0.05, 0.10, 0.20]
analysis_specific:
  rare_variant: optional_mac_2_sensitivity
  ld_pruning: [none, pruned]
  population_or_founder_frequencies: recompute_on_final_samples
```

The GATK-inspired site criteria are reference points for the supplied
HaplotypeCaller calls, not validated truth thresholds for another caller or
taxon. The strict policy should:

- apply a site criterion only when the annotation is available and valid;
- treat an unavailable or non-finite value as unavailable, not passing;
- retain the original `FILTER` values and distinguish `.` from `PASS`;
- omit universal INFO/DP or FORMAT/DP cutoffs until coverage distributions
  are reviewed;
- mask eligible diploid calls failing the selected GQ predicate as missing;
- retain source records and only exclude sites that fail the separate site
  policy.

GQ 20 and GQ 30 are sensitivity candidates, not adopted defaults. GQ does
not replace FORMAT/DP or alignment coverage. DP and GQ may disagree on which
calls need review, so both distributions should be preserved.

Missingness should be evaluated separately at the site and sample level.
The 5%, 10% and 20% values are sensitivity candidates, not defaults. Apply
site filters only after the site policy and genotype mask are resolved, and
apply sample exclusions only by explicit review. Recompute AC/AN, marker
counts and per-pair joint-site counts after every change.

Before approval, compare at least:

1. raw GATK records versus the conservative site view;
2. GQ 20 versus GQ 30 with each missingness candidate;
3. MAC ≥2 versus a relaxed rare-marker policy for PCA and relatedness;
4. LD-pruned versus unpruned markers;
5. stability of PCA sample geometry and pairwise kinship/concordance.

Do not convert a more stringent panel into a quality result or automatically
exclude a sample. Escalate a sample only if several direct sample metrics,
joint pairwise denominators and downstream sensitivity agree.
