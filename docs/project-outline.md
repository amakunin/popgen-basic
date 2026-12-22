# Exploratory population-genomics project

**Status:** Preliminary baseline for discussion. User-stated dataset scope is
recorded below; technology and analysis choices are not final commitments.

This brief distills the supplied `popgen_pipeline_dev_guidelines.md` outline.
It is a starting point for decisions, not a finalized specification.

## Purpose

Develop a reusable, exploratory population-genomics workflow for multiple
non-model taxa. It should combine a reference genome, joint-called multisample
variants, sample metadata and, where available, alignment-derived accessibility
data to produce quality-control results, genome-wide summaries and windowed
analyses.

The motivating problem is that characterising population structure and
genome-wide variation for a new species with a good reference is deceptively
complex to navigate by hand. The project decomposes it into automated QC,
human review, and downstream analyses, driven by a sample manifest, analysis
setup and recorded review decisions. The review may use a notebook with
configurable cutoffs and exclusions, and may assign population labels where
justified. The primary user is the author; the codebase should stay lean and
navigable without assistance.

The workflow should support taxa without predefined population labels.
Structure should first be explored from genetic data and then interpreted in
geographic and temporal context. Biologically consequential choices remain
visible and reviewable rather than inferred.

## Proposed principles

These are carried forward from the preliminary outline and remain open to
revision:

- Keep workflow orchestration separate from independently testable analytical
  code. The outline proposes Nextflow for orchestration and Python for the
  analytical layer; the author currently leans towards Snakemake for
  navigability. The choice is deferred to the execution-environment discussion.
- Make configuration, filtering, masking and sample decisions explicit.
  Diagnostic flags must not silently become exclusions or population labels.
- Distinguish input requirements, analysis parameters and scientific
  assumptions. Check feasibility for each requested analysis, both before
  execution and after sample or other relevant inputs change. Distinguish hard
  tool constraints from warnings about scientific adequacy.
- Keep analyses comparable across taxa through shared configuration and output
  conventions, with documented taxon-specific overrides.
- Treat callability and its effective denominators as first-class data.
  Absence from a variants-only file must not be interpreted as callable
  reference.
- Prefer inspectable intermediate data and retain provenance, logs and
  decisions needed to reproduce a run.
- Build incrementally, but validate against representative dataset sizes and
  shapes rather than treating one proof-of-concept run as evidence of general
  support. Avoid unnecessary framework or process granularity.

## Preliminary scope

### Target dataset envelope

The initial target is a range of datasets rather than one proof-of-concept
dataset:

- Diploid datasets only. Supporting other ploidy levels is out of scope; a hard
  diploidy constraint is acceptable.
- Currently available insect datasets have genome sizes of approximately
  0.2-2 Gbp.
- Most datasets have approximately 20-100 samples. Some may have thousands;
  any upper bound imposed by a tool must be evaluated and made explicit.
- Reference genomes are expected to be largely chromosomal. Most analyses may
  be limited to the chromosomal portion; in some cases, variant calling may
  already have applied this restriction upstream.
- The main use case is chromosome-level references from INSDC, whose sequence
  identifiers may differ between assembled chromosomes, organelles and
  unplaced scaffolds. Identifier patterns alone do not establish sequence role.

The aim is a solution that works within reasonable bounds of this envelope,
not a design optimized around one selected dataset. These points were supplied
for scoping on 2026-12-15; see [the decision log](decision-log.md).

### Inputs and upstream products

Current alignment and genotyping products are supplied by the Sarek pipeline.
Duplicate-marked alignments are available. The current joint variant calls use
GATK HaplotypeCaller as implemented by Sarek, which is the primary option for
now because it is the only approach currently available to run at scale.
Per-sample gVCFs are also available as standard Sarek pipeline outputs.
See [variant input format and analysis boundary](variant-inputs.md) for the
inspected cohort VCF, gVCF distinction and open panel/input-contract questions.

Potential alternative call products mentioned for evaluation are multisample
FreeBayes calls generated outside Sarek, and, less likely, DeepVariant gVCFs
produced by Sarek and jointly genotyped with GLnexus. The analysis input
boundary is joint-called VCF/BCF; variant calling remains upstream. These
alternatives are retained for a practical comparison later, not as initial
primary paths. Account for format differences and imperfect genotype
concordance, and assess whether caller choice changes high-level QC,
population-structure or genome-signature results.

The role of gVCFs depends on the all-site information required by each selected
analysis tool. A likely need is to generate per-sample and shared callability
masks, but whether and how gVCFs contribute to those masks remains to be
evaluated. This does not imply that every downstream tool will consume raw
gVCFs directly.

For chromosome-level scope, support a configurable contig allowlist, while
also accommodating inputs whose reference or variant calls have already been
restricted upstream. Whether alignments are optional inputs, required inputs
or out of scope remains undecided.

