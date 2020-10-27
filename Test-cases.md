We provide in the help message a few examples on how to executed the commands. Additionally, so that users can better understand the results of each command, it is provided two datasets to be used as test cases in [the `test` directory](https://github.com/fmalmeida/gff-toolbox/tree/master/test). However, we also provide in this wiki an examplification of the commands execution and results.

## gff-toolbox overview

This command uses [BCBio](https://biopython.org/wiki/GFF_Parsing) package to get the gist of an input GFF file.

```bash
# Example
gff-toolbox overview -i Kp_ref.gff

# Output
Input: Kp_ref.gff gff file.

Overview:

{
    'gff_id': {
        ('NC_016838.1', ): 290,
        ('NC_016839.1', ): 305,
        ('NC_016840.1', ): 9,
        ('NC_016841.1', ): 3,
        ('NC_016845.1', ): 10982,
        ('NC_016846.1', ): 321,
        ('NC_016847.1', ): 11,
    },
    'gff_source': {('RefSeq', ): 11921},
    'gff_source_type': {
        ('RefSeq', 'CDS'): 5779,
        ('RefSeq', 'exon'): 88,
        ('RefSeq', 'gene'): 5867,
        ('RefSeq', 'rRNA'): 25,
        ('RefSeq', 'region'): 7,
        ('RefSeq', 'sequence_feature'): 92,
        ('RefSeq', 'tRNA'): 62,
        ('RefSeq', 'tmRNA'): 1,
    },
    'gff_type': {
        ('CDS', ): 5779,
        ('exon', ): 88,
        ('gene', ): 5867,
        ('rRNA', ): 25,
        ('region', ): 7,
        ('sequence_feature', ): 92,
        ('tRNA', ): 62,
        ('tmRNA', ): 1,
    },
}
```

## gff-toolbox filter

This command uses Biopython library to parse and filter your GFF file as you wish. It targets the
attributes column of the GFF. Many options are possible since it has the options to search for patterns in a grep-like manner where users must specify the pattern and the column to search it or, it can use biopython dictionary structure (`default`) that is more recommended for nested GFFs.

```bash
# Example
## All the CDS(s) found in the sequence named NC_016845.1 that have the word "transcriptional regulator" in their attributes.
gff-toolbox filter -i Kp_ref.gff --chr NC_016845.1 --type CDS | gff-toolbox filter --mode loose -p "transcriptional regulator"

# Output
NC_016845.1	RefSeq	CDS	922	1380	.	-	0	Dbxref=Genbank:YP_005224302.1,GeneID:11849790;ID=cds-YP_005224302.1;Name=YP_005224302.1;Parent=gene-KPHS_00020;gbkey=CDS;locus_tag=KPHS_00020;product=DNA-binding transcriptional regulator AsnC;protein_id=YP_005224302.1;transl_table=11
NC_016845.1	RefSeq	CDS	15004	15705	.	-	0	Dbxref=Genbank:YP_005224314.1,GeneID:11844989;ID=cds-YP_005224314.1;Name=YP_005224314.1;Parent=gene-KPHS_00140;gbkey=CDS;locus_tag=KPHS_00140;product=putative transcriptional regulator;protein_id=YP_005224314.1;transl_table=11
NC_016845.1	RefSeq	CDS	43194	43577	.	+	0	Dbxref=Genbank:YP_005224336.1,GeneID:11845014;ID=cds-YP_005224336.1;Name=YP_005224336.1;Parent=gene-KPHS_00360;gbkey=CDS;locus_tag=KPHS_00360;product=putative 2-component transcriptional regulator;protein_id=YP_005224336.1;transl_table=11
NC_016845.1	RefSeq	CDS	78374	79072	.	-	0	Dbxref=Genbank:YP_005224372.1,GeneID:11845050;ID=cds-YP_005224372.1;Name=YP_005224372.1;Parent=gene-KPHS_00720;gbkey=CDS;locus_tag=KPHS_00720;product=DNA-binding transcriptional regulator CpxR;protein_id=YP_005224372.1;transl_table=11
...
```