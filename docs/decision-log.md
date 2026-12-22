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
The following working directions record the current project framing,
genotype-calling scope and analysis stages.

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
  review step. The initial plan had no separate region-focus workflow; later
  D-011 and D-013 added reference/analysis-region configuration. Region
  inspection remains available to the implementation plan through windowed
  summaries and reviewed intervals rather than as an inferred exclusion.
- **End product (2026-12-15):** An interactive visual HTML report (PCA;
  windowed accessibility, variant density, heterozygosity, local PCA, pi, FST,
  G123 and similar) with the underlying tabular data accessible. Scoping the
  statistic list is a future step (D-003). No bespoke downstream analysis is
  currently planned.
- **Consequences and follow-up:**
  - The workflow needs at least two stages separated by an explicit,
    stage boundary (exclusions with reasons, optional population labels).
    D-009 refines this into three conceptual stages and D-021 defers the
    machine-readable decision-record format until representative QC reports
    and post-QC analysis requirements are available. The review stage must
    nevertheless keep proposed choices separate from approved downstream
    state. A later record may then drive recomputation of affected work.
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
  - Still open: form of the downstream decision record, if required; how the
    review interface is versioned and reproduced per run.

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

### D-009: Iterative analysis stages and requirements

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** The nf-core/popgenetics trial highlighted that different
  analyses have different sample, population and parameter requirements.
  Review and sample exclusions can change their feasibility after initial QC.
- **Options considered:** A continuous automated run with review embedded in
  it; three independently maintained projects; one conceptual project with
  separately runnable automated stages and an interactive review between them.
- **Decision:** Use three conceptual stages: automated QC; interactive
  evaluation and recorded decisions; and downstream biological analyses.
  Prefer one conceptual project with separately runnable automated QC and
  downstream stages, without keeping a workflow job running during review.
  D-021 defines the first implementation endpoint as an interactive QC
  report; the machine-readable decision stage remains deferred until post-QC
  scope is established. This refines D-001; repository layout, interface and
  workflow engine remain open.
- **Rationale:** Review keeps exclusions, accessibility and population
  assignments explicit, while separating execution lets users revisit
  decisions and reuse unaffected work where the engine and declared
  dependencies allow it.
- **Consequences and follow-up:**
  - QC has no blanket minimum cohort size or population-label requirement.
    Input validity still matters, and unavailable or undefined metrics must
    be reported. Exploratory PCA may aid review when feasible.
  - Flags do not automatically exclude samples or define populations. When a
    downstream review stage is implemented, it will record exclusions with
    reasons, optional assignments and accessibility decisions. D-021 defers
    the implementation of that review/decision handoff until representative
    QC reports exist. Mask types, inputs and construction remain open.
  - Check each requested analysis's requirements before execution and again
    after changes to its inputs. Separate hard constraints from scientific
    adequacy warnings. Population-dependent analyses require justified
    assignments; population-free exploration does not.
  - If a requested downstream analysis cannot run, continue eligible analyses
    where possible, explicitly report the unavailable analysis and mark the
    overall run incomplete (agreed 2026-12-22). How incompleteness is
    communicated to automation, including exit status, remains open.
  - Identify and retain the input, QC evidence, decisions, configuration,
    software versions and outputs associated with each submitted reviewed run.
    Keep each submitted decision set and distinguish its results without
    requiring duplicate copies of unchanged data (agreed 2026-12-22).
    Temporary notebook exploration need not be retained. Cache reuse is not a
    substitute for this scientific record.
  - Test a simulated review and rerun as part of the deferred LSF spike,
    including affected and unaffected jobs and distinguishable results.
  - Still open: review-interface design and storage/identification of
    alternative runs; communication of incomplete runs; specific per-analysis
    requirements and scientific-adequacy criteria. The downstream
    decision-record format is deferred to D-030.

### D-010: Requirements-led tool evaluation

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** Candidate QC and population-genomic tools have different input,
  missingness, mask and output requirements; the initial analysis scope is
  still being established.
- **Options considered:** A comprehensive survey before implementation;
  selecting tools while building the full workflow; a bounded requirements-led
  review followed by a representative practical spike.
- **Decision:** Start with a small set of metrics and compare plausible tools
  and existing upstream outputs against their requirements. Follow the review
  with a focused practical spike, then expand the evaluation as other analyses
  enter scope. Begin with median depth and breadth at 10x from Sarek outputs.