### Reference inventory and analysis regions

The working direction is a reference inventory logically distinct from
analysis choices, although both may be supplied in one sequence-level
configuration file. Record:

- Assembly accession and version where available, reference FASTA identity,
  and exact sequence IDs and lengths. Check shared IDs and available lengths
  for consistency with the VCF/BCF and, when used, alignments, allowing
  legitimate subsets; resolve aliases explicitly rather than silently.
- Sequence roles such as chromosome, unlocalized or unplaced scaffold,
  organelle, or unknown, with annotation source and uncertainty. Assembly
  reports can inform these annotations. Automated recognition proposes
  classifications for review, with explicit overrides and an unknown option;
  accession patterns alone are not definitive.
- Biological annotations where known, such as autosome or X/Y/Z/W, and the
  presumed sex-determination system, with supporting evidence or uncertainty.
  Do not silently infer biological roles from sequence names.
- Inclusion in named analyses and evidence or uncertainty for the chromosome
  role. Within the diploid scope, an autosome role implies expected ploidy 2;
  that assumption is not proof of uniform biological ploidy throughout the
  sequence. Other roles do not automatically imply diploidy for every sample.

Analyses may use named sequence sets, individual regions, or sets of regions.
Record their exact membership or intervals and the reference version alongside
results and relevant denominators. Validate sequence IDs, coordinates and
bounds, and make conversions between coordinate conventions explicit.
Allow reviewed interval exclusions for known within-sequence exceptions;
unknown exception locations must remain visible as uncertainty. The file
format, metadata sources and review mechanism remain open. Sequences with VCF
records require an explicit include/exclude decision; reference sequences
without VCF records need no per-sequence configuration. Absence of variant
records is not evidence that a sequence is uncallable.

Sex calling from coverage is a possible analysis, not a guarantee of
sex-chromosome genotype support. Sex chromosomes can be hemizygous in some
samples; the project's diploid-only scope requires explicit per-analysis
ploidy checks. How sex inference and such regions fit within the initial scope
remains open.

### Other input requirements from the preliminary outline

The outline proposes these required inputs:

- Reference FASTA and index.
- Joint-called multisample VCF/BCF.
- Sample metadata with stable sample identifiers and, when available,
  coordinates and collection dates.

Potential additional inputs include BAM/CRAM or coverage summaries,
depth/mapping-derived callable intervals, annotation, mappability, repeats,
GC-content and other genome-feature tracks.

The preliminary outline also assumes high-coverage whole-genome sequencing and
a reasonably good reference. Assemblies may contain many scaffolds, although
the current target datasets are expected to be largely chromosomal. Validate
the assumptions for each taxon.

### Analysis areas

