```
!/Applications/bioinfo/trim_galore_zip/trim_galore \
--paired \
--clip_R1 15 \
--clip_R2 15 \
--retain_unpaired \
--path_to_cutadapt /Users/sr320/.local/bin/cutadapt \
/Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R1_001.fastq \
/Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R2_001.fastq
```

tldr - Post Trim QC 
* http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R2_001_val_2.fq_fastqc.html
* http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R1_001_val_1.fq_fastqc.html
* http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R2_001_val_2.fq_fastqc.html
* http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R1_001_val_1.fq_fastqc.html


**Trimmed fastq files**
- http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geoduck_v3/Geo_Pool_F_GGCTAC_L006_R2_001_val_1.fq
- http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geoduck_v3/Geo_Pool_F_GGCTAC_L006_R1_001_val_2.fq
- http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geoduck_v3/Geo_Pool_M_CTTGTA_L006_R2_001_val_1.fq
- http://owl.fish.washington.edu/halfshell/bu-data-genomic/tentacle/Geoduck_v3/Geo_Pool_M_CTTGTA_L006_R1_001_val_2.fq


## Female

```

SUMMARISING RUN PARAMETERS
==========================
Input filename: /Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R1_001.fastq
Trimming mode: paired-end
Trim Galore version: 0.4.0
Cutadapt version: 1.8.1
Quality Phred score cutoff: 20
Quality encoding type selected: ASCII+33
Adapter sequence: 'AGATCGGAAGAGC' (Illumina TruSeq, Sanger iPCR; auto-detected)
Maximum trimming error rate: 0.1 (default)
Minimum required adapter overlap (stringency): 1 bp
Minimum required sequence length for both reads before a sequence pair gets removed: 20 bp
Length cut-off for read 1: 35 bp (default)
Length cut-off for read 2: 35 bp (default)
All Read 1 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases
All Read 2 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases (e.g. M-bias for BS-Seq applications)


This is cutadapt 1.8.1 with Python 2.7.10
Command line parameters: -f fastq -e 0.1 -q 20 -O 1 -a AGATCGGAAGAGC /Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R1_001.fastq
Trimming 1 adapter with at most 10.0% errors in single-end mode ...
Finished in 1120.14 s (11 us/read; 5.57 M reads/minute).

=== Summary ===

Total reads processed:             104,070,998
Reads with adapters:                37,295,736 (35.8%)
Reads written (passing filters):   104,070,998 (100.0%)

Total basepairs processed: 10,511,170,798 bp
Quality-trimmed:              60,385,363 bp (0.6%)
Total written (filtered):  10,371,962,798 bp (98.7%)

=== Adapter 1 ===

Sequence: AGATCGGAAGAGC; Type: regular 3'; Length: 13; Trimmed: 37295736 times.

No. of allowed errors:
0-9 bp: 0; 10-13 bp: 1

Bases preceding removed adapters:
  A: 33.2%
  C: 27.3%
  G: 18.0%
  T: 21.3%
  none/other: 0.2%

Overview of removed sequences
length	count	expect	max.err	error counts
1	26607903	26017749.5	0	26607903
2	6205626	6504437.4	0	6205626
3	2015304	1626109.3	0	2015304
4	605105	406527.3	0	605105
5	213369	101631.8	0	213369
6	149182	25408.0	0	149182
7	135972	6352.0	0	135972
8	121962	1588.0	0	121962
9	119594	397.0	0	117688 1906
10	105176	99.2	1	102213 2963
11	88007	24.8	1	85816 2191
12	85821	6.2	1	83926 1895
13	67361	1.6	1	65457 1904
14	62670	1.6	1	61353 1317
15	54158	1.6	1	52922 1236
16	52418	1.6	1	50649 1769
17	45872	1.6	1	44547 1325
18	53653	1.6	1	51881 1772
19	32783	1.6	1	31807 976
20	38147	1.6	1	36991 1156
21	33876	1.6	1	32792 1084
22	29957	1.6	1	29027 930
23	26946	1.6	1	25903 1043
24	24287	1.6	1	23345 942
25	20639	1.6	1	19936 703
26	17259	1.6	1	16587 672
27	16749	1.6	1	16162 587
28	16867	1.6	1	16228 639
29	15343	1.6	1	14818 525
30	15312	1.6	1	14839 473
31	11469	1.6	1	11036 433
32	11638	1.6	1	11297 341
33	9508	1.6	1	9202 306
34	9567	1.6	1	9247 320
35	8649	1.6	1	8336 313
36	7529	1.6	1	7227 302
37	7203	1.6	1	6931 272
38	6549	1.6	1	6284 265
39	5949	1.6	1	5672 277
40	6630	1.6	1	6219 411
41	7612	1.6	1	7372 240
42	3156	1.6	1	2969 187
43	4344	1.6	1	4203 141
44	3313	1.6	1	2980 333
45	4063	1.6	1	3670 393
46	3833	1.6	1	3560 273
47	2700	1.6	1	2496 204
48	2610	1.6	1	2426 184
49	2761	1.6	1	2577 184
50	2249	1.6	1	2072 177
51	2525	1.6	1	2172 353
52	2566	1.6	1	2157 409
53	2534	1.6	1	2364 170
54	1290	1.6	1	1091 199
55	1618	1.6	1	1328 290
56	1541	1.6	1	1287 254
57	1607	1.6	1	1360 247
58	1465	1.6	1	1005 460
59	1456	1.6	1	1271 185
60	1376	1.6	1	671 705
61	1132	1.6	1	867 265
62	1482	1.6	1	748 734
63	2263	1.6	1	993 1270
64	1402	1.6	1	752 650
65	1083	1.6	1	436 647
66	1426	1.6	1	509 917
67	2172	1.6	1	580 1592
68	3517	1.6	1	595 2922
69	13060	1.6	1	594 12466
70	12407	1.6	1	1062 11345
71	10499	1.6	1	732 9767
72	6011	1.6	1	498 5513
73	4624	1.6	1	266 4358
74	3658	1.6	1	232 3426
75	909	1.6	1	85 824
76	757	1.6	1	40 717
77	654	1.6	1	19 635
78	449	1.6	1	12 437
79	324	1.6	1	13 311
80	236	1.6	1	11 225
81	160	1.6	1	13 147
82	139	1.6	1	10 129
83	117	1.6	1	21 96
84	115	1.6	1	8 107
85	77	1.6	1	17 60
86	66	1.6	1	17 49
87	59	1.6	1	6 53
88	50	1.6	1	11 39
89	51	1.6	1	6 45
90	41	1.6	1	9 32
91	123	1.6	1	15 108
92	87	1.6	1	7 80
93	70	1.6	1	3 67
94	101	1.6	1	1 100
95	118	1.6	1	3 115
96	352	1.6	1	7 345
97	271	1.6	1	3 268
98	402	1.6	1	3 399
99	679	1.6	1	3 676
100	1933	1.6	1	4 1929
101	6032	1.6	1	14 6018


RUN STATISTICS FOR INPUT FILE: /Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R1_001.fastq
=============================================
104070998 sequences processed in total

################################################


SUMMARISING RUN PARAMETERS
==========================
Input filename: /Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R2_001.fastq
Trimming mode: paired-end
Trim Galore version: 0.4.0
Cutadapt version: 1.8.1
Quality Phred score cutoff: 20
Quality encoding type selected: ASCII+33
Adapter sequence: 'AGATCGGAAGAGC' (Illumina TruSeq, Sanger iPCR; auto-detected)
Maximum trimming error rate: 0.1 (default)
Minimum required adapter overlap (stringency): 1 bp
Minimum required sequence length for both reads before a sequence pair gets removed: 20 bp
Length cut-off for read 1: 35 bp (default)
Length cut-off for read 2: 35 bp (default)
All Read 1 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases
All Read 2 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases (e.g. M-bias for BS-Seq applications)


This is cutadapt 1.8.1 with Python 2.7.10
Command line parameters: -f fastq -e 0.1 -q 20 -O 1 -a AGATCGGAAGAGC /Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R2_001.fastq
Trimming 1 adapter with at most 10.0% errors in single-end mode ...
Finished in 1122.89 s (11 us/read; 5.56 M reads/minute).

=== Summary ===

Total reads processed:             104,070,998
Reads with adapters:                36,698,854 (35.3%)
Reads written (passing filters):   104,070,998 (100.0%)

Total basepairs processed: 10,511,170,798 bp
Quality-trimmed:             150,777,819 bp (1.4%)
Total written (filtered):  10,286,886,259 bp (97.9%)

=== Adapter 1 ===

Sequence: AGATCGGAAGAGC; Type: regular 3'; Length: 13; Trimmed: 36698854 times.

No. of allowed errors:
0-9 bp: 0; 10-13 bp: 1

Bases preceding removed adapters:
  A: 34.0%
  C: 27.6%
  G: 17.1%
  T: 21.2%
  none/other: 0.1%

Overview of removed sequences
length	count	expect	max.err	error counts
1	26153939	26017749.5	0	26153939
2	6228369	6504437.4	0	6228369
3	1938619	1626109.3	0	1938619
4	582435	406527.3	0	582435
5	209124	101631.8	0	209124
6	148620	25408.0	0	148620
7	141477	6352.0	0	141477
8	118367	1588.0	0	118367
9	119274	397.0	0	117193 2081
10	112287	99.2	1	110157 2130
11	79231	24.8	1	77576 1655
12	88909	6.2	1	87742 1167
13	62889	1.6	1	61296 1593
14	88212	1.6	1	87141 1071
15	32297	1.6	1	31572 725
16	50140	1.6	1	49221 919
17	73362	1.6	1	72127 1235
18	18878	1.6	1	18390 488
19	56164	1.6	1	55364 800
20	25818	1.6	1	25377 441
21	25577	1.6	1	25209 368
22	30079	1.6	1	29504 575
23	27440	1.6	1	26515 925
24	31423	1.6	1	30791 632
25	15234	1.6	1	14903 331
26	18175	1.6	1	17626 549
27	16789	1.6	1	16340 449
28	19705	1.6	1	19455 250
29	10913	1.6	1	10351 562
30	29223	1.6	1	28927 296
31	589	1.6	1	419 170
32	16451	1.6	1	16294 157
33	2311	1.6	1	2176 135
34	7978	1.6	1	7814 164
35	8906	1.6	1	8469 437
36	7161	1.6	1	6974 187
37	7135	1.6	1	6704 431
38	5977	1.6	1	5705 272
39	6110	1.6	1	5791 319
40	5684	1.6	1	5569 115
41	6169	1.6	1	5450 719
42	9074	1.6	1	8730 344
43	1019	1.6	1	967 52
44	4070	1.6	1	3829 241
45	6450	1.6	1	6334 116
46	1059	1.6	1	990 69
47	2522	1.6	1	2472 50
48	2376	1.6	1	2324 52
49	2482	1.6	1	2400 82
50	2639	1.6	1	2542 97
51	3781	1.6	1	3720 61
52	1078	1.6	1	1044 34
53	1123	1.6	1	1099 24
54	1612	1.6	1	1566 46
55	1690	1.6	1	1638 52
56	1080	1.6	1	1042 38
57	1340	1.6	1	1252 88
58	1278	1.6	1	1219 59
59	1014	1.6	1	955 59
60	1079	1.6	1	1021 58
61	1137	1.6	1	1038 99
62	1170	1.6	1	955 215
63	1591	1.6	1	1147 444
64	3625	1.6	1	1372 2253
65	7172	1.6	1	1690 5482
66	4560	1.6	1	1414 3146
67	1640	1.6	1	634 1006
68	582	1.6	1	180 402
69	177	1.6	1	76 101
70	124	1.6	1	50 74
71	56	1.6	1	32 24
72	67	1.6	1	33 34
73	114	1.6	1	37 77
74	266	1.6	1	228 38
75	44	1.6	1	27 17
76	66	1.6	1	27 39
77	61	1.6	1	25 36
78	32	1.6	1	17 15
79	52	1.6	1	7 45
80	59	1.6	1	20 39
81	30	1.6	1	12 18
82	36	1.6	1	13 23
83	42	1.6	1	18 24
84	97	1.6	1	8 89
85	57	1.6	1	12 45
86	39	1.6	1	10 29
87	32	1.6	1	5 27
88	23	1.6	1	9 14
89	25	1.6	1	1 24
90	16	1.6	1	6 10
91	65	1.6	1	11 54
92	64	1.6	1	8 56
93	27	1.6	1	4 23
94	16	1.6	1	3 13
95	14	1.6	1	2 12
96	46	1.6	1	3 43
97	16	1.6	1	1 15
98	72	1.6	1	4 68
99	79	1.6	1	2 77
100	230	1.6	1	1 229
101	1027	1.6	1	8 1019


RUN STATISTICS FOR INPUT FILE: /Users/sr320/data-genomic/tentacle/Geo_Pool_F_GGCTAC_L006_R2_001.fastq
=============================================
104070998 sequences processed in total

Total number of sequences analysed for the sequence pair length validation: 104070998

Number of sequence pairs removed because at least one read was shorter than the length cutoff (20 bp): 1203867 (1.16%)
```



