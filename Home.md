# DBS Anlaysis - ChIB xyz barcode function diary

## Week 16

### Captain's log, stardate 170418: first real working version.

Made test files according the real structure and also added some data testing properties. Currently running like
```
@first_1000_reads
PERFECT_MATCH
+
QUALITY

@second_1000_reads
INCORRECT_SEQUENCES
+
QUALITY

@third_1000_reads
SOME_OF_HANDLES/BARCODES_PRESENT
+
QUALITY

@fourth_1000_reads
ONE_MISSMATCH
+
QUALITY
```
Where structure of the perfect match is according to: 
```
H1-X10’-H2-Y20’-H3-Z30’-H4-[INSERT]-h3
H1 = GCCTGCACACTACAGCGTCC
X10’ = TGCACATG
H2 = AATTACCAGGCCAGTCGGTCt
Y20’ = GTACGCAG
H3 = GATATTGCACGGTTGAACGG
Z30’ = TGTAGAGA
H4 = ACGGTTCCTCAATGTCTGCC
INSERT = AGTCAGTCAGTC
H3 = AGATGGCCGTTATGATAGCG
```
read 1:
```
@H1-X10’-H2-Y20’-H3-Z30’-H4-[INSERT]-h3
GCCTGCACACTACAGCGTCCTGCACATGAATTACCAGGCCAGTCGGTCGTACGCAGGATATTGCACGGTTGAACGGTGTAGAGAACGGTTCCTCAATGTCTGCCAGTCAGTCAGTCAGATGGCCGTTATGATAGCG
+
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
```
read 2:
```
@REVCOMP
CGCTATCATAACGGCCATCTGACTGACTGACTGGCAGACATTGAGGAACCGTTCTCTACACCGTTCAACCGTGCAATATCCTGCGTACGACCGACTGGCCTGGTAATTCATGTGCAGGACGCTGTAGTGTGCAGGC
+
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
```

**Current problem:** now ChIB setting is working for test files but having problem with real data. When running debug (which also is updated to actually run without parallel processes now) I get ValueError for hamming distance function. My guess is the positional data is outside the length of r1Seq (which is the only sequence looked at right now, not sure how to look in r1Seq right now).

## Week 15

### Captain's log, stardate 170412: Finished and incorporated barcode reader. 

Solved reading problem (with Eriks help) by not providing the path as a string but rather a path (meaning the change settings command reads it as an absolute path and provides it into the settings as the actual path (/usr/tobiasfrick/...) instead of ~.

```
dbs_change_settings ./repeat_baseline/ ChIB_barcode_file=~/ChIB/bc_list.fa
```
Also had to change the reading row in software to take the self.analysisfolder.ChIB_file_name as a string. Had some minor problem with xyz bc ID:s being in DOS newline format meaning I had to convert them with bash. Wrote a non-GitHub script for conserving fasta file format after using conversion command (separate_>_from_fasta.py isch).
```
tr -d '\015' <DOS-file >UNIX-file
```
Now I have to build main function. Right now at the point of successfully using matchSequence for r1seq and real_h1 and real_h2 if self.h1 exists (which is created previously, in identifyDirection. 

**Next time:** Make a test file with h1, h2, h3, h4 and xyz in between. Right now only h1-NNN-h2-NNNN-h3. 

### Captain's log, stardate 170411: Barcode reader

- Putting the previous problems on ice, discussed them with Erik and solved most of them (it was a minor syntax error quickly fixed, visible in updated GitHub now).

I've written the barcode reader and also modified it from taking one x-file, one y-file and one z-file for barcodes. Now it instead takes one file and classifies them accordingly. **NB:** Due to how dictionaries are created and to the nature of the assignment I've assumed that the barcodes are grouped according to their 'major key', aka the X, Y and Z. When the dictionary creator function (read_ChIB_barcode_dict()) encounters a new major key it creates that major key and so, empties any prior entries in that category.
```
X.##
NNNNNNNNNNNN
X.##
NNNNNNNNNNNN
Y.##
NNNNNNNNNNNN
Y.##
NNNNNNNNNNNN
```
Also successfully implemented settings for providing file name in settings so it works with the dbs_change_settings command. Had some minor problems at first before remembering you can't write with blank spaces in between the word when changing the barcode file path.

**Wrong way to do it**
```
dbs_change_settings ./repeat_baseline/ ChIB_barcode_file = '~/ChIB/bc_list.fa'
```
**Right way to do it**
```
dbs_change_settings ./repeat_baseline/ ChIB_barcode_file='~/ChIB/bc_list.fa'
```
**Current problem:** When my barcode dict function runs, it says it cannot find the file specified in settings. The path checks out so I'm suspecting something fishy with reading files when running multiprocessing. 

## Week 14

### Captain's log, stardate 170405: Setting up logbook

What has been done before creation of logbook
* Added the hard-coded sequences under ChIB setting type for importing.
   - To be compatible with direction_identifier(), it imports H1 and H4 in the ChIB setup as H1 and H2. 
   - Also imports all the handle sequences for ChIB-analysis as real_H1, real_H2, real_H3, real_H4 to make scripts less confusing.
* Integrated ChIB setting in analysisfolder/settings (added ".type" feature ChIB)
   - Works for running ChIB data under settings type='ChIB', finds the target H1/H2 (real_H1/real_H4
* Integrated check in foreachread function
```
if read.settings.type = 'ChIB':
    readpair.xyz_barcode_identifier()
    readpair.fixInsert()
else:
    readpair.fixInsert()
    readpair.matchDBS()
```
This since the ChIB won't need to seed DBS:s and should have already classified reads within teh xyz_barcode_identifier() when its working properly. Right now trying to get a working syntax for matchSequence() in the xyz_barc_identifier(). Currently running like:
```
sys.stderr.write(self.matchSequence(self.r1Seq,handle_sequence,missmatchesAllowed,startOfRead=True,breakAtFirstMatch=True)+'\n')               
```
Where handle_sequence is from a for-loop over the handles (real_H2, realH3 so far). Does not work, when running I get ** concatenate needs list, not str **. This syntax is (almost directly taken from direction_identifier().
```
self.h1 = self.matchSequence(self.r1Seq,H1,missmatchesAllowed,startOfRead=True,breakAtFirstMatch=True)
```
I have imported missmatchesAllowed in the same way and real_H2/real_H3 in the same way H1 is imported.