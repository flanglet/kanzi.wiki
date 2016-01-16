
See some examples below:

{{{
java -cp kanzi.jar kanzi.app.BlockCompressor -help

-help                : display this message
-verbose             : set the verbosity level [0..4]
                       0=silent, 1=default, 2=display block size (byte rounded),
                       3=display timings, 4=display extra information
-overwrite           : overwrite the output file if it already exists
-input=<inputName>   : mandatory name of the input file to encode
-output=<outputName> : optional name of the output file (defaults to <input.knz>) or 'none' for dry-run
-block=<size>        : size of the input blocks, multiple of 16, max 1 GB (transform dependent), min 1 KB, default 1 MB
-entropy=<codec>     : entropy codec to use [None|Huffman*|ANS|Range|PAQ|FPAQ|TPAQ|CM]
-transform=<codec>   : transform to use [None|BWT*|BWTS|Snappy|LZ4|RLT]
                       for BWT(S), an optional GST can be provided: [MTF|RANK|TIMESTAMP]
                       EG: BWT+RANK or BWTS+MTF (default is BWT+MTF)
-checksum            : enable block checksum
-jobs=<jobs>         : number of concurrent jobs

EG. java -cp kanzi.jar kanzi.app.BlockCompressor -input=foo.txt -output=foo.knz -overwrite -transform=BWT+MTF -block=4m -entropy=FPAQ -verbose=3 -jobs=4


java -cp kanzi.jar kanzi.app.BlockDecompressor -help
-help                : display this message
-verbose             : set the verbosity level [0..4]
                       0=silent, 1=default, 2=display block size (byte rounded),
                       3=display timings, 4=display extra information
-overwrite           : overwrite the output file if it already exists
-input=<inputName>   : mandatory name of the input file to decode
-output=<outputName> : optional name of the output file or 'none' for dry-run
-jobs=<jobs>         : number of concurrent jobs

EG. java -cp kanzi.jar kanzi.app.BlockDecompressor -input=foo.knz -overwrite -verbose=2 -jobs=2
}}}

*Testing the compressor

All tests performed on a desktop i7-2600 @3.40GHz, Win7, 16GB RAM with Oracle JDK7.

With BWT+MTF transform and Huffman codec, no checksum and block of 4000000 bytes

{{{
java -cp kanzi.jar kanzi.app.BlockCompressor -input=c:\temp\rt.jar -output=c:\temp\rt.knz -overwrite -block=4000000 -transform=bwt+mtf -entropy=huffman
Encoding ...

Encoding:          5880 ms
Input size:        60008624
Output size:       16175625
Ratio:             0.269555
Throughput (KB/s): 9966
}}}

With BWT+MTF transform and FPAQ codec, no checksum and block of 4000000 bytes. A bit slower but better compression ratio.

{{{
java -cp kanzi.jar kanzi.app.BlockCompressor -input=c:\temp\rt.jar -output=c:\temp\rt.knz -overwrite -block=4000000 -transform=bwt+mtf -entropy=fpaq
Encoding ...

Encoding:          7128 ms
Input size:        60008624
Output size:       15470922
Ratio:             0.25781164
Throughput (KB/s): 8221
}}}

With raw BWT transform and CM codec, no checksum and block of 4000000 bytes. 

{{{
java -cp kanzi.jar kanzi.app.BlockCompressor -input=c:\temp\rt.jar -output=c:\temp\rt.knz -overwrite -block=4000000 -transform=bwt -entropy=cm
Encoding ...

Encoding:          11748 ms
Input size:        60008624
Output size:       14014782
Ratio:             0.23354614
Throughput (KB/s): 4988

}}}

With raw BWT transform and PAQ codec, no checksum and block of 4000000 bytes.

{{{
java -cp kanzi.jar kanzi.app.BlockCompressor -input=c:\temp\rt.jar -output=c:\temp\rt.knz -overwrite -block=4000000 -transform=bwt -entropy=paq
Encoding ...

Encoding:          22564 ms
Input size:        60008624
Output size:       14027430
Ratio:             0.2337569
Throughput (KB/s): 2597
}}}

With no transform and TPAQ codec, no checksum and block of 4000000 bytes.

{{{

java -cp kanzi.jar kanzi.app.BlockCompressor -input=c:\temp\rt.jar -output=c:\temp\rt.knz -block=4000000 -overwrite -transform=none -entropy=TPAQ
Encoding ...

Encoding:          60231 ms
Input size:        60008624
Output size:       11768642
Ratio:             0.19611585
Throughput (KB/s): 972
}}}

With LZ4 transform,no entropy, no checksum and block of 8 MB. Lower compression ratio but very fast.

{{{
java -cp kanzi.jar kanzi.app.BlockCompressor -input=c:\temp\rt.jar -output=c:\temp\rt.knz -overwrite -block=8M -transform=lz4 -entropy=none
Encoding ...

Encoding:          530 ms
Input size:        60008624
Output size:       28357151
Ratio:             0.4725513
Throughput (KB/s): 110570
}}}

