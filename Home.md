Welcome to the subread wiki!

<h1>Shoot for high performance reads mapping and SNV calling.</h1>
<h2>Targeted performance</h2>
<li> <=60s, for a single RNASeq/WES searching human genome, on personal PC and mobile devices. </li>
<li> <=8G memory footprint. </li>
<li> SNV/InDel/Translocation calling done when doing reads mapping. </li>
<h2>Current status</h2>
1M reads x 200bp (1/10 of the RNASeq or WES data) searching on chr1 (260M, 1/10 of whole hg) <br>

step | time in seconds | TODO
----|----|----
fastq I/O  | 15 | read by line is time consuming, considering binary blocks, need to reformat .fastq file
Coding| 11 | reverse complement
hashtab lookup | 30s | ...
basket sorting | 10s | ...
novel SNV/smallInDel searching | <10s | todo
large InDel/translocation searching | <10s | todo

testing environment
<li> single thread </li>
<li> macbook with Intel(R) Core(TM) i7-4578U CPU @ 3.00GHz, 16G RAM, SSD drive </li>
<li> gcc 4.3 runtime </li>
