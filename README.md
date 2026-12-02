# KG-OBO

> [!WARNING]
> **This project is no longer maintained and has been archived.**
> KG-OBO has been superseded by [KG-Bioportal](https://github.com/ncbo/kg-bioportal), which transforms the ontologies in [BioPortal](https://bioportal.bioontology.org/), including nearly all active OBO Foundry ontologies, into KGX nodes and edges.
> Its graphs are found and downloaded differently from KG-OBO's: see [Moving to KG-Bioportal](#moving-to-kg-bioportal) below.

## Moving to KG-Bioportal

**The KG-OBO graphs at `https://kg-hub.berkeleybop.io/kg-obo/` will be removed before the end of 2026.** Any code or documentation that downloads from there (including `kghub.io/kg-obo/` links) needs to move to KG-Bioportal.

KG-Bioportal produces the same kind of output as KG-OBO (KGX TSV node and edge files, one graph per ontology), but it publishes them in a different place and a different layout.

### What is different

| | KG-OBO | KG-Bioportal |
|---|---|---|
| Where the graphs live | `https://kg-hub.berkeleybop.io/kg-obo/<id>/<version>/` | Assets on [GitHub Releases of ncbo/kg-bioportal](https://github.com/ncbo/kg-bioportal/releases) |
| How to find one | Build the URL from the ontology ID and version | Look it up in the index file `graph_urls.tsv` (see below); the URL cannot be guessed |
| Ontology IDs | OBO Foundry IDs, lowercase (`zp`, `fbbt`) | BioPortal acronyms, case-sensitive, mostly the uppercase OBO ID (`ZP`) but not always (see below) |
| Versions | One directory per ontology version | The most recent build of each ontology, following its latest BioPortal submission; no per-version directories |
| Graph archive | `<id>_kgx_tsv.tar.gz` | `<ACRONYM>.tar.gz` (base graph) and, for ontologies with imports, `<ACRONYM>_full.tar.gz` (imports merged in) |
| Files inside | `<id>_kgx_tsv_nodes.tsv`, `<id>_kgx_tsv_edges.tsv` | `<ACRONYM>_nodes.tsv`, `<ACRONYM>_edges.tsv` (or `<ACRONYM>_full_nodes.tsv`, `<ACRONYM>_full_edges.tsv`) |
| OBO JSON (`<id>_kgx.json`) | Provided | Not provided |
| Index of graphs and stats | `tracking.yaml` | `graph_urls.tsv` (ID to URL) and `onto_stats.yaml` (status, counts, license, URLs) |

### Getting a graph

Every KG-Bioportal release carries the current `graph_urls.tsv`, so `releases/latest/download/graph_urls.tsv` always works. Look the ontology up there, then download the URL it gives. For example, where KG-OBO used:

```
$ wget https://kg-hub.berkeleybop.io/kg-obo/zp/2021-12-12/zp_kgx_tsv.tar.gz
```

KG-Bioportal uses:

```bash
BASE=https://github.com/ncbo/kg-bioportal/releases/latest/download
URL=$(curl -sL "$BASE/graph_urls.tsv" | awk -F'\t' '$1=="ZP"{print $2}')
curl -LO "$URL"
tar xzf ZP.tar.gz      # gives ZP_nodes.tsv and ZP_edges.tsv
```

Use `{print $3}` instead of `{print $2}` for the full graph (the column is empty where none was built). Note that `releases/latest/download/ZP.tar.gz` does **not** work: each release holds only the graphs rebuilt in that run.

The [KG-Bioportal README](https://github.com/ncbo/kg-bioportal#getting-the-graphs) explains base versus full graphs and the fields in `onto_stats.yaml`.

### OBO IDs that differ in BioPortal

Most OBO Foundry ontologies use their ID in uppercase (`zp` becomes `ZP`). These do not:

| OBO Foundry ID | KG-Bioportal acronym |
|---|---|
| `apollo_sv` | `APOLLO-SV` |
| `fbbi` | `FBbi` |
| `fbbt` | `FB-BT` |
| `fbcv` | `FB-CV` |
| `fbdv` | `FB-DV` |
| `mod` | `PSIMOD` |
| `to` | `PTO` |
| `wbbt` | `WB-BT` |
| `wbls` | `WB-LS` |
| `wbphenotype` | `WB-PHENOTYPE` |

**Watch out for these:** in BioPortal, the uppercase form of these OBO IDs belongs to a *different* ontology. Using it will silently give you the wrong graph.

| OBO Foundry ontology | Use | Not (a different ontology) |
|---|---|---|
| `mro` (MHC Restriction Ontology) | `MHCRO` | `MRO` |
| `pso` (Plant Stress Ontology) | `PLANTSO` | `PSO` (Patient Safety Ontology) |
| `ro` (Relation Ontology) | `OBOREL` | `RO` (Radiomics Ontology) |
| `trans` (Pathogen Transmission Ontology) | `PTRANS` | `TRANS` (Nurse Transitional) |

These tables were checked against KG-Bioportal's December 2026 index for the 193 active OBO Foundry ontologies, by matching each ontology's IRI as well as its name. Obsolete and inactive OBO ontologies were not checked.

### Graphs to handle differently

- **`GEO`**: its base graph contains only the ontology header, because all of its content comes through imports. Use the full graph (`{print $3}` above).
- **Not provided:** as of the December 2026 index, KG-Bioportal has graphs for 185 of the 193 active OBO Foundry ontologies. It skips the largest ones as too large or too costly to build on GitHub-hosted machines: `CHEBI`, `DRON`, `GAZ`, `NCBITAXON`, `NCIT`, `PR`, and `UPHENO`. `CMEO` is not in BioPortal. Check `onto_stats.yaml` for the current status of any ontology.

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=Knowledge-Graph-Hub_kg-obo&metric=alert_status)](https://sonarcloud.io/dashboard?id=Knowledge-Graph-Hub_kg-obo)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=Knowledge-Graph-Hub_kg-obo&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=Knowledge-Graph-Hub_kg-obo)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=Knowledge-Graph-Hub_kg-obo&metric=coverage)](https://sonarcloud.io/dashboard?id=Knowledge-Graph-Hub_kg-obo)

## What is it?

**KG-OBO** is a package to transform all [OBO Foundry ontologies](http://obofoundry.org/) into [KGX TSV format](https://github.com/biolink/kgx/blob/master/specification/kgx-format.md), collect graph statistics on each ontology, and make the new graph nodes/edges available on [KG-Hub](https://knowledge-graph-hub.github.io/).

Documentation is [here](https://knowledge-graph-hub.github.io/kg-obo/getting_started.html).
See also the guides in the `guides` directory for specific use case examples.

OBO ontologies transformed into graph nodes and edges are available [here](https://knowledge-graph-hub.github.io/kg_obo/).
You may also see the full collection of graphs [here](https://kg-hub.berkeleybop.io/kg-obo/).

## Why?

Knowledge graphs, or KGs, are powerful tools for modeling and learning from the complex relationships being constantly discovered among biological and biomedical phenomena. Though it can be useful to assemble a set of interactions alone (e.g., between proteins, genes, and even diseases or their symptoms), a complete understanding of these associations may be difficult to acquire without comprehensive domain knowledge. 

This is where ontologies can help. Each ontology defines the relationships between concepts, often in hierarchies. If you need to know whether [salicylsulfuric acid](https://www.ontobee.org/ontology/CHEBI?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_134899) and [fenpicoxamid](https://www.ontobee.org/ontology/CHEBI?iri=http://purl.obolibrary.org/obo/CHEBI_136340) have anything in common (they're both esters, at least), the [CHEBI](https://obofoundry.org/ontology/chebi.html) ontology can help. If you're trying to model the relationships between the cephalopod [*Enoploteuthis leptura*](https://www.ontobee.org/ontology/CEPH?iri=http://purl.obolibrary.org/obo/NCBITaxon_283049) and other species, there's [an ontology](https://obofoundry.org/ontology/ceph.html) for that too. 

Ontologies are carefully designed to define specific relationships and their internal formats reflect this purpose. These formats (often OWL or OBO) are not naturally compatible with knowlege graph assembly. Their classes require translation into nodes and their relationships must be translated into edges, all with a single, consistent format retaining as much of the original ontology's value as possible. It's also preferable to keep track of which version of each ontology is to be used in a KG, for the sake of reproducibility.

KG-OBO takes care of this for you.

### How can KG-OBO graphs be used in a new project?

*These are KG-OBO's original instructions, kept for reference. For new work, see [Moving to KG-Bioportal](#moving-to-kg-bioportal).*

Individual versions of OBO ontology graphs [may be downloaded directly from KG-Hub](https://kg-hub.berkeleybop.io/kg-obo/). Each directory has the same identifier as on OBO Foundry. Inside a directory, each version has its own subdirectory, and each subdirectory contains:

* {name}_kgx_tsv.tar.gz - a compressed file containing the graph nodes and edges, both in KGX TSV format.
* {name}_kgx.json - the graph nodes and edges in [OBO JSON format](https://github.com/geneontology/obographs).
* tsv_transform.log - a log of the transformation process for TSV format.
* json_transform.log  - a log of the transformation process for OBO JSON format.

For example, if you need to retrieve the 2021-12-12 release of the Zebrafish Phenotype ontology, you may do the following on a Linux command line:

```
$ wget https://kg-hub.berkeleybop.io/kg-obo/zp/2021-12-12/zp_kgx_tsv.tar.gz
$ tar xvzf zp_kgx_tsv.tar.gz
```

The nodes and edges will be in `zp_kgx_tsv_nodes.tsv` and `zp_kgx_tsv_edges.tsv`, respectively.

Ontologies from KG-OBO are great foundations for a [new KG-Hub project based on our template](https://github.com/Knowledge-Graph-Hub/kg-dtm-template), too! They may be loaded into KG-Hub graphs with minimal further effort.

The [KG-IDG](https://github.com/Knowledge-Graph-Hub/kg-idg) project uses KG-OBO graphs. 

## How does it work?

As a user, you likely will not need to run KG-OBO yourself and may find its products more useful.

You are welcome to borrow code (under [license](https://github.com/Knowledge-Graph-Hub/knowledge-graph-hub-support/blob/main/LICENSE), of course) as inspiration for your own graph-driven project.

The code itself is designed to be run on a regular basis - at least a few times a month - through a Jenkins build process. 

This allows automatic completion of:
* Searching for and downloading new versions of each OBO Foundry ontology as they become available.
* Transforming ontologies from OBO format to KGX node and edge lists.
* Tracking each version of each ontology, including chages in size and graph metrics between versions.
* Storing transformed ontology graphs on KG-Hub.

KG-OBO uses [ROBOT](http://robot.obolibrary.org/) - this is installed if it is not already present.

### How can I try it out? ###

KG-OBO assumes you are working in a Linux environment with at least Python 3.8.

Install it by cloning this respository:
```
$ git clone https://github.com/Knowledge-Graph-Hub/kg-obo.git
$ cd kg-obo
$ python -m pip install .
```

Then run the following to test it out:
```
$ python run.py --get_only bfo --s3_test --bucket test --save_local
```
This will tell KG-OBO to retrieve the [Basic Formal Ontology](https://obofoundry.org/ontology/bfo) and transform it, skipping uploading steps.

With the `--save_local` option, the transformed output will be found in `kg-obo/data/bfo/` (otherwise, it is deleted). Expect to see six files in total, one of which, bfo_kgx_tsv.tar.gz, will contain the nodes and edges of this ontology.

## Where should issues be reported?
[Please let us know about any issues with KG-OBO transforms on GitHub.](https://github.com/Knowledge-Graph-Hub/kg-obo/issues/new/choose)

You can also visit the [KG-Hub support spot](https://github.com/Knowledge-Graph-Hub/knowledge-graph-hub-support) to discuss any general KG-Hub issues, feature requests, or help with assembling your own knowledge graph.
