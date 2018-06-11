The gene annotations information can be downloaded from Ensembl Plant.

The download link can be found at Ensembl Plant [Wheat](http://plants.ensembl.org/Triticum_aestivum/Info/Index) or [Barley](https://plants.ensembl.org/Hordeum_vulgare/Info/Index) under "Gene anotation" heading.

For May 2018 the file can be found at [Wheat Release 39](ftp://ftp.ensemblgenomes.org/pub/plants/release-39/gff3/triticum_aestivum/Triticum_aestivum.TGACv1.39.gff3.gz) or [Barley Release 39](ftp://ftp.ensemblgenomes.org/pub/plants/release-39/gff3/hordeum_vulgare).

The upload script ([get_gene_annotation_wheat.php](https://github.com/TriticeaeToolbox/T3/tree/master/scripts) or [get_gene_annotation_barley.php](https://github.com/TriticeaeToolbox/T3/tree/master/scripts)) generates a file which is loaded with the MySQL "LOAD DATA INFILE" command.

Ensembl Plant has releases every 2-4 months.

The release intentions for July 2018 can be found at [Release 40](http://ensemblgenomes.org/info/release/40).