# Choristoneura rosaceana (obliquebanded leafroller): data collection

Downloaded 2–3 December 2026 from public sources. No data has been cleaned, merged or de-duplicated.

| Folder | Contents |
|---|---|
| `occurrences/` | GBIF: 11,920 records (subsets: 4,063 Canada with GPS, 2,159 preserved specimens). iNaturalist: 27,177 observations (subset: 3,569 Canada research grade). GBIF and iNaturalist overlap. |
| `taxonomy/` | GBIF species record and synonyms |
| `genetics/` | NCBI nucleotides (291 entries) and proteins (259), ENA lists, BOLD barcodes (520), genome assemblies (2), list of raw sequencing runs (9) |
| `phytosanitary/` | EPPO distribution and host plants |
| `documents/` | PDFs; source URLs in `documents/index.csv` |
| `web_pages/` | Text and tables extracted from web pages |
| `publications/` | PMC1615231 article XML (its tables are images, so no table CSVs) |

## Rebuild the large files

They are split to fit GitHub's 100 MB file limit.

```sh
cd genetics
cat ncbi_nucleotides.fasta.gz.part* | gunzip > ncbi_nucleotides.fasta
cat ncbi_genomes.zip.part* > ncbi_genomes.zip && unzip ncbi_genomes.zip -d ncbi_genomes
sha256sum -c large_files.sha256
```

## Not included

- Photos (their URLs are in the occurrence CSVs).
- Raw sequencing reads (63.8 GB); links are in `genetics/sra_raw_reads_runs.csv`.
- Sources that blocked automated access, were offline or retired, or need an account or token.
- Two NCBI nucleotide entries (JAZBNK000000000.2, JAZBNJ000000000.2) are genome project master records with no sequence in the FASTA.

## Rights

Data and documents remain the property of their authors and publishers and are subject to each source's license and terms of use. Check these, including the per-record license fields, before reusing or redistributing.