- **Rationale:** This exposes consequential input and denominator constraints
  without committing to a broad survey or prematurely selecting the stack.
- **Consequences and follow-up:** Record evidence and open questions in
  [the tool evaluation](tool-evaluation.md). Initial inspection found candidate
  coverage distributions and windowed means in the supplied reports; verify
  their provenance before choosing whether to reuse or recompute them. Show
  both whole-reference and explicitly selected-chromosome coverage summaries
  for sample QC (agreed 2026-12-22). Inspection of the supplied duplicate,
  samtools and fastp reports (2026-12-22) found mapping rate to be the most
  discriminating sample-level metric in that cohort, duplicate rates with
  incompatible denominators across tools, and an error rate that is a
  comparative proxy rather than a divergence estimate; see the tool
  evaluation. The scoped dataset-wide variant-site baseline and per-sample
  genotype, rare-variant, PCA and relatedness evaluations are recorded
  separately in the tool evaluation. These remain working assessments, not
  selected tools or evidence that extraction and implementation have run.
  Site thresholds, quality-filter interaction with downstream analyses,
  callability-mask construction and spike design remain open.

### D-011: Reference inventory and analysis regions

- **Status:** Working direction; refined by D-013 and D-015
- **Date:** 2026-12-22
- **Context:** The main use case is chromosome-level INSDC references,
  potentially containing organelles and unplaced scaffolds as well as
  chromosomes. Analyses may use individual regions or different sequence sets;
  sex-chromosome annotations may support sex calling.
- **Options considered:** Infer sequence roles from identifiers; require all
  roles to be supplied manually; use reference metadata and automated
  suggestions with explicit review and overrides.
- **Decision:** Maintain a reference inventory separate from analysis
  configuration. Record reference and sequence identities, lengths, sequence
  roles and available biological annotations with sources and uncertainty.
  Allow unknown roles and explicit overrides; identifier patterns alone are
  not definitive. Record named analysis sets and intervals with their
  reference version and use them consistently in results and denominators.
- **Rationale:** Chromosome and organelle identifiers can follow different
  conventions, but a sequence name alone does not reliably establish its
  biological role. Explicit scopes make analyses and coverage summaries
  interpretable and reproducible.
