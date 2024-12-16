When you want to use [[AMBER]], either on its own to run MD, you need to have two files at your disposal. These are the topology file (which describes the atom types, connectivity of atoms, force field parameters for angles, etc.) and the coordinate file (xyz coordinates of your system).

Below you can find simple LEaP scripts generating topology and coordinate files. First, run ONE of the following commands:

```  
xleap -f leap.in
xleap < leap.in
tleap -f leap.in
tleap < leap.in
```

where [[leap.in]] is a name of the script. 

''xleap'' is a graphical version of ''tleap'' therefore sometimes is easier to call ''tleap''. Personally, I prefer tleap.

So, what to put in [[leap.in]]? There are some options.

If you don't have a structure (whether generated as an X-ray structure, or from Alphafold, etc), you could build a peptide/protein from a sequence:

```
  source leaprc.ff03
  mol = sequence {NALA ALA ALA ALA ALA ALA ALA CALA}
  saveamberparm mol mol.prmtop mol.inpcrd
  savepdb mol mol.pdb
  quit
```

**NOTE:** In this example, we are using the ff03 force field. You may wish to use a different one.

Alternatively, you can build a protein from an existing pdb file (here, protein.pdb). See below for how a pdb file should be properly formatted for use with LEaP.  There are two energy function that are most likely to
be used: an ALL-ATOM model or an UNITED ATOM  model.  For the ALL-ATOM model, use `source leaprc.ff03`, and for the UNITED 
ATOM  model, use `source leaprc.ff03ua`.

```
   source leaprc.ff03
   mol=loadpdb protein.pdb.
   saveamberparm mol mol.prmtop  mol.inpcrd
   savepdb mol mol.pdb              
   quit  
```                                             

First, LEaP is reading force field parameters and AMBER libraries, and finally three files are produced: `mol.prmtop`, which gives topological details, `mol.inpcrd`, which gives appropriately formatted coordinates, and `mol.pdb`, which is a PDB file that you can use to visualize the protein.

**NOTE:** Remove all hydrogens belonging to amino acid and nucleic residues, LEaP will add them according to AMBER libraries. In case of wrong atom names or atoms types or residue names, you will find appropriate warnings in the [[leap.log]] file which is produced by LEaP.

### Proper formatting of pdb files for use with LEaP

Depending on the source of the pdb file, you may need to reformat it before use with LEaP, as [[AMBER]] requires certain naming conventions. 

For example, some of the H atoms are inappropriately noted here:

```
REMARK  NALA
ATOM      1  N   ALA     1       4.690   2.524   1.502
ATOM      2 1H   ALA     1       5.123   1.608   1.471
ATOM      3 2H   ALA     1       4.064   2.608   2.285
ATOM      4 2H   ALA     1       5.478   3.159   1.619
ATOM      5  CA  ALA     1       4.023   2.813   0.213
ATOM      6  HA  ALA     1       3.141   2.178   0.136
ATOM      7  CB  ALA     1       3.567   4.278   0.132
ATOM      8 1HB  ALA     1       4.417   4.951   0.261
ATOM      9 2HB  ALA     1       3.103   4.465  -0.837
ATOM     10 3HB  ALA     1       2.836   4.479   0.916
ATOM     11  C   ALA     1       4.949   2.387  -0.927
ATOM     12  O   ALA     1       4.840   1.244  -1.353
ATOM     13  N   PHE     2       5.909   3.231  -1.323
ATOM     14  H   PHE     2       5.754   4.207  -1.120
ATOM     15  CA  PHE     2       7.293   2.871  -0.989
ATOM     16  HA  PHE     2       7.512   1.851  -1.311
ATOM     17  CB  PHE     2       8.262   3.844  -1.679
ATOM     18 2HB  PHE     2       8.096   3.798  -2.756
ATOM     19 3HB  PHE     2       8.038   4.862  -1.355
ATOM     20  CG  PHE     2       9.726   3.561  -1.399
ATOM     21  CD1 PHE     2      10.475   2.762  -2.283
ATOM     22  HD1 PHE     2      10.004   2.342  -3.160
ATOM     23  CE1 PHE     2      11.834   2.503  -2.025
ATOM     24  HE1 PHE     2      12.406   1.886  -2.704
ATOM     25  CZ  PHE     2      12.447   3.041  -0.879
ATOM     26  HZ  PHE     2      13.489   2.838  -0.676
ATOM     27  CE2 PHE     2      11.700   3.835   0.009
ATOM     28  HE2 PHE     2      12.165   4.240   0.896
ATOM     29  CD2 PHE     2      10.342   4.094  -0.251
ATOM     30  HD2 PHE     2       9.763   4.693   0.439
ATOM     31  C   PHE     2       7.386   2.911   0.540
ATOM     32  O   PHE     2       6.994   3.978   1.066
ATOM     33  OXT PHE     2       7.287   1.835   1.161
TER
END
```

