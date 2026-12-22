# Project decision log

This log records choices made while scoping the exploratory population-genomics
project. The preliminary outline is a proposal, not evidence that a choice has
been approved. The current baseline is summarized in [the project outline](project-outline.md).

## How to use this log

- Keep unresolved questions open until the relevant people agree on an answer.
- For each decision, record its status, date, context, options considered,
  outcome, rationale and consequences.
- Link decisions to affected requirements or implementation work where useful.
- When a decision changes, add a superseding entry and explain what changed;
  retain the earlier rationale rather than silently rewriting history.

## Decisions

No irreversible technology or implementation decisions have been confirmed.
The following working directions record the current project framing and
genotype-calling scope.

### D-001: Motivation and operating model

- **Status:** Working direction
- **Date:** 2026-12-15
- **Context:** Characterising population structure and genome-wide variation
  for a set of samples from a new species with a high-quality reference genome
  is a seemingly straightforward task whose practical complexity is hard to
  navigate. The analysis-area breakdown in the project outline is intended to
  decompose it into automatable tasks.
- **Decision:** Build the project as a set of automated analysis tasks guided
  only by a simple sample manifest and an analysis setup/configuration. Include
  an explicit human-review step on the initial QC results, after which final
  results and reports are regenerated with problematic samples excluded and,
  where justified, with population labels assigned.
- **Rationale:** Automation removes repeated manual navigation of the same
  steps across species; the review step keeps biologically consequential
  decisions (sample exclusion, population definition) visible rather than
  inferred.
- **Users and ergonomics (2026-12-15):** Primarily the author, with a strong
  preference for a lean codebase that can be navigated without help. Invest in
  readability over configuration ergonomics for third parties.
- **Review step (2026-12-15):** Modelled on the author's existing Jupyter QC
  notebooks: configurable cutoffs (e.g. median coverage, fraction of genome at
  >=10x) and configurable exclusions (e.g. PCA outliers, close relatives).
  Labelling PCA clusters as a population definition is a desired output of the
  review step. No current use case for region focus; zoomable HTML windowed
  scans are sufficient, so region focus is dropped from the review step.
- **End product (2026-12-15):** An interactive visual HTML report (PCA;
  windowed accessibility, variant density, heterozygosity, local PCA, pi, FST,
  G123 and similar) with the underlying tabular data accessible. Scoping the
  statistic list is a future step (D-003). No bespoke downstream analysis is
  currently planned.
- **Consequences and follow-up:**
  - The workflow needs at least two stages separated by an explicit,
    machine-readable decision record (exclusions with reasons, optional
    population labels). The review notebook reads stage-1 outputs and writes
    that record; stage 2 consumes it without re-running stage 1.
  - Thresholds used in the review notebook belong in the shared configuration,
    not only in notebook cells, so that the effective configuration preserved
    per run matches what was actually applied.
  - Excluding samples changes joint quantities (allele frequencies, PCA,
    relatedness, shared masks, FST), so "regenerating reports" implies
    recomputing the affected statistics, not merely re-rendering. Design the
    stage boundary and caching so cheap re-rendering and genuine recomputation
    are distinguishable.
  - Population labels from PCA clusters are optional and must be recorded as a
    reviewer decision, consistent with the principle of not imposing discrete
    populations where structure is continuous or weak.
  - Treat tidy per-statistic tables (with denominators) as the stable output
    contract and the HTML report as a renderer over them. This is not for
    hypothetical bespoke analyses; it is what makes the report testable,
    regenerable and reusable when follow-up questions arise.
  - Still open: form of the decision record; how the review notebook is
    versioned and reproduced per run.

### D-008: Primary callset and future caller comparison

- **Status:** Working direction
- **Date:** 2026-12-15
- **Context:** The population-genomics analysis consumes upstream joint-called
  variants. The current scalable calling path is Sarek's GATK HaplotypeCaller.
- **Options considered:** GATK HaplotypeCaller, multisample FreeBayes, and
  DeepVariant gVCFs jointly genotyped with GLnexus.
