It is a directory containing several util scripts such as preparing input data, launching multiple MetaScreener executions or results consensus.

These scripts require several libraries for their correct performance, so it is recommended to use these python scripts with the metascreener singularity image "metascreener/singularity/metascreener.simg". 
For instance:

> singularity exec singularity/metascreener.simg python MetaScreener/extra_metascreener/convert/conv_to.py

In case of not running from /home, using the --bind option is recommended.
For instance:

> singularity exec --bind $PWD singularity/metascreener.simg python MetaScreener/extra_metascreener/convert/conv_to.py

# extra_metascreener/convert

## conv_to.py*
<sub><sup>*Requires ChemAxom for mol2 conversions.<sub><sup>

Convert molecule folders between sdf, pdb, pdbqt and mol2 formats.

positional arguments:

  * folder_in → molecule folder
  * {mol2,pdbqt,sdf,pdb} → Input extension [ mol2 | pdbqt | sdf | pdb ]
  * {mol2,pdbqt,sdf,pdb} → Output extension [ mol2 | pdbqt | sdf | pdb ]

optional arguments:
  * -h, --help → show this help message and exit
  * -t TIME, --time TIME → Set time limit for each conversion. 

For example:

`singularity exec --bind $PWD singularity/metascreener.simg python MetaScreener/extra_metascreener/convert/conv_to.py queries/test/ mol2 pdb`

## fragment_mol2/saltRemover.py*
<sub><sup>*Requires ChemAxom for mol2 conversions.<sub><sup>

Define salt remover and use it with all mol2 files in the indicated path.

* -d → Path with mol2 files
* -m → Define salt remover by adding molecules to Cl,Br. Enter separated by commas and without white spaces. Default [Cl,Br].

For example: 

`./MetaScreener/extra_metascreener/convert/fragment_mol2/fragment_mol2.sh -d queries/test/ -m Na`

# extra_metascreener/launchers

## launcher_bd.sh: 

Launch Blind Dockings with AutoDock Vina or Lead Finder from protein and ligand directories.

* -t → Folder with proteins. 
* -q → Folder with ligands. 
* -s → Available Software [ AD | LF ] 
* -qu → Partition for the resource allocation. 
* -j → Number of jobs per execution. 

For example:

`./MetaScreener/extra_metascreener/launchers/launcher_bd.sh -t targets/test/ -q queries/test/  -s LF -qu standard`

## launcher_ls.sh: 

Launch virtual screening with LigandScout for 0 to some omitted features (default 0 to 5).

* -t → Folder with .pmz files. 
* -l → Folder where the library is. 
* -qu → Partition for the resource allocation. 
* -AS → Lower stop of -a parameter. 
* -AE → Upper stop of -a parameter. 
* -TT → Time for LigandScout. 
* -j → Number of job per execution. 

For example:

`./MetaScreener/extra_metascreener/launchers/launcher_ls.sh -t targets/test/ -l queries/test/ -qu ladon`

# extra_metascreener/utils

## distance_ligand_point-py

Calculate the distance between a ligand and a point.

* 1º ligand in pdb, pdbqt or mol2 format
* 2º point separated by commas 

For example: 
`singularity exec --bind $PWD singularity/metascreener.simg python MetaScreener/extra_metascreener/utils/distance_ligand_point.py queries/test/GLA.mol2 2,3,1`
