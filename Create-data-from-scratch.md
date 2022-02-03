### Install Dependencies

Most users of cdot will use the REST API or download existing JSON files, so these extra dependencies are not installed by default with the package.


```
export CDOT_VERSION=0.2.1
export CDOT_DATA_DIR=/data/cdot # Change to location

sudo apt -y install postgresql-client-12 # Need psql to extract UTA transcripts
python3 -m pip install git+https://github.com/htseq/htseq#egg=HTSeq  # Need latest version to handle 109.20211119 GFF3

cd ${CDOT_DATA_DIR}
git clone https://github.com/SACGF/cdot  # generation scripts not copied into path with PyPi install

```

### RefSeq

```
# GRCh37
mkdir -p ${CDOT_DATA_DIR}/refseq/GRCh37
cd ${CDOT_DATA_DIR}/refseq/GRCh37
${CDOT_DATA_DIR}/cdot/generate_transcript_data/refseq_transcripts_grch37.sh
```

```
# GRCh38
mkdir -p ${CDOT_DATA_DIR}/refseq/GRCh38
cd ${CDOT_DATA_DIR}/refseq/GRCh37
${CDOT_DATA_DIR}/cdot/generate_transcript_data/refseq_transcripts_grch37.sh
```

```
# Combine genome builds
cd ${CDOT_DATA_DIR}
cdot_json.py combine_builds \
    --grch37 ${CDOT_DATA_DIR}/refseq/GRCh37/cdot-${CDOT_VERSION}.refseq.grch37.json.gz \
    --grch38 ${CDOT_DATA_DIR}/refseq/GRCh38/cdot-${CDOT_VERSION}.refseq.grch38.json.gz \
    --output ${CDOT_DATA_DIR}/refseq/cdot-${CDOT_VERSION}.refseq.grch37_grch38.json.gz
```

# Ensembl

```
# GRCh37
mkdir -p ${CDOT_DATA_DIR}/ensembl/GRCh37
cd ${CDOT_DATA_DIR}/refseq/GRCh37
${CDOT_DATA_DIR}/cdot/generate_transcript_data/ensembl_transcripts_grch37.sh
```

```
# GRCh38
mkdir -p ${CDOT_DATA_DIR}/ensembl/GRCh38
cd ${CDOT_DATA_DIR}/refseq/GRCh37
${CDOT_DATA_DIR}/cdot/generate_transcript_data/ensembl_transcripts_grch38.sh
```

```
# Combine genome builds
${CDOT_DATA_DIR}
cdot_json.py combine_builds \
    --grch37 ${CDOT_DATA_DIR}/ensembl/GRCh37/cdot-${CDOT_VERSION}.ensembl.grch37.json.gz \
    --grch38 ${CDOT_DATA_DIR}/ensembl/GRCh38/cdot-${CDOT_VERSION}.ensembl.grch38.json.gz \
    --output ${CDOT_DATA_DIR}/ensembl/cdot-${CDOT_VERSION}.ensembl.grch37_grch38.json.gz
```