1. **Input and variant QC:** sample/site missingness, depth, genotype quality,
   allele balance, heterozygosity, rare variants, mapping concerns, and
   supported checks for duplicates, relatives, swaps or contamination. For
   variant sites, the initial automated QC scope includes distributions of
   available joint-call annotations across all supplied records, with GATK
   hard-filter recommendations shown as reference lines for the current
   caller, not applied as decisions. See the
   [site-QC evaluation](tool-evaluation.md#variant-site-qc-and-evidence-for-callability-masks).
2. **Accessibility and callability:** sample-specific and shared callable
   regions, windows and denominators, with depth and missingness summaries.
3. **Population structure:** exploratory allele-frequency summaries,
   heterozygosity/diversity, distances, PCA, relatedness and justified
   clustering; retain continuous structure where appropriate.
4. **Diversity and differentiation:** candidate measures include π,
   Watterson's theta, Tajima's D, FST, dXY, LD decay, inbreeding and ROH where
   appropriate, with assumptions and denominators reported.
5. **Windowed landscape:** selected statistics alongside callability, depth,
   missingness and variant counts; interpret potential outliers using multiple
   signals and genomic context.
6. **Spatial and temporal context:** use coordinates and dates as explanatory
   metadata rather than predefined groups; parse dates without arbitrary
   binning.

### Human review and interpretation

The current working direction is a three-stage, iterative cycle:

1. **Automated QC** validates inputs and summarizes available sample and
   genome-wide quality evidence. It does not impose a blanket minimum cohort
   size or require population labels. Individual metrics may be undefined
   or unavailable, including for empty or very small inputs, and input
   validity requirements still apply. Report these limitations explicitly.
   Exploratory PCA may inform review when feasible, but is not required for
   QC to complete. The proposed site-QC baseline summarizes the full supplied
   joint callset, preserving existing FILTER states and identifying its sample
   and contig scope; any selected-sequence summary has a separate denominator.
   Its tables and plots support review without automatically filtering sites.
   [Reusable variant views](variant-qc-views.md) connect explicit site and
   genotype policies to sample-QC metrics. The established primary missingness,
   DP/GQ, allele-balance and heterozygosity inputs use a reviewed diploid
   biallelic-SNP panel without new quality or genotype filters; rare-variant
   summary policy is working direction, with output and sensitivity details
   still open.
2. **Interactive evaluation** reviews flags and evidence for accessibility,
   records any exclusions and their reasons, and establishes the mask choices
   for downstream use. Population assignments are optional and require
   explicit review. Assess the implications of these decisions for requested
   analyses. Sample-specific, shared or analysis-specific masks may be needed;
   their inputs and construction remain open. Review genotype QC jointly with
   site-quality, pooled and alignment coverage, PCA, sex-calling and
   relatedness evidence, while retaining each metric's own marker set and
   denominator. Proposed thresholds and masks become an explicit
   machine-readable decision for downstream reproduction; they do not
   automatically become exclusions or population labels.
3. **Downstream analysis** uses the reviewed decisions and relevant inputs
   for structure, diversity, differentiation and windowed results. Check
   requirements again on the data each analysis actually receives. Explicitly
   report requested analyses that cannot run and warnings about weak or
   imbalanced sampling. Continue eligible analyses when possible, but mark
   the overall run incomplete if any requested analysis cannot run.

The stages can be revisited: downstream results may motivate another review
and a new set of results. An outlier flag is evidence for review, not an
automatic exclusion; a PCA cluster is not automatically a population.
Population-dependent analyses require justified assignments, whereas
population-free exploration remains possible.

Sensitivity to sample/site inclusion, filters, masks, relatedness, sampling
imbalance, LD pruning and window size should be assessed. Differentiation
outliers should not be treated as evidence of selection without checking
callability, mapping, diversity and other relevant signals.

## Candidate technology responsibilities

The outline suggests the following division of work. These are candidates to
evaluate, not adopted dependencies:

| Candidate | Proposed responsibility |
| --- | --- |
| BCFtools | VCF/BCF validation, indexing, filtering, normalization, subsetting and summaries |
| PLINK 2 | Conventional genotype QC, LD pruning, PCA, relatedness and distances |
| mosdepth | Alignment-derived depth summaries |
| BEDTools | Callable-interval operations, intersections and genomic windows |
| pixy | Missing-data-aware π, dXY and FST estimates when inputs and masks are suitable |
| Python ecosystem | Custom statistics, integration, summaries, plots and reports |
| scikit-allel | Useful exploratory analytical component where methods fit |
| Nextflow or Snakemake | Candidate orchestration; the workflow manager remains undecided pending an LSF validation spike |

The outline treats PLINK 2 and Python as complementary; mentions sgkit as a
possible later option for chunked/out-of-core work; and considers Hail
unnecessary unless scale or infrastructure warrants distributed analysis.
Versions, suitability and interoperability remain to be validated.
The [tool evaluation](tool-evaluation.md) records the requirements-led
assessment, starting with upstream coverage QC.

## Candidate architecture and delivery sequence

The suggested layout separates the workflow, configuration, modules,
subworkflows, thin command-line entry points and an importable Python package.
The exact layout is explicitly allowed to evolve; the key proposed boundary is
that statistical functions can be tested without running the workflow engine.
Keep metric computation separate from plotting: computation produces
machine-readable summaries and provenance, while interactive QC plots consume
those outputs. This does not require a separate workflow job for every metric.
The author currently leans toward Snakemake for code navigability, while
Nextflow has stronger existing support on the target server.

The working direction is one conceptual project with separately runnable
automated QC and downstream stages, connected by an interactive review and a
machine-readable decision record. No workflow job needs to wait for the review.
The exact repository layout, review interface and record format remain open.
Cache reuse is an optimization, not the scientific record: retain identifiable
inputs, decisions, configurations, software versions and outputs for each
submitted reviewed run. Keep each submitted decision set and distinguish its
results without requiring duplicate copies of unchanged data; temporary
notebook exploration need not be retained. Correct reuse requires explicit
dependencies, and alternative runs must not silently overwrite earlier results.

### Workflow-manager validation spike

Before committing to Snakemake or Nextflow, validate whether a small Snakemake
workflow can run reliably on the target LSF environment. Defer the spike until
the remaining site-specific execution details are clarified. Keep it as a
bounded feasibility check, not a production pipeline or performance benchmark.

The spike should:

- Submit a tiny workflow to LSF with a dependency between at least two jobs.
- Run one single-tool process from a Singularity image and one small Python
  process from a Conda environment with multiple dependencies.
- Exercise input/output staging, resource declarations, logs and failure
  reporting using small synthetic or otherwise non-sensitive test data;
  include a controlled failing job to verify failure propagation.
- Exercise a completed QC-like run, a simulated review decision and a
  downstream run, then change the decision and check which affected and
  unaffected jobs actually rerun. Check that the corresponding results remain
  distinguishable.
- Record the Snakemake, executor/plugin and software-environment versions, the
  commands/configuration needed to run it, and any site support or manual steps
  required.

Consider the spike successful if LSF schedules the dependent jobs, both
environments run reproducibly, declared outputs are produced correctly,
failures are visible, and the simulated review change produces the expected
reruns and distinguishable results. The result should inform the
workflow-manager decision; it does not require supporting both engines.

The site's LSF resource syntax and shared-storage conventions, plus the
availability of image pulls/caches and Conda environments on compute nodes,
remain to be confirmed before running the spike.

The proposed implementation phases are:

1. Define inputs/configuration and implement a vertical slice. Exercise it
   against representative dataset sizes and shapes; do not use one
   proof-of-concept run as a proxy for the full target envelope.
2. Add QC, accessibility and an integrated QC report.
3. Add exploratory structure, diversity and differentiation analyses.
4. Add windowed analyses, annotations, sensitivity summaries and reporting.

The proposed first usable release should validate inputs; produce sample/site
QC and callability; support PCA and relatedness without predefined populations
when their requirements are met;
calculate at least one defensible diversity measure and, when justified
population assignments are available, a differentiation measure;
include callability/missingness in window summaries; preserve configuration,
exclusion decisions and provenance; and work locally and on the target LSF
environment.

The proposed site-QC portion of the QC phase is to evaluate annotation
availability and extraction, then produce reproducible distribution summaries
and review plots with counts, denominators and provenance. A bounded fixture
and representative-scale benchmark precede tool selection. The baseline uses
emitted records only; its output is not itself a callable-genome mask.
Threshold choice, downstream use and mask construction remain separate,
unsettled work.

### First executable QC vertical slice

The implementation should first produce one end-to-end, reviewable QC report
before expanding downstream analyses or finalizing a review-result schema.
The initial slice is:

1. Validate the exact joint VCF/BCF, reference identity and sample IDs.
   Reject missing or incompatible required inputs and report unsupported
   sequence, allele, ploidy or FORMAT states.
2. Resolve the raw diploid biallelic-SNP view and retain its record, genotype,
   sequence and duplicate/shared-position counts.
3. Generate the raw site baseline and per-sample missingness, DP/GQ, allele
   balance, heterozygosity and rare-variant summaries.
4. Join alignment-derived sample coverage and mapping evidence to the sample
   QC table using stable sample IDs.
5. Derive the provisional conservative shared PLINK view for PCA and
   relatedness. Apply the separate GQ and missingness sensitivity candidates
   as explicitly identified views, not as silently equivalent datasets.
6. Run PCA and pairwise relatedness/concordance on the conservative and
   sensitivity panels, retaining marker counts and joint-pair denominators.
7. Aggregate the resulting tables, distributions and pairwise results into an
   interactive QC report with linked sample and pair views.

The endpoint of this slice is the interactive evidence report, not a
machine-readable review decision or downstream rerun system. Recording
review choices, exclusions and final downstream masks remains a separate
problem until representative report results and the post-QC analysis scope
are known. The report may provide provisional flags or comparisons, but must
distinguish them from approved decisions.

Keep the raw and sensitivity data identifiable and do not overwrite earlier
outputs. Each view should retain input, reference, sample, sequence, filter,
tool and configuration provenance. The vertical slice should be tested with
the 22-sample supplied cohort and bounded synthetic fixtures before
considering the target-envelope behavior validated.

## Questions not settled by the outline

These topics should be discussed before treating the proposed scope or stack as
requirements:

- Who will run and maintain the workflow, and what level of command-line or
  computational expertise can be assumed?
- Is the primary deliverable a reusable pipeline, per-taxon analysis,
  publication-ready report, or some combination?
- How should the available per-sample gVCFs contribute to downstream analyses
  and callability assessment?
- How should a later caller comparison control inputs and assess effects on
  genotype concordance, QC, population structure and genome-wide signatures?
- Should duplicate-marked alignments be optional inputs for QC, depth and
  accessibility, be required, or remain outside this project's input scope?
- What compute environments are actually required beyond the proposed local
  and LSF profiles, and what container/software policies apply?
- Are sample metadata or genomic outputs subject to access, privacy,
  location-sensitive or sharing restrictions?
- Which analyses and outputs are essential for the first release, and which
  should remain optional or deferred?
- How should an incomplete run be communicated to users and automation,
  including its process exit status?
- How should reviewed alternatives, their decision records and their results
  be identified and stored without unnecessary duplication or recomputation?
- What reproducibility, testing, release, support and maintenance expectations
  should define a usable project?

Record answers and resulting changes in [the decision log](decision-log.md).
