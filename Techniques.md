# Virtual screening
Virtual screening or VS consists of filtering large molecular databases looking for drug candidate compounds based on docking programs, similarity, ...

Some examples of use with MetaScreener with different software:

## Virtual Screening with AD
> ./ms.sh -t targets/test/1le0.pdbqt -q queries/test/ -o VS -s AD -j 1 -hi y -x -4.054 -y 8.999 -z -2.299

## Virtual Screening with LF\*
> ./sm.sh -t targets/test/1le0.mol2 -q queries/test/ -o VS -s LF -j 1 -hi y -x -3 -y 10 -z 1

## Virtual Screening with LS\*
> ./sm.sh -t targets/test/pharm_ligandbased1_jak1.pml -s LS -q queries/test/minilib_vp.ldb/  -o VSB -j 1

## Virtual Screening with DC\*
> ./ms.sh -t DB_514_mol_v2_all_name.csv  -s DC -q targets/test/dragon/ -o VS -j 10


# Blind docking
Blind Docking, or BD, consists of dockings across the protein surface, after which the results are clustered and sorted into pymol plots and sessions.

## Blind docking with AD
> ./sm.sh -t targets/test/1le0.pdbqt -q queries/test/GLA.pdbqt -o BD -s AD -j 5 -hi y
## Blind docking with LF\*
> ./sm.sh -t targets/test/1le0.mol2 -q queries/test/GLA.mol2 -o BD -s LF -j 5 -hi y

* Commercial software needs a license to use.