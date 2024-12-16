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

Alternatively, you can build a protein from an existing pdb file (here, protein.pdb).  There are two energy function that are most likely to
be used: an ALL-ATOM model or an UNITED ATOM  model.  For the ALL-ATOM model, use `source leaprc.ff03`, and for the UNITED 
ATOM  model, use `source leaprc.ff03ua`.

```
   source leaprc.ff03
   mol=loadpdb protein.pdb.
   saveamberparm mol mol.prmtop  mol.inpcrd
   savepdb mol mol.pdb              
   quit  
```                                             

On the beginning LEaP is reading force field parameters and AMBER libraries, and finally three files are produced: ''mol.prmtop'' with topology, ''mol.inpcrd'' with coordinates and ''mol.pdb'' which is PDB file that you can use to visualize the protein.

'''NOTE''': Remove all hydrogens belonging to amino acid and nucleic residues, LEaP will add them according to AMBER libraries. In case of wrong atom names or atoms types or residue names, you will find appropriate warnings in ''leap.log'' file which is output file from LEaP.

'''NOTE''': In case you want to use igb=8 implicit solvent model, add the following line to your leap.in file. (For more details, Ctrl+F igb=8 in AMBER manual)

   set default PBradii mbondi3