With Snappy transform and Huffman codec, checksum, verbose and block of 4 MB. Using the Go version. The verbose option shows the impact of each step for each block.
{{{

go run BlockCompressor.go -input=c:\temp\rt.jar -output=c:\temp\rt.knz -overwrite -block=4M -verbose=2 -checksum -entropy=huffman -transform=snappy
Input file name set to 'c:\temp\rt.jar'
Output file name set to 'c:\temp\rt.knz'
Block size set to 4194304 bytes
Verbose set to true
Overwrite set to true
Checksum set to true
Using SNAPPY transform (stage 1)
Using HUFFMAN entropy codec (stage 2)
Using 1 job
Encoding ...
Block 1: 4194304 => 1890979 => 1600751 (38%)  [a613036f]
Block 2: 4194304 => 2050610 => 1732467 (41%)  [d43e35e6]
Block 3: 4194304 => 2003638 => 1709664 (40%)  [c178520c]
Block 4: 4194304 => 1959657 => 1665636 (39%)  [6b76374b]
Block 5: 4194304 => 1772464 => 1511519 (36%)  [4add340a]
Block 6: 4194304 => 1817654 => 1544189 (36%)  [2b22c33b]
Block 7: 4194304 => 1926893 => 1637761 (39%)  [414e8c24]
Block 8: 4194304 => 2001918 => 1700592 (40%)  [ee3876e0]
Block 9: 4194304 => 1958682 => 1655871 (39%)  [a4abcf1d]
Block 10: 4194304 => 1906796 => 1624356 (38%)  [de6ce5eb]
Block 11: 4194304 => 2111934 => 1790777 (42%)  [ae2e1ac1]
Block 12: 4194304 => 2225195 => 1891126 (45%)  [98235e9f]
Block 13: 4194304 => 2348021 => 1984271 (47%)  [8b38b0c6]
Block 14: 4194304 => 2218619 => 1880501 (44%)  [fa1cc886]
Block 15: 1288368 => 416802 => 357200 (27%)  [40559fcc]

Encoding:          869 ms
Input size:        60008624
Output size:       24286701
Ratio:             0.404720
Throughput (KB/s): 67436
}}}

Decode with verbose mode (Go then Java):
{{{
go run BlockDecompressor.go -input=c:\temp\rt.knz -output=c:\temp\rt.jar -overwrite -verbose=3
Input file name set to 'c:\temp\rt.knz'
Output file name set to 'c:\temp\rt.jar'
Verbose set to true
Overwrite set to true
Using 1 job
Decoding ...
Checksum set to true
Block size set to 4194304 bytes
Using SNAPPY transform (stage 1)
Using HUFFMAN entropy codec (stage 2)
Block 1: 1600751 => 1890979 [22 ms] => 4194304 [13 ms]  [a613036f]
Block 2: 1732467 => 2050610 [23 ms] => 4194304 [12 ms]  [d43e35e6]
Block 3: 1709664 => 2003638 [22 ms] => 4194304 [12 ms]  [c178520c]
Block 4: 1665636 => 1959657 [21 ms] => 4194304 [12 ms]  [6b76374b]
Block 5: 1511519 => 1772464 [20 ms] => 4194304 [12 ms]  [4add340a]
Block 6: 1544189 => 1817654 [20 ms] => 4194304 [13 ms]  [2b22c33b]
Block 7: 1637761 => 1926893 [21 ms] => 4194304 [13 ms]  [414e8c24]
Block 8: 1700592 => 2001918 [22 ms] => 4194304 [12 ms]  [ee3876e0]
Block 9: 1655871 => 1958682 [22 ms] => 4194304 [12 ms]  [a4abcf1d]
Block 10: 1624356 => 1906796 [21 ms] => 4194304 [12 ms]  [de6ce5eb]
Block 11: 1790777 => 2111934 [23 ms] => 4194304 [13 ms]  [ae2e1ac1]
Block 12: 1891126 => 2225195 [23 ms] => 4194304 [13 ms]  [98235e9f]
Block 13: 1984271 => 2348021 [26 ms] => 4194304 [13 ms]  [8b38b0c6]
Block 14: 1880501 => 2218619 [23 ms] => 4194304 [13 ms]  [fa1cc886]
Block 15: 357200 => 416802 [6 ms] => 1288368 [3 ms]  [40559fcc]

Decoding:          527 ms
Input size:        24286701
Output size:       60008624
Throughput (KB/s): 111199

java -cp kanzi.jar kanzi.app.BlockDecompressor -input=c:\temp\rt.knz -output=c:\temp\rt.jar -overwrite -verbose=2 
Input file name set to 'c:\temp\rt.knz'
Output file name set to 'c:\temp\rt.jar'
Verbose set to true
Overwrite set to true
Using 1 job
Decoding ...
Checksum set to true
Block size set to 4194304 bytes
Using SNAPPY transform (stage 1)
Using HUFFMAN entropy codec (stage 2)
Block 1: 1600751 => 1890979 => 4194304  [a613036f]
Block 2: 1732467 => 2050610 => 4194304  [d43e35e6]
Block 3: 1709664 => 2003638 => 4194304  [c178520c]
Block 4: 1665636 => 1959657 => 4194304  [6b76374b]
Block 5: 1511519 => 1772464 => 4194304  [4add340a]
Block 6: 1544189 => 1817654 => 4194304  [2b22c33b]
Block 7: 1637761 => 1926893 => 4194304  [414e8c24]
Block 8: 1700592 => 2001918 => 4194304  [ee3876e0]
Block 9: 1655871 => 1958682 => 4194304  [a4abcf1d]
Block 10: 1624356 => 1906796 => 4194304  [de6ce5eb]
Block 11: 1790777 => 2111934 => 4194304  [ae2e1ac1]
Block 12: 1891126 => 2225195 => 4194304  [98235e9f]
Block 13: 1984271 => 2348021 => 4194304  [8b38b0c6]
Block 14: 1880501 => 2218619 => 4194304  [fa1cc886]
Block 15: 357200 => 416802 => 1288368  [40559fcc]

Decoding:          529 ms
Input size:        24286701
Output size:       60008624
Throughput (KB/s): 110779
}}}

