
```
sudo apt -y install postgresql-client-12 # Need psql

export CDOT_VERSION=0.1 # TODO: Get this somehow? Maybe off python inspect
export CDOT_DATA_DIR=/data/cdot # Change to wherever
cd ${CDOT_DATA_DIR}
git clone https://github.com/SACGF/cdot

python3 -m pip install cdot HTSeq  # Need HTSeq to create data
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
python3 ${CDOT_DATA_DIR}/cdot/cdot_combine_genomes.py \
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
python3 ${CDOT_DATA_DIR}/cdot/cdot_combine_genomes.py \
    --grch37 ${CDOT_DATA_DIR}/ensembl/GRCh37/cdot-${CDOT_VERSION}.ensembl.grch37.json.gz \
    --grch38 ${CDOT_DATA_DIR}/ensembl/GRCh38/cdot-${CDOT_VERSION}.ensembl.grch38.json.gz \
    --output ${CDOT_DATA_DIR}/ensembl/cdot-${CDOT_VERSION}.ensembl.grch37_grch38.json.gz
```