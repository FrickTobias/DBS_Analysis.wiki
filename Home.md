# DBS Anlaysis - Frick's fork logbook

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

### Captain's log, stardate 170405: Barcode reader

- Putting the previous problems on ice, discussed them with Erik and solved most of them (it was a minor syntax error quickly fixed, visible in updated GitHub now -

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