This can be rectified by using the **protonate** script from [[AMBER]]. **protonate** (with the -k flag) reads through a PDB and replaces any hydrogen atoms it does not recognize with their AMBER equivalents. If you have AMBER installed, have set the $AMBERHOME variable and have included $AMBERHOME/exe in your $PATH - you should just be able to run it like this: 

```
protonate -k -i protein.pdb -o protein_amber.pdb
```
This gives the following output, which is ready to use with LEaP:

```
ATOM      1  N   ALA     1       4.690   2.524   1.502
ATOM      2  H1  ALA     1       5.123   1.608   1.471
ATOM      3  H2  ALA     1       5.478   3.159   1.619
ATOM      4  H3  ALA     1       4.064   2.608   2.285
ATOM      5  CA  ALA     1       4.023   2.813   0.213
ATOM      6  HA  ALA     1       3.141   2.178   0.136
ATOM      7  CB  ALA     1       3.567   4.278   0.132
ATOM      8 1HB  ALA     1       2.836   4.479   0.916
ATOM      9 2HB  ALA     1       4.417   4.951   0.261
ATOM     10 3HB  ALA     1       3.103   4.465  -0.837
ATOM     11  C   ALA     1       4.949   2.387  -0.927
ATOM     12  O   ALA     1       4.840   1.244  -1.353
ATOM     13  N   PHE     2       5.909   3.231  -1.323
ATOM     14  H   PHE     2       5.754   4.207  -1.120
ATOM     15  CA  PHE     2       7.293   2.871  -0.989
ATOM     16  HA  PHE     2       7.512   1.851  -1.311
ATOM     17  CB  PHE     2       8.262   3.844  -1.679
ATOM     18 3HB  PHE     2       8.038   4.862  -1.355
ATOM     19 2HB  PHE     2       8.096   3.798  -2.756
ATOM     20  CG  PHE     2       9.726   3.561  -1.399
ATOM     21  CD1 PHE     2      10.475   2.762  -2.283
ATOM     22  HD1 PHE     2      10.004   2.342  -3.160
ATOM     23  CE1 PHE     2      11.834   2.503  -2.025
ATOM     24  HE1 PHE     2      12.406   1.886  -2.704
ATOM     25  CZ  PHE     2      12.447   3.041  -0.879
ATOM     26  HZ  PHE     2      13.489   2.838  -0.676
ATOM     27  CE2 PHE     2      11.700   3.835   0.009
ATOM     28  HE2 PHE     2      12.165   4.240   0.896
ATOM     29  CD2 PHE     2      10.342   4.094  -0.251
ATOM     30  HD2 PHE     2       9.763   4.693   0.439
ATOM     31  C   PHE     2       7.386   2.911   0.540
ATOM     32  O   PHE     2       6.994   3.978   1.066
ATOM     33  OXT PHE     2       7.287   1.835   1.161
END
```