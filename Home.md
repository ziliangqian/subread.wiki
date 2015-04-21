Welcome to the subread wiki!

<h1>Shoot for high performance reads mapping and SNV calling.</h1>
<h2>Targeted performance</h2>
<li> 1, <b>one-click will get all</b> mode: SNV/InDel/Translocation calling done when doing reads mapping. </li>
<li> 2, <b>high-throughput</b>: processing >=100 samples on a common workstation used by most HCPs. </li>
<li> 3, <b>real-time analyses</b>: <=60s, for a single RNASeq/WES searching human genome. </li>
<li> 4, <b>most people can play it</b>:  make it run on personal PC and mobile devices, <=8G memory footprint. </li>

<h2>Current status</h2>
1M reads x 200bp (1/10 of the RNASeq or WES data) searching on chr1 (260M, 1/10 of whole hg) <br>

step | time in seconds | TODO
----|----|----
fastq I/O  | 15 | read-by-line is time consuming, considering binary blocks, need to reformat .fastq file
Coding| 11 | ... < 3s in 4 threads
hashtab lookup | 30s | ... <10s in 4-threas mode
basket sorting | 10s | ... dito
novel SNV/smallInDel searching | <10s | todo
large InDel/translocation searching | <10s | todo

testing environment
<li> single thread </li>
<li> macbook with Intel(R) Core(TM) i7-4578U CPU @ 3.00GHz, 16G RAM, SSD drive </li>
<li> gcc 4.3 runtime </li>
