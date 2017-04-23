# Setting up a kinase simulation

 Please post any errors you might have on the constph slack channel so I can look
 into them when I get back.

***Note:*** You may want to try this without a ligand first.
While the code should support it in theory, the ligand inclusion from a structure perspective is in no way streamlined yet.
I'll add instructions at the end on how to give that a try.

## Procedure

The most complete example is under [`tests/test_ff.py`](https://github.com/choderalab/protons/blob/master/protons/tests/test_ff.py#L39-L87) in the
`test_create_peptide_simulation_using_protons_xml` test function, but the required steps are detailed below.

### Grab a kinase structure from the [`pdbfinder`](https://github.com/choderalab/pdbfinder) repo

### Manually rename residues to their titratable forms
* all histidines to `HIP`
* all `ASP` to `AS4`
* all `GLU` to `GL4`.

### Use `app.modeler` to add any missing atoms, which should include some hydrogens.

To help you, paths to useful OpenMM-format `xml` files are provided as [variables in the `protons.ff` module](https://github.com/choderalab/protons/blob/master/protons/ff.py):
* `protonsff`
* `hydrogens`
* `bonds`
* `ions`
* `gaff`

Be sure to load the provided bond definitions into topology before reading a pdb(x) file to be able to recognize residues correctly.

### You will also need to load the hydrogen definitions into `app.Modeller` before adding hydrogens; use can feed the `protons.ff.hydrogens` file path to [Modeller.loadHydrogenDefinitions()](http://docs.openmm.org/7.1.0/api-python/generated/simtk.openmm.app.modeller.Modeller.html#simtk.openmm.app.modeller.Modeller.loadHydrogenDefinitions) for this:
```python
modeller.loadHydrogenDefinitions(protons.ff.hydrogens)
```

### Use `app.Modeller` to add solvent, and include some salt. 
You can use the standard water models included with openmm.
The ion models are [provided through the `ff` module](https://github.com/choderalab/protons/blob/master/protons/ff.py) (e.g. `protons.ff.ions_tip3p`).

### Minimize the system normally

### Simulate using the `ForceFieldProtonDrive`.

Rough example:
```python

    from openmmtools.integrators import BAOABIntegrator

    integrator = BAOABIntegrator(temperature, friction, dt)
    integrator.setConstraintTolerance(constraintTolerance)

    driver = ForceFieldProtonDrive(
        system, temperature, 7.0, [ff.protonsff],
        topology, integrator, debug=False, pressure=pressure,
        ncmc_steps_per_trial=1, implicit=False, cationName="NA",
        anionName="CL")

    simulation = app.Simulation(
        topology,
        system,
        driver.compound_integrator,
        platform)
    simulation.context.setPositions(positions)
    simulation.context.setVelocitiesToTemperature(temperature)

    # Run simulation by alternating between integration and protonation state update
    for iteration in range(niterations):
        simulation.step(nsteps_per_iteration)
        driver.update(simulation.context, nattempts=nattempts_per_iteration)
```


## Ligands

The `protons.ligands` module provides tools to parametrize a ligand. 
This requires `schrodinger` and `openeye` tools.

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
