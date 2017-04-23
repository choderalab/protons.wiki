# Setting up a kinase simulation

 Please post any errors you might have on the constph slack channel so I can look
 into them when I get back.

 Note: You may want to try this without a ligand first.
 While the code should support it in theory, the ligand inclusion from
  a structure perspective is in no way streamlined yet. I'll add instructions at the end on how
  to give that a try.

 ## Procedure

* Grab a kinase structure from the pdb finder repo

* Manually rename all histidines to HIP, all ASP to AS4 and all GLU to GL4.

Use `app.modeler` to add any missing atoms, which should include some hydrogens.
To help you, there are templates linked through the
`protons.ff` module.

protonsff
hydrogens
bonds
ions
gaff

Be sure to load the provided bond definitions into topology before reading a pdb(x) file to be able to recognize residues correctly.
You will also need to load the hydrogen definitions into modeller before adding hydrogens.

Use modeller to add solvent, and include some salt. You can use the standard water models included with openmm.
The ion models are provided through the ff module.

Minimize, and simulate using the ForceFieldProtonDrive

The most complete example is probably under tests/test_ff.py in the
test_create_peptide_simulation_using_protons_xml test function.



## Ligands

The protons.ligands module provides tools to parametrize a ligand. This requires schrodinger and openeye tools.

Use the generate_protons_ffxml function. It is recommended to provide it with a mae file, but a mol2 file should also work.
Make sure that all atoms have unique names, and match the pdb file you will use to simulate. You will also need to make sure that all possible protons
are included. You can run epik once to find out which ones need to be there.

Note that it might be easiest to add these atoms to the pdb file first, and subsequently delete the ones that are no longer necessary after you've seen the
output from epik/protons.ligands.

If you run the prepared ligand structure, it should give you the location of the ffxml file that was generated. Double-check it for errors
and please report when you see them.

If you prepared the same atom names in the pdb file, it should be relatively straightforward from here. Provide the forcefield
template to the app.ForceField class, and it should recognize your ligand. Proceed as you would with a protein simulation.

I recommend you try imatinib-abl first. It's been parametrized successfully before. 
