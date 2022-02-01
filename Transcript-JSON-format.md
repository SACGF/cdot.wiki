### Transcript JSON format

TODO
Exons are sorted in genomic order

### Potential changes / issues

* Our "exons" array keeps track of transcript start/end, we could rebuild this out of the alignment gaps
* Our "exons" array uses gap=None to indicate a perfect alignment. BioCommons HGVS always provides eg "M100" for perfect match 100 bases.
* Genome build patches may have base changes which alter splice sites. This may make historical GTFs subtly wrong
* In cdot_json merge_builds we throw away earlier coordinates if there's a conflict - we should look more into this to work out what's going wrong (I assume it's due to build sequence changes altering exons etc but probably worth investigating)
* We store coordinates for different genome builds, if we store it by contig, we'd remove the redundancy for shared contigs (eg chrM). This makes it slightly harder to read for humans who have to work out what contig is for each build though.