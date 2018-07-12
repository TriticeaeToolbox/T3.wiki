This is a table that is generated from genotyping_data that makes it quicker to query by maker, line_record, or experiment. The allele_cache table does not contain data from the large genotype experiments so these have to be queried separately.

The table is generated with
CREATE TABLE allele_cache (select * from allele_view)

allele_cache is recreated after running curator_data/genoDataOffline2D.php and curator_data/genoDeleteOffline.php