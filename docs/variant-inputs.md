# Variant input format and analysis boundary

**Status:** Observations from one supplied Sarek cohort and a working input
boundary, not a finalized data contract. The
[project outline](project-outline.md#inputs-and-upstream-products) describes
the upstream calling choices; the [tool evaluation](tool-evaluation.md)
assesses QC metrics and tools.

## Input boundary

The planned workflow consumes a joint-called multisample VCF/BCF, with a
matching reference and sample identities. Variant calling is upstream. The
current primary path is Sarek's GATK HaplotypeCaller and joint genotyping;
other callers remain future comparison candidates. The properties below are
observations of this example, not requirements that every caller or Sarek
run produce the same fields.

The example is the local
[`joint_germline.vcf.gz`](../work/sarek_sylvicola_cinctus/variant_calling/haplotypecaller/joint_variant_calling/joint_germline.vcf.gz)
and accompanying `.tbi` index. These are local input data, not files supplied
by this repository. The compressed file is approximately 1.65 GB. Its first
compressed block has a BGZF signature; the index's consistency with the
entire file has not been validated. Indexed access should be checked when
needed, not inferred from a filename.

The user identifies the reference assembly as `idSylCinc2.1`, accession
`GCA_963854165.1`. The association with the actual reference FASTA and VCF
still needs to be verified.

## Observed joint VCF

- The header declares VCFv4.2, seven contigs with IDs and lengths, and 22
  unique sample columns following the nine fixed/FORMAT columns. A full record
  scan found records on only three declared contigs: `OY974082.1`,
  `OY974083.1` and `OY974084.1`. Header declarations do not establish which
  regions were called or the biological roles of these sequences.
- The user reports that joint calling was restricted upstream to these three
  chromosomes, excluding non-chromosomal and mitochondrial sequences. The
  user proposes treating the three as autosomes, provisionally; a
  sex-determination locus is on one but does not span the whole chromosome.
  This is supplied provenance, not something established from the VCF header.
- The header records GenomicsDBImport 4.7.0.0. This is not sufficient to
  establish the complete Sarek or joint-genotyping provenance. Recover the
  workflow and tool versions, reference identity and actual settings before
  treating them as established.
- The supplied bcftools report counted 6,779,622 records and no reference-only
  records. A full scan confirmed that all records have `FILTER=.`: unfiltered,
  not `PASS`.
  This file is a variants-only input: absence of a record does not establish a
  callable reference genotype or a callable invariant base.
- The record representation includes biallelic and multiallelic SNPs and
  indels. An early record also has a `*` spanning-deletion allele. Record
  classes can overlap under tool-specific definitions; preserve the original
  representation when comparing record counts.

For orientation, a full scan classified original records into the following
**mutually exclusive** groups. This simple representation-based count is not
a validated normalization or panel-selection rule:

| Classification used for this scan | Records |
| --- | ---: |
| One single-base A/C/G/T REF and one single-base A/C/G/T ALT | 4,926,766 |
| One single-base A/C/G/T REF and multiple single-base A/C/G/T ALTs | 75,649 |
| All ordinary sequence ALTs differ in length from REF | 1,262,414 |
| At least one symbolic, breakend or `*` allele | 432,128 |
| Other mixed sequence-allele types | 82,665 |

These counts depend on the stated classification and need not equal
bcftools' overlapping SNP-containing and indel-containing categories. They
do not establish that the single-base records are unique, normalized, in
diploid regions or suitable for a quality-selected SNP panel.
An independent full scan found no positions with multiple records and no
identical single-base REF/ALT pairs. The
[panel contract](variant-qc-views.md#duplicate-and-shared-position-policy)
specifies how future inputs with repeated keys or shared positions are handled.

### Fields relevant to QC

| Field | Declared structure and interpretation | Use and limits |
| --- | --- | --- |
| `CHROM`, `POS`, `REF`, `ALT` | Reference sequence, 1-based position, reference allele and one or more comma-separated alternate alleles. | Check reference IDs and lengths and explicitly handle normalization, duplicate records, multiallelics and special alleles before constructing a panel. |
| `QUAL`, `FILTER` | Site-level confidence and filtering status. | Preserve existing statuses; `.` is not `PASS`. Neither is a genotype quality score. |
| `INFO/DP`, `QD`, `FS`, `SOR`, `MQ`, `MQRankSum`, `ReadPosRankSum`, `InbreedingCoeff` | Header declares site-level depth or variant annotations; most listed fields are scalar. | Inspect actual availability and caller semantics. `INFO/DP` is pooled site evidence, not sample coverage or necessarily the sum of genotype depths. |
| `INFO/AC`, `AF`, `AN` | `AC` and `AF` are per ALT allele (`Number=A`); `AN` is a scalar called-allele count. | They describe the original callset. Recompute relevant counts from selected, masked GTs after sample or genotype changes; do not assume other original INFO annotations were recalculated. |
| `FORMAT/GT` | Genotype allele indexes: `0` is REF and `1`, `2`, etc. index ALTs; `/` and `|` distinguish unphased and phased calls. | Inspect ploidy and missing alleles explicitly. `1/2` is heterozygous, not `0/1`; phase separators do not change whether alleles differ. |
| `FORMAT/DP`, `GQ` | Scalar genotype depth and quality. | Field declarations do not imply values for every genotype. These are not site `INFO/DP` or `QUAL`. |
| `FORMAT/AD`, `PL` | `AD` has one value for REF and each ALT (`Number=R`); `PL` is per genotype (`Number=G`). | Preserve allele order and ploidy-dependent cardinality. `AD` is not interchangeable with `DP`. |
| `FORMAT/PGT`, `PID`, `PS` | Header declares physical phasing and phase-set fields. | They are not necessarily present at every record; phase information and GT must not be conflated. |

`FORMAT` specifies the fields and their order **per record**; each sample
column supplies corresponding values, which may be missing. In the first
181 inspected records, one `./.` genotype has `DP=9`, `GQ=0` and
`AD=9,0`; missing GT therefore does not imply missing read evidence.
Another multiallelic record has `GT=1/2` and `AD=0,5,4,0,0,0`, where the
six depths correspond to REF followed by its five ALT alleles.

A full scan found `GT`, `AD`, `DP` and `GQ` in the FORMAT keys of every
record, with either `GT:AD:DP:GQ:PL` or
`GT:AD:DP:GQ:PGT:PID:PL:PS`. This does not establish that each field has a
usable value for every sample. Among the 149,151,684 genotype entries,
3,793,695 are fully missing (`./.` or `.|.`); all other observed GT tokens
have two numeric allele indexes, and no partial or non-diploid GT token was
seen. This describes the encoded calls, not proof of biological diploidy or
validation of allele indexes and all field values. Other callsets can have
different representations.

## Per-sample gVCFs are different inputs

One supplied per-sample HaplotypeCaller gVCF header declares `<NON_REF>`,
reference-confidence blocks and `FORMAT/MIN_DP`. Its first block contains
`END=2651` and `GT:DP:GQ:MIN_DP = 0/0:0:0:0`. A reference-block `0/0`
label alone is therefore not evidence of callability. Blocks and their
inclusive end positions are not ordinary independent variant records; the
meaning and resolution of block-level values must be respected.

The joint VCF and per-sample gVCFs answer different questions and must not be
treated as interchangeable. Whether and how gVCFs contribute to all-site
callability remains open; a variants-only SNP panel cannot supply that
information. One inspected gVCF does not validate all sample files.

## Toward a diploid SNP panel

The initial per-sample QC comparison proposes a defined sequence set and
biallelic SNP **records**, retaining the original sample set. A candidate
record has one single-base REF and one single-base ALT; handling ambiguous
bases, `*`, symbolic alleles, multiallelics, duplicate positions and
normalization must be stated rather than inferred from a filename or a
tool's default. Do not split multiallelics and relabel repeated site-level
annotations as allele-specific.

Diploidy applies to eligible genotypes and regions, not merely the
VCF header or the presence of two GT alleles in an example. Check actual
ploidy, partial/missing GTs and contig scope; do not silently coerce
hemizygous or other non-diploid calls. Separately specify site selection and
genotype masking, including existing FILTER states, missing annotation
handling and sample exclusions. The [raw-panel view template](variant-qc-views.md#initial-view-raw-diploid-biallelic-snps)
records the sequence configuration, provisional example scope and conflict
policies; quality thresholds remain open.

Before implementation, establish the accepted VCF/BCF and indexing
requirements, reference and sample-ID checks, required versus optional
fields, precise record and ploidy policies, and behavior on invalid or
unsupported inputs. Evaluate these against representative future callsets,
not only this example. Record input identity, caller and processing
provenance with each derived view.

Use the EVA VCF validation suite as the first standards and publication
compatibility validator. The suite validates VCF lexical, syntactic and
semantic consistency and has a reference-assembly checker. Enable its
`--require-evidence` check when sample genotypes or frequencies are required;
for an EVA-preparation run, also use `--require-genbank` with the exact
assembly-report mapping, as applicable. EVA rules accept VCF 4.1, 4.2 or
4.3 and require reference alleles to match a known reference assembly.

Do not treat EVA validation as the complete project input contract: run
bcftools independently for compressed/indexed parsing and structural checks,
and optionally run GATK `ValidateVariants` for caller-aware strict checks
when the input was produced by GATK. Preserve project-specific rules for
record-bearing sequence configuration, diploid GT representation, duplicate
keys, shared SNP positions, and required analysis fields. These rules should
be thin schema/contract checks rather than a replacement standards validator.
