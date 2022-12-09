You only need ONE of the combined 37/38 file or individual genome builds, not both.

### RefSeq

* [RefSeq 37+38](https://cdot.cc/download/0.2.12/refseq/cdot-0.2.12.refseq.grch37_grch38.json.gz) - 70Mb
* [RefSeq 37 only](https://cdot.cc/download/0.2.12/refseq/cdot-0.2.12.refseq.grch37.json.gz) - 25Mb
* [RefSeq 38 only](https://cdot.cc/download/0.2.12/refseq/cdot-0.2.12.refseq.grch38.json.gz) - 50Mb

### Ensembl

* [Ensembl 37+38](https://cdot.cc/download/0.2.12/ensemblcdot-0.2.12.ensembl.grch37_grch38.json.gz) - 53Mb
* [Ensembl 37 only](https://cdot.cc/download/0.2.12/ensembl/cdot-0.2.12.ensembl.grch37.json.gz) - 22Mb
* [Ensembl 38 only](https://cdot.cc/download/0.2.12/ensembl/cdot-0.2.12.ensembl.grch38.json.gz) - 34Mb

### Loading in HGVS libraries

You can pass a list of JSON.gz files to the HGVS loaders, eg to load both RefSeq and Ensembl:

```
local_json = [
    "./cdot-0.2.12.refseq.grch37_grch38.json.gz",
    "./cdot-0.2.12.ensembl.grch37_grch38.json.gz",
]
hdp = JSONDataProvider(local_json)
```