- **Decision:** Use Sarek GATK HaplotypeCaller joint calls as the primary
  starting point for now. Sarek per-sample gVCFs are also available as standard
  outputs. Retain FreeBayes and DeepVariant/GLnexus as potential future
  comparison paths, not as current implementation requirements.
- **Rationale:** GATK is the only approach currently available to run at scale.
  A practical comparison could show whether format differences and imperfect
  genotype concordance affect high-level QC, population-structure and
  genome-signature outcomes.
- **Consequences and follow-up:** Determine each analysis tool's all-site and
  reference-confidence requirements; evaluate per-sample and shared
  callability masks, including whether gVCFs contribute to them. If a caller
  comparison is undertaken, use matched data and evaluate both genotype-level
  concordance and effects on the specified population-genomic results.
  Caller-specific formats and annotations will need evaluation.

## Open discussion

| ID | Topic | Current state | What needs to be established |
| --- | --- | --- | --- |
| D-001 | Intended users and deliverable | Working direction recorded 2026-12-15 (see Decisions) | Who beyond the author runs it and with what expertise; form of the review step; whether reports or reusable tables are the primary end product |
| D-002 | Target dataset envelope and input contract | Partially specified on 2026-12-15; GATK is the working primary path, gVCF use is method-dependent, and a later comparison is envisioned | Clarify callability-mask inputs/methods, alignment role, comparison inputs/outputs, and any explicit upper bound for cohorts in the thousands |
| D-003 | Initial analysis scope | Open | Which QC, structure, diversity, differentiation and reporting outputs are must-haves versus later/optional |
| D-004 | Execution and software distribution | Linux/LSF is required; Singularity and a Nextflow LSF config are reported available, but site-specific details remain open | Confirm LSF resource and shared-storage conventions, image pull/cache behavior, and Conda availability on compute nodes |
| D-005 | Data governance and sharing | Open | Whether metadata or outputs have access, privacy, location-sensitivity or retention constraints |
| D-006 | Reproducibility and maintenance | Open | Expected tests, validation, versioning, releases, support and ownership |
| D-007 | Technology choices | Open; author leans towards Snakemake for code navigability, with an LSF validation spike scoped but deferred | Run the bounded Snakemake-on-LSF spike after D-004 site details are clarified; decide workflow manager based on reliability and operational burden, not in isolation |

## Execution environment and workflow-manager spike

Environment facts and preferences reported on 2026-12-15:

- Linux with LSF is the required execution environment.
- Singularity is usable; Nextflow LSF configuration setup is fully operational, and nf-core development
  environments are available.
- Snakemake support is more limited. It has had LSF problems historically,
  but has not been tested recently.
- The author prefers to keep Snakemake as the leading option for code
  navigability unless testing reveals a concrete blocker.
- Singularity is preferred for single-tool processes when suitable images are
  available. Conda is acceptable as a duplicate/fallback and may initially be
  the main environment for Python processes with several dependencies; custom
  images may be considered later.

The Snakemake test is intentionally deferred until site-specific LSF resource
syntax, shared storage, image pull/cache behavior and Conda availability on
compute nodes are clarified. The bounded test is described in the
[project outline](project-outline.md). It should exercise dependent LSF jobs,
one Singularity-based tool process, one multi-dependency Python Conda process,
data staging, resource declarations, logs and visible failure handling on
small synthetic or otherwise non-sensitive inputs. Record versions, commands,
configuration and any required site support. Success means correct, reproducible
outputs and reliable scheduler/error behavior; it is a feasibility check, not
a throughput benchmark or a commitment to maintain two workflow engines.

## User-stated scope and input facts

Recorded on 2026-12-15; these define the current target envelope, not a
selection of tools or a complete input contract:

- The project should work across a reasonable range of target datasets rather
  than being designed around one proof-of-concept dataset.
- Diploid data only are in scope. Generalizing to other ploidy levels is out of
  scope; a hard diploidy limit is acceptable.
- Currently available insect datasets have genome sizes around 0.2-2 Gbp.
- Most datasets have 20-100 samples; some may have thousands. If a tool imposes
  an upper bound, evaluate and document it explicitly.