**Silesia corpus compression tests**


Compression results for the Silesia Corpus (http://sun.aei.polsl.pl/~sdeor/index.php?page=silesia)


|| Encoder/Decoder || Compression || Compression ||  || Decompression ||  || Compression ||
|| Version || Type || Time (ms) || Throughput (KB/s) || Time (ms) || Throughput (KB/s) || Ratio ||
|| Java 3/15 || CM || 38688 || 5350 || 26950 || 7680 || 24.05% || 
|| Java 3/15+flags || CM || 36371 || 5691 || 25884 || 7996 || 24.05% || 
|| Go 3/15 || CM || 55957 || 3699 || 42922 || 4822 || 24.05% || 
|| Java 3/15 || RANGE || 25390 || 8152 || 13966 || 14820 || 25.62% || 
|| Java 3/15+flags || RANGE || 24449 || 8465 || 13870 || 14922 || 25.62% || 
|| Go 3/15 || RANGE || 29145 || 7101 || 15194 || 13622 || 25.62% || 
|| Java 3/15 || ANS || 26701 || 7751 || 12663 || 16345 || 25.62% || 
|| Java 3/15+flags || ANS || 25594 || 8087 || 12625 || 16394 || 25.62% || 
|| Go 3/15 || ANS || 30045 || 6889 || 13595 || 15224 || 25.62% || 
|| Java 3/15 || PAQ || 50750 || 4078 || 39081 || 5296 || 23.90% || 
|| Java 3/15+flags || PAQ || 48208 || 4293 || 37577 || 5508 || 23.90% || 
|| Go 3/15 || PAQ || 78791 || 2627 || 66148 || 3129 || 23.90% || 
|| Java 3/15 || HUFFMAN || 25202 || 8212 || 11788 || 17558 || 25.75% || 
|| Java 3/15+flags || HUFFMAN || 24554 || 8429 || 11737 || 17634 || 25.75% || 
|| Go 3/15 || HUFFMAN || 28089 || 7368 || 13565 || 15258 || 25.75% || 
|| Java 3/15 || FPAQ || 30892 || 6700 || 20928 || 9890 || 24.51% || 
|| Java 3/15+flags || FPAQ || 30141 || 6867 || 20676 || 10010 || 24.51% || 
|| Go 3/15 || FPAQ || 46216 || 4478 || 32851 || 6300 || 24.51% || 

The tests were performed on a desktop i7-2600 @3.40GHz, Win7, 16GB RAM with Oracle JDK8 (1.8.0_31) and Google Go 1.4.

Average of median 3 (of 5) tests used.

The BWT+MTF transform was used for all tests. No checksum. 1 thread only.

Java optimized flags: -Xms1024M -XX:-UseCompressedOops -XX:+UseTLAB -XX:+AggressiveOpts -XX:+UseFastAccessorMethods 

The block size was set arbitrarily to 4000000 bytes. Bigger sizes yield better compression ratios and smaller sizes yield better speed.

The compression ratio is the size of the compressed file divided by the size of the original size.

Full results: https://code.google.com/p/kanzi/wiki/SilesiaPerfs

Max compression results for Silesia (block size is 40 MB). Encoding times are for java:

{{{
Original:        211,938,580
BWT+MTF+Huffman:  53,039,077  (33 sec)
BWT+MTF+Range:    52,743,063  (33 sec)
BWT+MTF+ANS:      52,742,897  (34 sec)
BWT+MTF+FPAQ:     50,434,465  (38 sec)
BWT+CM:           46,675,899  (53 sec)
BWT+PAQ:          46,644,815  (96 sec) 
TPAQ:             42,788,039 (200 sec)
}}}
