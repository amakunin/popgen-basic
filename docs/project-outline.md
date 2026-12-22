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
complex to navigate by hand. The project decomposes it into automated tasks
driven only by a simple sample manifest and an analysis setup, with an explicit
human-review step on initial QC results (notebook-based, with configurable
cutoffs and exclusions, and optional labelling of PCA clusters as populations)
after which final results and an interactive HTML report are regenerated. The
primary user is the author; the codebase should stay lean and navigable without
assistance.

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

The aim is a solution that works within reasonable bounds of this envelope,
not a design optimized around one selected dataset. These points were supplied
for scoping on 2026-12-15; see [the decision log](decision-log.md).

### Inputs and upstream products

Current alignment and genotyping products are supplied by the Sarek pipeline.
Duplicate-marked alignments are available. The current joint variant calls use
GATK HaplotypeCaller as implemented by Sarek, which is the primary option for
now because it is the only approach currently available to run at scale.
Per-sample gVCFs are also available as standard Sarek pipeline outputs.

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
   supported checks for duplicates, relatives, swaps or contamination.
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

The proposed exploratory cycle is to validate inputs and summarize QC and
accessibility; inspect initial genome-wide results; review flags and sampling
structure; explicitly record any exclusions; decide whether population labels
are justified; select filters, masks and windows based on diagnostics; then
rerun with a versioned configuration.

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

## Candidate architecture and delivery sequence

The suggested layout separates the workflow, configuration, modules,
subworkflows, thin command-line entry points and an importable Python package.
The exact layout is explicitly allowed to evolve; the key proposed boundary is
that statistical functions can be tested without running the workflow engine.
The author currently leans toward Snakemake for code navigability, while
Nextflow has stronger existing support on the target server.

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
- Record the Snakemake, executor/plugin and software-environment versions, the
  commands/configuration needed to run it, and any site support or manual steps
  required.

Consider the spike successful if LSF schedules the dependent jobs, both
environments run reproducibly, declared outputs are produced correctly, and
failures are visible rather than silently treated as success. The result should
inform the workflow-manager decision; it does not require supporting both
engines.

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
QC and callability; run PCA and relatedness without predefined populations;
calculate at least one defensible diversity and differentiation measure;
include callability/missingness in window summaries; preserve configuration,
exclusion decisions and provenance; and work locally and on the target LSF
environment.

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
- What reproducibility, testing, release, support and maintenance expectations
  should define a usable project?

Record answers and resulting changes in [the decision log](decision-log.md).