---


## Male 


```
SUMMARISING RUN PARAMETERS
==========================
Input filename: /Users/sr320/data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R1_001.fastq
Trimming mode: paired-end
Trim Galore version: 0.4.0
Cutadapt version: 1.8.1
Quality Phred score cutoff: 20
Quality encoding type selected: ASCII+33
Adapter sequence: 'AGATCGGAAGAGC' (Illumina TruSeq, Sanger iPCR; auto-detected)
Maximum trimming error rate: 0.1 (default)
Minimum required adapter overlap (stringency): 1 bp
Minimum required sequence length for both reads before a sequence pair gets removed: 20 bp
Length cut-off for read 1: 35 bp (default)
Length cut-off for read 2: 35 bp (default)
All Read 1 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases
All Read 2 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases (e.g. M-bias for BS-Seq applications)


This is cutadapt 1.8.1 with Python 2.7.10
Command line parameters: -f fastq -e 0.1 -q 20 -O 1 -a AGATCGGAAGAGC /Users/sr320/data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R1_001.fastq
Trimming 1 adapter with at most 10.0% errors in single-end mode ...
Finished in 1235.03 s (10 us/read; 5.72 M reads/minute).

=== Summary ===

Total reads processed:             117,663,240
Reads with adapters:                36,573,174 (31.1%)
Reads written (passing filters):   117,663,240 (100.0%)

Total basepairs processed: 11,883,987,240 bp
Quality-trimmed:              93,468,521 bp (0.8%)
Total written (filtered):  11,719,003,078 bp (98.6%)

=== Adapter 1 ===

Sequence: AGATCGGAAGAGC; Type: regular 3'; Length: 13; Trimmed: 36573174 times.

No. of allowed errors:
0-9 bp: 0; 10-13 bp: 1

Bases preceding removed adapters:
  A: 30.2%
  C: 27.7%
  G: 22.0%
  T: 20.0%
  none/other: 0.1%

Overview of removed sequences
length	count	expect	max.err	error counts
1	25314985	29415810.0	0	25314985
2	7083781	7353952.5	0	7083781
3	2055289	1838488.1	0	2055289
4	528362	459622.0	0	528362
5	168427	114905.5	0	168427
6	141699	28726.4	0	141699
7	126831	7181.6	0	126831
8	103210	1795.4	0	103210
9	103800	448.8	0	102998 802
10	97754	112.2	1	95922 1832
11	73805	28.1	1	72519 1286
12	80967	7.0	1	79627 1340
13	60342	1.8	1	59215 1127
14	59644	1.8	1	58560 1084
15	52364	1.8	1	51290 1074
16	45994	1.8	1	44529 1465
17	43596	1.8	1	42339 1257
18	49349	1.8	1	47755 1594
19	30364	1.8	1	29445 919
20	35193	1.8	1	34163 1030
21	29228	1.8	1	28373 855
22	29103	1.8	1	28224 879
23	23037	1.8	1	22244 793
24	21212	1.8	1	20357 855
25	17349	1.8	1	16828 521
26	16326	1.8	1	15741 585
27	15511	1.8	1	14971 540
28	15182	1.8	1	14584 598
29	11906	1.8	1	11596 310
30	11697	1.8	1	11371 326
31	7589	1.8	1	7364 225
32	9443	1.8	1	9211 232
33	7108	1.8	1	6940 168
34	7346	1.8	1	7143 203
35	6915	1.8	1	6724 191
36	5646	1.8	1	5486 160
37	5643	1.8	1	5479 164
38	5219	1.8	1	5075 144
39	4201	1.8	1	4068 133
40	4217	1.8	1	4081 136
41	4405	1.8	1	4263 142
42	3254	1.8	1	3168 86
43	2637	1.8	1	2572 65
44	2372	1.8	1	2276 96
45	2682	1.8	1	2571 111
46	2483	1.8	1	2356 127
47	1993	1.8	1	1905 88
48	1877	1.8	1	1819 58
49	1900	1.8	1	1828 72
50	1600	1.8	1	1527 73
51	1565	1.8	1	1479 86
52	1652	1.8	1	1535 117
53	1577	1.8	1	1515 62
54	951	1.8	1	900 51
55	1053	1.8	1	980 73
56	974	1.8	1	902 72
57	1060	1.8	1	989 71
58	943	1.8	1	843 100
59	1061	1.8	1	983 78
60	764	1.8	1	652 112
61	815	1.8	1	728 87
62	819	1.8	1	642 177
63	1077	1.8	1	798 279
64	883	1.8	1	704 179
65	606	1.8	1	444 162
66	715	1.8	1	487 228
67	939	1.8	1	560 379
68	1163	1.8	1	513 650
69	3967	1.8	1	565 3402
70	3654	1.8	1	959 2695
71	3086	1.8	1	630 2456
72	1986	1.8	1	362 1624
73	1579	1.8	1	207 1372
74	1220	1.8	1	129 1091
75	300	1.8	1	76 224
76	250	1.8	1	31 219
77	211	1.8	1	17 194
78	154	1.8	1	19 135
79	133	1.8	1	18 115
80	81	1.8	1	15 66
81	59	1.8	1	7 52
82	75	1.8	1	5 70
83	87	1.8	1	11 76
84	49	1.8	1	15 34
85	31	1.8	1	6 25
86	21	1.8	1	5 16
87	29	1.8	1	4 25
88	31	1.8	1	8 23
89	25	1.8	1	7 18
90	18	1.8	1	6 12
91	44	1.8	1	6 38
92	12	1.8	1	4 8
93	27	1.8	1	1 26
94	24	1.8	1	0 24
95	30	1.8	1	2 28
96	65	1.8	1	2 63
97	57	1.8	1	2 55
98	121	1.8	1	4 117
99	182	1.8	1	5 177
100	494	1.8	1	0 494
101	1618	1.8	1	1 1617


RUN STATISTICS FOR INPUT FILE: /Users/sr320/data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R1_001.fastq
=============================================
117663240 sequences processed in total


##########################################


SUMMARISING RUN PARAMETERS
==========================
Input filename: /Users/sr320/data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R2_001.fastq
Trimming mode: paired-end
Trim Galore version: 0.4.0
Cutadapt version: 1.8.1
Quality Phred score cutoff: 20
Quality encoding type selected: ASCII+33
Adapter sequence: 'AGATCGGAAGAGC' (Illumina TruSeq, Sanger iPCR; auto-detected)
Maximum trimming error rate: 0.1 (default)
Minimum required adapter overlap (stringency): 1 bp
Minimum required sequence length for both reads before a sequence pair gets removed: 20 bp
Length cut-off for read 1: 35 bp (default)
Length cut-off for read 2: 35 bp (default)
All Read 1 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases
All Read 2 sequences will be trimmed by 15 bp from their 5' end to avoid poor qualities or biases (e.g. M-bias for BS-Seq applications)


This is cutadapt 1.8.1 with Python 2.7.10
Command line parameters: -f fastq -e 0.1 -q 20 -O 1 -a AGATCGGAAGAGC /Users/sr320/data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R2_001.fastq
Trimming 1 adapter with at most 10.0% errors in single-end mode ...
Finished in 1241.02 s (11 us/read; 5.69 M reads/minute).

=== Summary ===

Total reads processed:             117,663,240
Reads with adapters:                35,501,056 (30.2%)
Reads written (passing filters):   117,663,240 (100.0%)

Total basepairs processed: 11,883,987,240 bp
Quality-trimmed:             237,425,663 bp (2.0%)
Total written (filtered):  11,577,940,979 bp (97.4%)

=== Adapter 1 ===

Sequence: AGATCGGAAGAGC; Type: regular 3'; Length: 13; Trimmed: 35501056 times.

No. of allowed errors:
0-9 bp: 0; 10-13 bp: 1

Bases preceding removed adapters:
  A: 31.4%
  C: 27.6%
  G: 21.1%
  T: 19.9%
  none/other: 0.0%

Overview of removed sequences
length	count	expect	max.err	error counts
1	24450304	29415810.0	0	24450304
2	7075603	7353952.5	0	7075603
3	1919893	1838488.1	0	1919893
4	497991	459622.0	0	497991
5	161689	114905.5	0	161689
6	140394	28726.4	0	140394
7	131039	7181.6	0	131039
8	97843	1795.4	0	97843
9	105867	448.8	0	105078 789
10	101622	112.2	1	100317 1305
11	65604	28.1	1	64606 998
12	81956	7.0	1	81028 928
13	54306	1.8	1	53471 835
14	88001	1.8	1	86892 1109
15	26956	1.8	1	26334 622
16	46221	1.8	1	45427 794
17	72447	1.8	1	71198 1249
18	14532	1.8	1	14131 401
19	52653	1.8	1	51900 753
20	21994	1.8	1	21627 367
21	21346	1.8	1	20978 368
22	28174	1.8	1	27647 527
23	24146	1.8	1	23473 673
24	28835	1.8	1	28231 604
25	12030	1.8	1	11754 276
26	17003	1.8	1	16660 343
27	15193	1.8	1	14899 294
28	17107	1.8	1	16893 214
29	8289	1.8	1	8063 226
30	22127	1.8	1	21904 223
31	368	1.8	1	296 72
32	12935	1.8	1	12842 93
33	1642	1.8	1	1588 54
34	6090	1.8	1	6020 70
35	6540	1.8	1	6417 123
36	5260	1.8	1	5191 69
37	5160	1.8	1	5047 113
38	4361	1.8	1	4287 74
39	4410	1.8	1	4308 102
40	3904	1.8	1	3848 56
41	3923	1.8	1	3745 178
42	6239	1.8	1	6117 122
43	661	1.8	1	627 34
44	2682	1.8	1	2593 89
45	4635	1.8	1	4562 73
46	660	1.8	1	623 37
47	1770	1.8	1	1752 18
48	1684	1.8	1	1656 28
49	1691	1.8	1	1661 30
50	1906	1.8	1	1859 47
51	2614	1.8	1	2583 31
52	790	1.8	1	762 28
53	764	1.8	1	748 16
54	1098	1.8	1	1084 14
55	1178	1.8	1	1152 26
56	734	1.8	1	706 28
57	908	1.8	1	884 24
58	1053	1.8	1	1030 23
59	822	1.8	1	796 26
60	904	1.8	1	865 39
61	887	1.8	1	848 39
62	877	1.8	1	791 86
63	1074	1.8	1	950 124
64	1719	1.8	1	1136 583
65	3080	1.8	1	1439 1641
66	2169	1.8	1	1205 964
67	859	1.8	1	564 295
68	309	1.8	1	173 136
69	85	1.8	1	54 31
70	37	1.8	1	24 13
71	42	1.8	1	25 17
72	43	1.8	1	31 12
73	62	1.8	1	31 31
74	81	1.8	1	59 22
75	51	1.8	1	33 18
76	54	1.8	1	27 27
77	55	1.8	1	21 34
78	36	1.8	1	17 19
79	41	1.8	1	14 27
80	32	1.8	1	22 10
81	25	1.8	1	12 13
82	52	1.8	1	8 44
83	82	1.8	1	10 72
84	38	1.8	1	12 26
85	38	1.8	1	6 32
86	29	1.8	1	5 24
87	19	1.8	1	5 14
88	12	1.8	1	4 8
89	20	1.8	1	4 16
90	9	1.8	1	3 6
91	19	1.8	1	2 17
92	13	1.8	1	3 10
93	24	1.8	1	2 22
94	4	1.8	1	1 3
95	4	1.8	1	2 2
96	12	1.8	1	0 12
97	11	1.8	1	0 11
98	27	1.8	1	2 25
99	22	1.8	1	3 19
100	78	1.8	1	0 78
101	374	1.8	1	3 371


RUN STATISTICS FOR INPUT FILE: /Users/sr320/data-genomic/tentacle/Geo_Pool_M_CTTGTA_L006_R2_001.fastq
=============================================
117663240 sequences processed in total

Total number of sequences analysed for the sequence pair length validation: 117663240

Number of sequence pairs removed because at least one read was shorter than the length cutoff (20 bp): 1548569 (1.32%)

```