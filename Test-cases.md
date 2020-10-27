# Tests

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

