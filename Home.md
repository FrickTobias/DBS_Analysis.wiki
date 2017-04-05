#DBS Anlaysis - Frick's fork logbook

## Week 14

### Captain's log, stardate 170305: Setting up logbook

What has been done before creation of logbook
* Integrated ChIB setting in analysisfolder/settings (added .type)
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
´´´ 
Where handle_sequence is from a for-loop over the handles (real_H2, realH3 so far). Does not work, when running I get ** concatenate needs list, not str **. This syntax is (almost directly taken from direction_identifier().
```
self.h1 = self.matchSequence(self.r1Seq,H1,missmatchesAllowed,startOfRead=True,breakAtFirstMatch=True)
´´´
I have imported missmatchesAllowed in the same way and real_H2/real_H3 in the same way H1 is imported.