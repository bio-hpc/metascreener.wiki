It is a directory containing several util scripts such as preparing input data, launching multiple MetaScreener executions or results consensus.

These scripts require several libraries for their correct performance, so using these python scripts with the metascreener singularity image "metascreener/singularity/metascreener.simg" is recommended. 
For instance:

> singularity exec singularity/metascreener.simg python MetaScreener/extra_metascreener/convert/conv_to.py

In case of not running from /home, using the --bind option is recommended.
For instance:

> singularity exec --bind $PWD singularity/metascreener.simg python MetaScreener/extra_metascreener/convert/conv_to.py

# extra_metascreener/convert

## conv_to.py*
<sub><sup>*Requires ChemAxom for mol2 conversions.<sub><sup>

Convert molecule folders between sdf, pdb, pdbqt and mol2 formats.

Positional arguments:

  * folder_in → molecule folder
  * {mol2,pdbqt,sdf,pdb} → Input extension [ mol2 | pdbqt | sdf | pdb ]
  * {mol2,pdbqt,sdf,pdb} → Output extension [ mol2 | pdbqt | sdf | pdb ]

Optional arguments:
  * -h, --help → show this help message and exit
  * -t TIME, --time TIME → Set time limit for each conversion. 

For example:

`singularity exec --bind $PWD singularity/metascreener.simg python MetaScreener/extra_metascreener/convert/conv_to.py queries/test/ mol2 pdb`

## fragment_mol2/saltRemover.py*
<sub><sup>*Requires ChemAxom for mol2 conversions.<sub><sup>

Define salt remover and use it with all mol2 files in the indicated path.

* -d → Path with mol2 files
* -m → Define salt remover by adding molecules to Cl, Br. Enter separated by commas and without white spaces. Default [Cl, Br].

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
* -j → Number of jobs per execution. 

For example:

`./MetaScreener/extra_metascreener/launchers/launcher_ls.sh -t targets/test/ -l queries/test/ -qu standard`

# extra_metascreener/results

## analyze_residues_plip.py

Look for a list of residues in MetaScreener's finished executions.

Positional arguments:
* prefix | folder → Folder or prefix of the finished MetaScreener executions.
* residues [ all | VAL_293:TYR_299:THR_305:SER_300:PHE_306:PHE_301:PHE_298:PHE_289:MET_304:LYS_297:LYS_291:ILE_302:HIS_303:GLU_296:GLU_292:GLN_307:GLN_290:CYS_295:ASP_294 ] → list of residues to search.
* input gap → Number to add to the input position.
* output gap → Number to add to the output position. 

For example:

`singularity exec --bind $PWD singularity/metascreener.simg python MetaScreener/extra_metascreener/results/analyze_residues_plip.py BD_AD_1le0_GLA_ TRP_2:TRP_9`

## consensus.sh
Make a consensus of multiple executions of MetaScreener.

* -o → Option [ BD | VS | LS ]. 
* -f → String with folder list or folder prefix (only LS). 
* -r → Receptor (necesary for VS and BD). 
* -c → Cutoff (only LS [0-1]). 
*-out → Folder output Don't use the name with "_". Necessary for VS and BD. 
* -cl → String with options to launch in the cluster. For example: "-p standard --time 5:00:00 ..." 
* -h → Print help 

For example:

`./MetaScreener/extra_metascreener/results/consensus.sh -o BD -f BD_*_1le0_GLA_ -r queries/test/GLA.pdb -out BD`

# extra_metascreener/utils

## distance_ligand_point-py

Calculate the distance between a ligand and a point.

Positional arguments:

* Ligand in pdb, pdbqt or mol2 format.
* Point separated by commas.

For example: 
`singularity exec --bind $PWD singularity/metascreener.simg python MetaScreener/extra_metascreener/utils/distance_ligand_point.py queries/test/GLA.mol2 2,3,1`