- Assemblies are expected to be largely chromosomal. Analyses can often be
  limited to chromosomal sequence, and this restriction may sometimes already
  have been applied during upstream variant calling.
- Alignment and genotyping are currently supplied by Sarek. Duplicate-marked
  alignments are available.
- Current joint calls use Sarek's GATK HaplotypeCaller implementation.
- GATK is the working primary option because it is currently the only approach
  the user can run at scale. Per-sample gVCFs are available as standard Sarek
  outputs.
- The role of gVCFs depends on whether selected analysis tools require
  all-site/reference-confidence information. Per-sample and shared callability
  masks may be needed; whether and how to derive them from gVCFs remains open.
- Possible alternatives are external multisample FreeBayes calls, and, less
  likely, Sarek-produced DeepVariant gVCFs jointly genotyped with GLnexus.
- A practical comparison may later assess genotype concordance and effects on
  high-level QC, population structure and genome-signature results.
- The analysis starts from joint-called VCF/BCF; variant calling remains
  upstream.
- Chromosomal sequence should be selectable with a configurable contig
  allowlist, while accommodating calls already restricted upstream.
- The role and required/optional status of duplicate-marked alignments are
  undecided.

The exact callability-mask inputs and construction, alignment use, and the
precise scope and controls for a future caller comparison remain open.

## Caller comparison notes

Discussion requested on 2026-12-15; these notes inform D-002 but do not select
a caller:

| Aspect | GATK HaplotypeCaller | FreeBayes |
| --- | --- | --- |
| Core idea | Identifies active regions, locally reassembles reads into candidate haplotypes using an assembly graph, then scores read/haplotype evidence and genotypes. | Uses haplotype observations from aligned reads over dynamic windows and a Bayesian model to infer genotypes/variants across samples. |
| Common cohort workflow | Often runs per sample to produce reference-confidence gVCFs, followed by joint genotyping with GenotypeGVCFs. Check the actual Sarek configuration. | Can call multiple individuals together from their alignments and emit a joint VCF; this is not the same gVCF-plus-joint-genotyper workflow. |
| Practical implication | The intermediate gVCFs can retain reference-confidence evidence used by GATK joint genotyping. A final variants-only VCF still does not enumerate every callable invariant base. | A variants-only output reports putatively polymorphic positions, not a genome-wide callable-reference track. Callability still needs separate evidence. |

Both tools are haplotype-aware and probabilistic; the distinction is not
"haplotype caller versus non-haplotype caller." They differ in how local
haplotypes are generated/evaluated, how multi-sample evidence enters the
calling workflow, and the resulting representations and annotations. Therefore
the same samples may yield different records or genotypes. A VCF/BCF file
format alone does not guarantee equivalent caller semantics or fields.

If more than one caller is compared, use the same samples, reference, regions
and, as far as possible, equivalent input evidence and filters. Check record
representation (including multiallelic/complex variants), genotype and quality
fields, missingness, allele-frequency spectrum and genotype concordance, then
assess effects on QC, population structure and genome-wide/windowed signatures.
Do not treat caller outputs as interchangeable or combine callsets without a
defined harmonization and validation procedure. Tool throughput for cohorts in
the thousands should be benchmarked separately; it cannot be settled from the
model descriptions.

References:

- [GATK HaplotypeCaller documentation](https://gatk.broadinstitute.org/hc/en-us/articles/360037225632-HaplotypeCaller)
- [GATK GenotypeGVCFs documentation](https://gatk.broadinstitute.org/hc/en-us/articles/13832766863259-GenotypeGVCFs)
- [FreeBayes README](https://github.com/freebayes/freebayes/blob/master/README.md)
- [Garrison and Marth, *Haplotype-based variant detection from short-read sequencing*](https://arxiv.org/abs/1207.3907)

## Decision record template

For each confirmed choice, add an entry in this form:

```markdown
### D-NNN: Short decision title

- **Status:** Proposed / Accepted / Superseded
- **Date:** YYYY-MM-DD
- **Context:**
- **Options considered:**
- **Decision:**
- **Rationale:**
- **Consequences and follow-up:**
```
