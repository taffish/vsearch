# VSEARCH

VSEARCH searches and clusters nucleotide sequences, removes duplicates and detects potential chimeras.

VSEARCH is developed by the [VSEARCH project](https://github.com/torognes/vsearch). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `vsearch` · `2.33.0-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/vsearch/2.33.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/vsearch) and [GHCR](https://github.com/taffish/vsearch/pkgs/container/vsearch).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

VSEARCH 2.33.0 provides `vsearch` for nucleotide searches, clustering and FASTA or FASTQ processing. The `vsearch-db` helper can download or import a selected external database. Analysis never chooses or downloads a database automatically.

Use fresh filenames. With `--makeudb_usearch`, `--output -` truncates a file literally named `-`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install vsearch 2.33.0-r1
```

## Quick Start

Supply FASTA reads in `reads.fa` and a new target name.

```sh
taf-vsearch-v2.33.0-r1 vsearch --fastx_uniques reads.fa --fastaout unique.fa --sizeout
```

Inspect the unique records and abundance labels in `unique.fa`.

## Usage

### Usage and outputs

```sh
taf-vsearch --help                  # installed wrapper task help
taf-vsearch vsearch --help          # upstream options
taf-vsearch -- --version            # default-command option forwarding
taf-vsearch vsearch --fastx_uniques reads.fa --fastaout unique.fa --sizeout
taf-vsearch vsearch --cluster_fast unique.fa --id 0.97 --centroids otus.fa --uc clusters.uc
taf-vsearch vsearch --usearch_global query.fa --db reference.fa --id 0.97 --blast6out hits.tsv
taf-vsearch vsearch --fastq_mergepairs R1.fq --reverse R2.fq --fastqout merged.fq --tabbedout merge.tsv
taf-vsearch vsearch --scramble reads.fa --scramble_kmer 2 --randseed 42 --fastaout shuffled.fa
```

Run from a writable working directory containing your inputs; normal commands do
not download resources. FASTA/FASTQ gzip and bzip2 input is supported. Search gives
BLAST6/SAM/alignment or selected tabular outputs; clustering gives centroids/UC/
OTU tables; filters/merges give sequence files. Explicitly select thresholds,
masking, strand, thread count and output names. Existing output paths can be
overwritten by upstream: use a new output directory. Large comparisons require
substantial RAM; tiny smoke is not scientific or production-scale qualification.

#### Result locations and write safety

The [bundled command description](docs/interface.cwl) includes the full
command selectors, allowed option sets and examples. Examples use illustrative
input names. The wrapper maps the working directory. Supply resources and
collect named files yourself. Single-dash spellings are accepted by the native
parser. Use explicit `vsearch` to avoid wrapper help and version dispatch.

| Task | Where to look |
| --- | --- |
| Matching and comparison | BLAST6 tables, SAM, alignments, segment FASTA, selected fields, matching and nonmatching records. Empty output can mean no qualifying match. |
| Groups and abundance | FASTA representatives, per-cluster files, consensus, MSA, profile, UC assignments, BIOM, classic OTU and mothur tables. |
| Filtering, conversion and pairing | Named FASTA or FASTQ outputs and optional rejected, unpaired or reverse files. `--tabbedout` on merging includes failed decisions. |
| Detection and assignment | Separate FASTA partitions, UCHIME text and alignments, SINTAX or orientation tables. |
| Statistics | `--fastq_chars` and `--udbinfo` report on stderr. `--fastq_stats` requires `--log`. `--udbstats` without `--log` only prints a loading summary. Expected-error tables use `--output`. |
| Index and export | `--makeudb_usearch` writes binary UDB. `--udb2fasta` exports stored letters, including masking. |

**Use separate, new names for all results, inputs and logs.** Opening a path can
truncate existing data even if a command fails. Many text writers treat `-`
as stdout. `--makeudb_usearch --output -` instead opens a literal file named
`-` before reading the input. `--clusters -` creates numbered files such as
`-0`. Give the index a fresh filename and use a new empty directory for every
cluster prefix. Redirect only one output stream at a time.

### TAFFISH help

```sh
taf-vsearch-v2.33.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/vsearch/2.33.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

VSEARCH reads FASTA, FASTQ and SFF, including gzip- or bzip2-compressed FASTA and FASTQ. Outputs can include sequence files, cluster assignments and tabular hits. Keep inputs, outputs and logs on distinct paths to prevent data loss.

## Technical Details

Release: [v2.33.0-r1](https://github.com/taffish/vsearch/tree/v2.33.0-r1) · [Package manifest](https://github.com/taffish/vsearch/blob/4008482ac239a4b98a0177ae15afb8476be22489/taffish.toml) · Image: `ghcr.io/taffish/vsearch:2.33.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH tool app for [VSEARCH](https://github.com/torognes/vsearch), an open-source
nucleotide sequence processing and global-search CLI.

</details>

<details>
<summary>Identity and installation</summary>

- Package: `vsearch 2.33.0-r1`; command: `taf-vsearch`.
- Image: `ghcr.io/taffish/vsearch:2.33.0-r1`.
- Upstream: `torognes/vsearch` tag `v2.33.0`, commit
  `c5b5f1e94b9c1c385fd614bb6e63cb3cdde24cef`.
- Native platforms: `linux/amd64` and `linux/arm64`.
- Runtime: unmodified official, SHA256-verified release binaries; no algorithm patches.
- Wrapper: Apache-2.0; upstream: GPL-3.0-or-later OR BSD-2-Clause.

Install the pinned app:

```sh
taf update
taf install vsearch 2.33.0-r1
taf-vsearch-v2.33.0-r1 --version
taf-vsearch vsearch --version
```

During local development, `taf check` and `taf build` create
`target/taf-vsearch-v2.33.0-r1`; building the wrapper does not build the image.
The unversioned alias follows the latest installed local version; use the
versioned command when this exact package is required. For an argument containing
spaces preserve an inner quote, for example `--db "'references/my db.fa'"`.

</details>

<details>
<summary>Scope and upstream changes</summary>

The complete upstream CLI is exposed: clustering, dereplication, chimera detection,
FASTA/FASTQ/SFF processing, paired-read merging, global/exact search, SINTAX and UDB.
VSEARCH is nucleotide-only; it is not a protein search or local alignment tool.

[Release 2.33.0](https://github.com/torognes/vsearch/releases/tag/v2.33.0)
adds exhaustive `--search_global` and positional `--search_oligodb`. The first
compares every query and reference and can generate a very large result.
The second reports individual sites, including truncated occurrences at a
sequence boundary. Its coordinates are one-based. Reverse hits have decreasing
query coordinates. Use the full option spelling. Do not pass `--query`.

Other differences from 2.32.0 include score-based identity (`--iddef 5` and
the `id5` column), filename-derived labels (`--relabel @` requires a named
file), FASTA comment skipping, and FASTQ input for `--cut` and `--uchime_ref`
with quality discarded. Four de novo detection modes are now parallel.
Limit CPU usage explicitly with `--threads`. Exact searches and reference
UCHIME write in query order. The detailed UCHIME alignments trim excess
parent ends. Cluster size limits filter per-cluster files, centroids,
profiles, alignments and consensus sequences. UC and count tables still cover
all clusters. With `--cons_notruncate`, terminal gaps no longer vote.

**Recheck existing results.** Pair merging now tests the actual overlap
for length and disagreement rate, rejects staggering in either direction by
default and can write a decision for each pair with `--tabbedout`.
SINTAX now applies the documented dust default to raw FASTA references,
including lowercase input. A prebuilt UDB retains its original mask. Exact
search scores for ambiguous letters and large raw scores also changed.
The CLI keeps 2.32 support for synchronization, scrambling, Solexa conversion
and sampling with `--allow_fewer`. Use a global search for LCA output,
which exact search does not implement.

The image retains man sections 1/5/7, README, NEWS, licenses, binary provenance,
package inventory and upstream Bash/Zsh/Fish completion files under
`/opt/vsearch/share`. Completion files describe the **upstream `vsearch` executable**,
not the host `taf-vsearch` wrapper; no host shell configuration is installed.
The old PDF manual is not in these binary assets; use the packaged man sources or
[online documentation](https://torognes.github.io/vsearch/v2.33.0/).

Officially linked Galaxy IUC and QIIME 2 integrations are independent host
environments/plugins, not a VSEARCH GUI/service or executable bundled with this
release. They remain separately installed integrations. GPU, browser ports and
GUI lifecycle handling are N/A. The experimental C++ API/development SDK, BIOM
conversion tools and downstream reports are outside this CLI runtime.

</details>

<details>
<summary>Reference and taxonomy resources</summary>

Project-specific FASTA is user input. Reusable public reference/taxonomy releases
are selectable resources, not a mandatory universal database. Nothing is bundled
or selected automatically. `--db` is the authoritative resource override: choosing
a different reference silently would change the scientific meaning of a run.
There is consequently no implicit discovery/fallback, download-on-analysis, model
cache, or magic mounted marker. Omit the explicit bind to disable shared access.

`vsearch-db` prepares **one explicitly selected, fixed recipe** from HTTPS or
already downloaded local files. It validates exact size/SHA256, preserves source
and permission notices, resumes downloads, locks concurrent installation, verifies
existing members and atomically promotes a complete member without overwriting.
Directories/files become 0755/0644 for ordinary-user read-only reuse; installer
cache is 0700. It does not unpack archives or convert taxonomy formats. gzip/bzip2
FASTA can be retained as such. SINTAX needs appropriately formatted `;tax=...;`
headers; raw SILVA headers must not be assumed SINTAX-compatible.

Create a reviewed JSON recipe using actual immutable URLs, exact byte counts and
independently checked SHA256 values; the following is a **schema illustration**,
not a downloadable catalog entry:

```json
{
  "schema": "taffish.vsearch.recipe.v1",
  "id": "chosen-reference",
  "version": "fixed-release",
  "source": "Provider, release, provenance URL and any formatting steps",
  "license": "Exact license, attribution and permitted local/shared use",
  "files": [{"name": "reference.fa.gz", "url": "https://provider.example/fixed/reference.fa.gz",
    "sha256": "REPLACE_WITH_64_LOWERCASE_HEX_DIGITS", "size": 123456}],
  "makeudb": {"input": "reference.fa.gz", "dbmask": "none"}
}
```

Use up to 101 ASCII characters for each filename and for the complete
`id--version` combination. Start each component with a letter or digit.
Use letters, digits, periods, underscores and hyphens. Avoid adjacent periods
and the reserved ID `all`. Each file must have a positive size.

Omit `makeudb` to retain only the selected original files. If present, it generates
`reference.udb`; `dbmask` must explicitly be `none`, `soft` or `dust`. Masking is a
scientific choice, and UDB preserves the build-time mask: use `none` if requiring
unmasked SINTAX FASTA/UDB equivalence. No entire catalog/family is downloaded.

Recommended host roots: personal `${XDG_DATA_HOME:-$HOME/.local/share}/taffish/vsearch/db`,
or administrator-owned `/var/lib/taffish/vsearch/db` (a site may instead choose
`/usr/local/share/taffish/vsearch/db`). `--db-root` is the container
path of the actual bind, not a host-path discovery mechanism. A root must already
exist, be owned by the installer, and not be group/world writable. A site
administrator can prepare it once with an authorized installation account;
ordinary users then bind it read-only and never need root. Do not use `chmod 777`.

#### Prepare once, then reuse

Place `recipe.json` in the current working directory. Use a physical absolute host
path without symlink components and with permissions allowing intended readers:

```sh
DB_ROOT="${XDG_DATA_HOME:-$HOME/.local/share}/taffish/vsearch/db"
mkdir -p "$DB_ROOT"
chmod 755 "$DB_ROOT"
# Choose exactly one backend; Apptainer requires native Linux.
export TAFFISH_CONTAINER_BACKEND=docker
export TAFFISH_DOCKER_RUN_ARGS="--user $(id -u):$(id -g) -v '$DB_ROOT:/db-install:rw'"
# Podman alternative:
# export TAFFISH_CONTAINER_BACKEND=podman
# export TAFFISH_PODMAN_RUN_ARGS="--userns keep-id --user $(id -u):$(id -g) -v '$DB_ROOT:/db-install:rw'"
# Apptainer alternative:
# export TAFFISH_CONTAINER_BACKEND=apptainer
# export TAFFISH_APPTAINER_RUN_ARGS="--bind '$DB_ROOT:/db-install:rw'"
taf-vsearch vsearch-db install --recipe recipe.json --db-root /db-install --rights-reviewed --dry-run
taf-vsearch vsearch-db install --recipe recipe.json --db-root /db-install --rights-reviewed
```

Review the displayed URLs, member inventory, download size and disk reserve before
installation. `--reserve-gb` defaults to 10 GiB in addition to downloads; increase
it for large UDB generation. Network access is needed only for explicit acquisition.
For offline import, put exact named files in `acquired/` and append
`--source-dir acquired`. Repeating the same command resumes network transfer or
verifies an already-complete identical recipe. A different recipe needs a new
version. On damage, stop and inspect the exact member/cache/lock; do not delete an
active lock or overwrite a shared release. No `--force` repair is provided.

For analysis replace the install bind with a read-only bind using the same backend:

```sh
export TAFFISH_DOCKER_RUN_ARGS="-v '$DB_ROOT:/db:ro'"
export TAFFISH_PODMAN_RUN_ARGS="-v '$DB_ROOT:/db:ro'"
export TAFFISH_APPTAINER_RUN_ARGS="--bind '$DB_ROOT:/db:ro'"
taf-vsearch vsearch-db verify --db-root /db --id chosen-reference--fixed-release
taf-vsearch vsearch --sintax query.fa --db /db/chosen-reference--fixed-release/reference.udb --tabbedout taxonomy.tsv --randseed 42
unset TAFFISH_DOCKER_RUN_ARGS TAFFISH_PODMAN_RUN_ARGS TAFFISH_APPTAINER_RUN_ARGS
```

These environment variables are explicit local/site mount policy, not mandatory
app-specific runtime settings. Preserve any other necessary site options when
setting them. No automatic mount is claimed. Manual fallback for every backend:
put a legally acquired FASTA/UDB in the working directory and pass `--db local.fa`;
optionally run `taf-vsearch vsearch --makeudb_usearch local.fa --output local.udb --dbmask none`.
Keep the source release/checksum/license alongside it even without the helper.

Review the exact provider release, attribution, access and reuse terms,
including the [provider notice](https://www.arb-silva.de/silva-license-information/)
if choosing SILVA. The acknowledgement flag cannot grant rights to data.
On a lock or checksum failure, stop and identify the active installer before
quarantining the exact stale lock, stage, partial or corrupted member. Retain
unrelated versions and source files. There is no force override. A completed
member can be rechecked with the same recipe. Use a new version for changed
inputs. The helper checks recorded bytes and permissions against a trusted
manifest. Do not accept an untrusted root or replace directories during use.

</details>

<details>
<summary>Backend, write map and validation</summary>

Docker/Podman execute native Linux images; on macOS they use Linux VMs. Apptainer
runs on native Linux with an actual read-only SIF. All three use the same thin
`<taf-app:container:...>` entry and explicit command mode. No backend-specific
algorithm, privilege, GPU or network service options are required.

Use a writable working directory and private temporary space. Bind the
resource root writable only during installation and read-only for analysis.
The helper creates a lock, a private download cache, and a staging directory
in the install root. The final ID--VERSION directory holds the recipe,
license notice, selected files, optional UDB, manifest and READY digest.
No analysis-time installer, automatic mount or system cache is needed.

Validation uses tiny synthetic inputs. The following rows describe the
native test matrix for this package. Each Docker and Podman target runs
the same manifest in fresh offline processes with normal and read-only
roots. Apptainer runs a read-only SIF built from the amd64 candidate.

| Platform | Backend | Exact smoke | Wrapper and explicit resource binds |
| --- | --- | --- | --- |
| Linux amd64 | Docker | passed | passed |
| Linux amd64 | Podman | passed | passed |
| Linux amd64 | Apptainer | passed | passed |
| Linux arm64 VM | Docker | passed | passed |
| Linux arm64 VM | Podman | passed | passed |

All 72 examples in the English command description were run on arm64 Docker.
The other four combinations exercised representative workflows, stdin, UDB
readback, installation and read-only reuse. An isolated local HTTPS test
resumed a partial transfer. Three Linux backends read one administrator-owned
synthetic resource. Treat a nonzero exit as a failure even when output files
exist. A missing reference can leave an empty hits file. For UDB creation,
reusing an input as the output can erase the input before validation.

The local Docker images measured 184,457,012 bytes on amd64 and 218,720,568
bytes on arm64. The official executables contain debug information. The image
also includes the Debian runtime, Python, curl, the manual and notices.
Image sizes depend on the builder and package versions.

No production reference, system-wide installation or scientific result is
validated. The Linux packages keep the official binaries with debug data,
manual pages, completion scripts, licenses and package inventory.
The base is pinned by digest. Debian package versions can change with mirror
updates. Verify `/opt/vsearch/share/doc/dpkg-packages.tsv` on rebuild.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-or-later OR BSD-2-Clause.

Upstream license files are retained in `/opt/vsearch/share/licenses`; Debian
dependency notices remain under `/usr/share/doc`. No license notices are stripped.
Reference providers retain their own license and citation requirements.

Rognes T, Flouri T, Nichols B, Quince C, Mahé F. VSEARCH: a versatile open source
tool for metagenomics. PeerJ 4:e2584 (2016), [doi:10.7717/peerj.2584](https://doi.org/10.7717/peerj.2584).

The option summaries in the interface adapt metadata from upstream
`completion/spec/vsearch.yaml`. The upstream notice follows.

```text
VSEARCH: a versatile open source tool for metagenomics

  Copyright (C) 2014-2026, Torbjorn Rognes, Frederic Mahe and Tomas Flouri
  All rights reserved.

  Contact: Torbjorn Rognes <torognes@ifi.uio.no>,
  Department of Informatics, University of Oslo,
  PO Box 1080 Blindern, NO-0316 Oslo, Norway

  This software is dual-licensed and available under a choice
  of one of two licenses, either under the terms of the GNU
  General Public License version 3 or the BSD 2-Clause License.


  GNU General Public License version 3

  This program is free software: you can redistribute it and/or modify
  it under the terms of the GNU General Public License as published by
  the Free Software Foundation, either version 3 of the License, or
  (at your option) any later version.

  This program is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  GNU General Public License for more details.

  You should have received a copy of the GNU General Public License
  along with this program.  If not, see <http://www.gnu.org/licenses/>.


  The BSD 2-Clause License

  Redistribution and use in source and binary forms, with or without
  modification, are permitted provided that the following conditions
  are met:

  1. Redistributions of source code must retain the above copyright
  notice, this list of conditions and the following disclaimer.

  2. Redistributions in binary form must reproduce the above copyright
  notice, this list of conditions and the following disclaimer in the
  documentation and/or other materials provided with the distribution.

  THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
  "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
  LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS
  FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE
  COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT,
  INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING,
  BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
  LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
  CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
  LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN
  ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
  POSSIBILITY OF SUCH DAMAGE.
```

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