- **Consequences and follow-up:**
  - Check shared sequence IDs and available lengths against VCF/BCF and
    alignments where applicable, allowing legitimate subsets; handle aliases
    explicitly. Validate region coordinates, bounds and coordinate-convention
    conversions.
  - Record known autosome and X/Y/Z/W assignments, sex-determination system,
    evidence and uncertainty. Automated recognition proposes annotations for
    review, not silent biological assignments.
  - Coverage-based sex inference and sex-chromosome genotype analyses have
    different requirements. Sex chromosomes may be hemizygous; labelling them
    does not override the diploid-only scope or per-analysis ploidy checks.
  - Still open: inventory format, metadata sources, annotation and review
    mechanisms, exact named sets and region inputs, and whether or how sex
    inference and sex-chromosome regions enter the initial analysis scope.
  - Reference: [NCBI genome sequence report](https://trace.ncbi.nlm.nih.gov/datasets/docs/v2/reference-docs/data-reports/genome-sequence/).

### D-012: Shared variant views for sample QC

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** Different sample-QC metrics may need the same variant panel or
  different site and genotype policies. Aggregate variant-QC plots alone do
  not define the records consumed by a metric.
- **Options considered:** A universal filtered callset; independent filtering
  inside each metric; reusable, explicitly described views with
  metric-specific requirements.
- **Decision:** Define reusable variant views with separate site and genotype
  policies, and have metrics reference the resolved view they consume. Use a
  reviewed diploid biallelic-SNP record panel for the primary raw per-sample
  missingness comparison, without new site-quality, genotype or
  site-missingness filters. Keep a separate quality-selected comparison
  possible once its policy is reviewed.
- **Rationale:** A shared contract avoids duplicated, inconsistent selection
  while allowing analyses with different requirements to use different views.
  The raw baseline keeps sample missingness visible rather than filtering it
  away.
- **Consequences and follow-up:** The
  [view contract](variant-qc-views.md) defines required provenance,
  selection, counts and missingness semantics. Review sequence roles and
  biological ploidy and validate the representation before resolving the
  template. D-013 records the sequence configuration and D-014 records
  duplicate handling. Missingness is among emitted variant
  records, not genome-wide callability. D-016 and D-017 extend this same
  resolved raw view to genotype DP/GQ and allele-balance/heterozygosity
  consumers. D-020 adds a provisional conservative PCA/relatedness sensitivity
  panel. Quality threshold adoption, rare-variant normalization and
  carrier-site output, implementation and materialization remain open.

### D-013: Sequence-level analysis configuration

- **Status:** Working direction; refined by D-015
- **Date:** 2026-12-22
- **Context:** The user wants to provide ploidy per sequence ID together with
  other sequence annotations and inclusion in analyses. Ploidy or biological
  roles may be uncertain or vary within a sequence.
- **Options considered:** Assume diploidy from GT encoding or sequence names;
  require fully known biological roles; accept an explicit sequence-level
  configuration with recorded assumptions and reviewed interval exclusions.
- **Decision:** Accept user-supplied sequence-level expected ploidy,
  annotations and named-analysis inclusion. Keep reference inventory facts and
  analysis choices logically distinct, while allowing them in the same file.
  Permit reviewed exclusions for known within-sequence exceptions; record
  unresolved intervals and provisional ploidy as warnings.
- **Rationale:** An explicit user-supplied scope supports non-model references
  without silently declaring all sequences autosomal or assuming that a
  chromosome-wide setting proves uniform biological ploidy.
- **Consequences and follow-up:** For the example cohort, the user reports
  that joint calling covered only three chromosomes, with non-chromosomal and
  mitochondrial sequences excluded upstream. Their autosomal/sex roles are
  unknown; configure all three as provisionally diploid for raw SNP
  missingness. A sex-determination locus is on one, but not the full
  chromosome; its location is unknown. No interval is excluded on that basis
  until coordinates are supplied, and the assumption must remain visible.
  See [sequence configuration](variant-qc-views.md#sequence-configuration).
  File schema, sources and review mechanism remain open.

### D-014: Raw SNP panel record conflicts

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** Multiple VCF records can represent the same variant key or
  distinct biallelic SNPs at one position, affecting record-based missingness.
- **Options considered:** Retain all records; collapse duplicates; stop on
  repeated keys and exclude positions with distinct SNP keys.
- **Decision:** Within the candidate raw SNP panel, stop and report any
  repeated sequence/position/REF/ALT key, including identical records. At a
  position with multiple distinct biallelic SNP keys, exclude all candidate
  SNP records at that position and report the exclusion.
- **Rationale:** Repeated keys require explicit resolution, while excluding
  shared positions prevents counting the same locus more than once without
  trying to reconstruct a multiallelic call.
- **Consequences and follow-up:** The
  [conflict policy](variant-qc-views.md#duplicate-and-shared-position-policy)
  defines scope and order. The inspected joint VCF has no repeated positions;
  validate the behavior on a controlled fixture and other inputs. These rules
  do not define normalization or duplicate handling for unrelated record
  classes and analyses.

### D-015: Role-derived ploidy and configuration scope

- **Status:** Working direction; refines D-011 and D-013
- **Date:** 2026-12-22
- **Context:** The user proposed deriving ploidy from chromosome role and
  avoiding per-sequence configuration for potentially hundreds of reference
  contigs absent from the joint callset.
- **Options considered:** Explicit ploidy and status for every reference
  sequence; role-derived ploidy for the diploid analysis with configuration
  limited to sequences that have VCF records.
- **Decision:** In the diploid workflow, a user-designated autosome implies
  expected ploidy 2; retain the assignment's provenance and uncertainty
  rather than requiring separate ploidy and status fields. Require an
  explicit include/exclude decision for each sequence with VCF records and
  report an error for an unconfigured record-bearing sequence. Reference
  sequences without VCF records need no per-sequence configuration.
- **Rationale:** This reduces redundant input while avoiding silent loss of
  variant records. Absence of VCF records is not a callability determination.
- **Consequences and follow-up:** For the example, the user supplies assembly
  name `idSylCinc2.1` and accession `GCA_963854165.1` and proposes treating
  all three record-bearing chromosomes as autosomes. Treat these roles as
  provisional and retain the unresolved sex-determination-locus warning;
  verify the actual reference file identity. Other chromosome roles do not
  by themselves establish diploidy across the cohort. See the
  [sequence configuration](variant-qc-views.md#sequence-configuration).

### D-016: Genotype DP/GQ and QC plotting

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** Genotype depth and quality are related but measure different
  properties. Interactive QC needs their distributions without making plots
  the only place where statistics are calculated.
- **Options considered:** A combined metric with plotting embedded in its
  calculation; separate metric definitions and a shared computation pass,
  with plotting as a separate consumer.
- **Decision:** Treat DP and GQ as separate metrics on the shared raw
  biallelic-SNP view, without additional site-quality, DP or GQ masks.
  Summarize called and missing GTs separately and track field availability
  independently. Separate computation modules from interactive plotting
  modules; the metrics may share a pass or workflow job.
- **Rationale:** The unmasked distributions expose their respective tails,
  while reusable machine-readable results make visualizations testable and
  allow display changes without recalculating the metrics.
- **Consequences and follow-up:** The
  [consumer contract](variant-qc-views.md#consumers-per-sample-genotype-dp-and-gq)
  records denominators and missing-value handling. A separate quality-selected
  sensitivity view, output format, plotting interface, bins and thresholds
  remain open.

### D-017: Raw allele balance and heterozygosity

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** Both metrics can use the same biallelic-SNP panel as other
  sample QC, but allele balance is conditional on called heterozygotes with
  usable AD whereas heterozygosity uses all called genotypes.
- **Options considered:** A quality-masked primary view; separate raw metrics
  on the shared view with a later quality-selected sensitivity comparison.
- **Decision:** Use the shared raw view for both primary metrics, without
  additional site-quality or genotype masking. Preserve their distinct
  eligibility, denominators and missing/undefined counts. Separate
  computation from interactive plotting; the metrics may share a pass.
- **Rationale:** Comparable raw inputs expose the effect of later filtering
  without concealing observations, while distinct definitions prevent
  heterozygote-only allele-balance eligibility from changing the
  heterozygosity denominator.
- **Consequences and follow-up:** The
  [consumer contract](variant-qc-views.md#consumers-per-sample-allele-balance-and-heterozygosity)
  records the definitions and limitations. Quality-selected and
  genotype-masked views, thresholds, support-dependent summaries and
  output formats remain open.

### D-018: Rare-variant burden as secondary sample QC

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** Cohort-rare ALT alleles can provide a sample-localizing
  residual QC signal, but their status changes with missingness, genotype
  masking and cohort membership. In small cohorts, counts are sparse and
  often do not support a meaningful statistical outlier threshold.
- **Options considered:** Treat rare alleles as a primary contamination or
  exclusion screen; omit them from sample QC; or report them as
  secondary, cohort-relative review evidence.
- **Decision:** Use the raw biallelic-SNP view and recomputed cohort allele
  counts for per-sample ALT singleton and private-doubleton summaries.
  Report absolute and defined normalized counts, eligible/called genotype
  denominators and carrier-site review data where practical. Do not define
  a universal cutoff or interpret the result alone as contamination or
  sample failure. Keep per-site and per-genotype quality/coverage masks
  outside the default raw view; define any such mask as a separate resolved
  sensitivity view.
- **Rationale:** Rare-variant burden can localize residual evidence and
  support joint review of missingness, genotype quality, mapping and
  relatedness, but direct metrics answer those failure modes more clearly.
  Leaving it secondary avoids false confidence in sparse, cohort-dependent
  counts.
- **Consequences and follow-up:** Recompute rare counts after sample,
  genotype or site-policy changes. Compare the raw result with an explicitly
  reviewed quality-selected sensitivity view before interpreting outliers.
  Per-site retention, normalized denominators, output format and validation
  remain open. The [rare-variant evaluation](tool-evaluation.md#rare-variant-burden-evaluation)
  records benefits and alternatives.

### D-019: Interactive QC evidence and downstream-policy handoff

- **Status:** Working direction; refined by D-021
- **Date:** 2026-12-22
- **Context:** Automated genotype and site summaries must prepare the
  evidence required for a reviewer to set reasonable sample, genotype and
  site policies for downstream analyses. Interactive QC may also surface
  PCA, sex-calling, relatedness and contamination evidence, with different
  marker sets and denominators.
- **Options considered:** Make an automated outlier threshold the downstream
  result; expose plots only; or retain raw and sensitivity data and have
  interactive review generate a machine-readable, reproducible decision
  record.
- **Decision:** Use interactive evidence review to evaluate genotype, site and
  alignment/callability evidence jointly, test proposed thresholds and masks,
  and preserve pre-review raw results. D-021 establishes the first
  implementation endpoint as the interactive report rather than an approved
  downstream decision record. If a later downstream handoff is implemented,
  its record must identify affected analyses and resolved views and must not
  be inferred from a standalone percentile or outlier flag.
- **Rationale:** Joint review is necessary because sample metrics have
  distinct denominators and can share the same outlier for different reasons.
  A reproducible record prevents threshold choices from becoming implicit
  notebook state and lets downstream stages recompute every affected result.
- **Consequences and follow-up:** The genotype-QC report will join sample
  metrics to alignment, site-quality and coverage evidence and retain
  carrier-site or cohort comparisons where useful. The report and downstream
  workflow will distinguish sample exclusions, population assignments, site
  and genotype masks, sequence scope and sensitivity states. PCA, sex calling
  and relatedness remain separate marker/analysis choices and must not
  silently change the shared QC view. D-021 defers creation of an approved
  downstream decision record until representative report results and
  post-QC analysis scope are known.

### D-020: Conservative shared panel for PCA and relatedness

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** PCA and relatedness both need false-positive-resistant
  biallelic SNP inputs, while the raw biallelic-SNP view remains required
  for descriptive QC. GATK site annotations and FORMAT/GQ provide quality
  evidence, but pooled or genotype DP should not become a universal coverage
  cutoff.
- **Options considered:** Use the raw panel for every downstream analysis;
  add one fixed DP/GQ/site filter immediately; or create a separate
  conservative sensitivity panel with explicit GATK reference criteria and
  open GQ/missingness parameters.
- **Decision:** Create the provisional conservative shared panel documented
  in [the variant-QC view contract](variant-qc-views.md#conservative-plink-base-view-template).
  Starting site criteria are GATK SNP guidance with `QUAL >= 30`,
  `QD >= 2`, `FS <= 60`, `SOR <= 3`, `MQ >= 40`,
  `MQRankSum >= -12.5` and `ReadPosRankSum >= -8`. GQ 20 and GQ 30 and
  site/sample missingness 5%, 10% and 20% are sensitivity values, not
  selected defaults. No fixed INFO/DP or FORMAT/DP cutoff is adopted.
- **Rationale:** GATK quality annotations address site and genotype evidence
  more directly than a median-depth rule. Depth distributions are
  dataset-dependent and need alignment/callability context. A shared
  candidate panel reduces inconsistent quality choices between PCA and
  relatedness while preserving raw and sensitivity views.
- **Consequences and follow-up:** PCA and relatedness receive the same
  conservative base policy, then apply their own MAC/MAF and LD policies.
  Compare GQ and missingness sensitivities and record marker and joint-pair
  denominators. Revisit FORMAT/DP or alignment-derived coverage as a separate
  mask only if stability checks show a coverage-dependent failure. No sample
  exclusion or downstream threshold is approved until interactive review.

### D-021: End-to-end interactive QC vertical slice

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** The first implementation phase needs a bounded, measurable
  endpoint that demonstrates the QC workflow from input validation through
  interactive evidence review. The exact format of a review-result/decision
  record remains deferred until representative results and post-QC analysis
  requirements are available.
- **Options considered:** Begin with isolated metric modules; implement the
  final downstream orchestration and decision record immediately; or implement
  a vertical slice that ends in an interactive QC report.
- **Decision:** Implement the first vertical slice from input validation and
  raw/sensitivity view resolution through site/sample summaries, PCA,
  relatedness and an aggregated interactive QC report. Record flags and
  candidate thresholds in the report, but do not infer an approved exclusion
  or downstream policy.
- **Rationale:** An integrated report exposes incompatible denominators,
  tool conventions and threshold instability before downstream-stage
  implementation. It avoids prematurely specifying a decision-record format
  and keeps this phase focused on reproducible evidence generation.
- **Consequences and follow-up:** The slice should include synthetic fixtures
  and the supplied 22-sample cohort. It must preserve raw and sensitivity view
  provenance and keep all joint pair and marker counts auditable. Review
  decision storage and downstream rerun behavior remain separate future work;
  candidate settings and report flags are not final biological decisions.

### D-022: EVA VCF validation suite as the standards/submission validator

- **Status:** Working direction
- **Date:** 2026-12-22
- **Context:** Variant input validation is required, but a project-maintained
  standards parser would duplicate established VCF tooling and would not
  directly cover publication requirements. The EVA suite validates VCF
  standards and reference compatibility and supports submission-specific
  checks.
- **Options considered:** A project-maintained VCF parser; GATK or bcftools
  alone; EVA `vcf-validator` plus focused independent structural and
  project-policy checks.
- **Decision:** Use the EVA VCF validation suite as the initial standards
  and publication-compatibility validator. Use `vcf_assembly_checker` with the
  confirmed reference FASTA and assembly report, and enable evidence and
  GenBank accession requirements for EVA-preparation runs. Add bcftools for
  independent index/parse/structural checks and GATK `ValidateVariants` for
  GATK caller-aware checks. Keep only project-specific contract checks in
  custom code.
- **Rationale:** This reuses established format, reference and submission
  validation and avoids maintaining a broad standards implementation.
  Independent bcftools and GATK checks still cover structural and
  caller-specific behavior outside or beyond EVA validation.
- **Consequences and follow-up:** Preserve separate pass/warn/fail results
  for standards, assembly/reference, index/parsing, caller-specific and
  project-policy validation. Never rewrite or normalize the original input
  silently. Record validator and suite versions, reference identity,
  assembly report and effective options with derived views.

## Open discussion

| ID | Topic | Current state | What needs to be established |
| --- | --- | --- | --- |
| D-001 | Intended users and deliverable | Working direction recorded 2026-12-15 (see Decisions) | Who beyond the author runs it and with what expertise; form of the review step; whether reports or reusable tables are the primary end product |
| D-002 | Target dataset envelope and input contract | Partially specified; D-011 and D-013 cover reference inventory and sequence configuration | Clarify inventory sources and format, sex-chromosome scope, callability-mask inputs/methods, alignment role, caller comparison and any explicit cohort upper bound |
| D-003 | Initial analysis scope | Open; D-009 records the incomplete-run policy, and D-010 starts coverage-metric evaluation | Which outputs are must-haves versus later/optional; per-analysis requirements and communication of incomplete runs |
| D-004 | Execution and software distribution | Linux/LSF is required; Singularity and a Nextflow LSF config are reported available, but site-specific details remain open | Confirm LSF resource and shared-storage conventions, image pull/cache behavior, and Conda availability on compute nodes |
| D-005 | Data governance and sharing | Open | Whether metadata or outputs have access, privacy, location-sensitivity or retention constraints |
| D-006 | Reproducibility and maintenance | Open; D-009 and D-021 require identifiable QC views and reproducible report outputs | Report/result retention, tested release scope, versioning, support and ownership; downstream decision-record design remains deferred to D-030 |
| D-007 | Technology choices | Open; D-010 starts a bounded tool review; author leans towards Snakemake, with an LSF spike scoped but deferred | Evaluate candidate tools and their requirements; run the Snakemake-on-LSF spike after D-004 site details are clarified; decide workflow manager based on reliability and operational burden |
| D-023 | QC report scope and output schema | Open; D-021 sets the report-first vertical-slice endpoint | Which tables, plots and pairwise outputs are required; report format, schemas, storage, linking and machine-readable report metadata |
| D-024 | Quality-threshold adoption | Partially specified; D-020 records GATK/SNP, GQ and missingness sensitivity candidates | Whether GQ 20/30, 5/10/20% missingness or any GATK thresholds should be adopted; exact QUAL/FILTER, FORMAT DP and AD policies |
| D-025 | PCA and relatedness marker policies | Candidate shared base view established; D-020 specifies separate sensitivity views | Final MAC/MAF, rare-marker inclusion, LD pruning, frequency source, sample exclusion and estimator-specific conventions |
| D-028 | Metadata and batch review joins | Partially specified in D-001 and D-019 | Stable metadata schema, batch/cohort identifiers, location/time fields, privacy handling and join behavior for missing metadata |
| D-029 | Callability-mask inputs and construction | Open; D-008 and D-009 identify it as downstream of QC | Which gVCF/BAM/CRAM-derived inputs are required, sample/shared mask scope, depth/callability thresholds and invariant-site denominators |
| D-030 | Downstream review-result record | Deferred by D-021 until representative QC results exist | Record schema, approval state, sample/sequence exclusions, masks, population assignments, provenance and rerun semantics |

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
data staging, resource declarations, logs, visible failure handling and a
simulated review-and-rerun cycle on small synthetic or otherwise non-sensitive
inputs. Verify affected and unaffected jobs and distinguishable results.
Record versions, commands, configuration and any required site support.
Success means correct, reproducible outputs and reliable scheduler/error and
rerun behavior; it is a feasibility check, not a throughput benchmark or a
commitment to maintain two workflow engines.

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
