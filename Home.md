Welcome to the subread wiki!

shoot for high performance reads mapping and SNV calling. <br>

<h1>Performance</h1>
<h2>1M reads x 200bp (1/10 of the RNASeq or WES data) searching on chr1 (260M, 1/10 of whole hg) </h2>
step | time in seconds | TODO
----|----|----
fastq I/O  | 15 | read by line is time consuming, considering binary blocks, need to reformat .fastq file
Coding| 11 | reverse complement
hashtab lookup | 30s | ...
basket sorting | 10s | ...
novel SNV/smallInDel searching | <10s | todo
large InDel/translocation searching | <10s | todo

