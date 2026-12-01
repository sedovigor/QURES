# QURES, a dataset of the properties of pharmacologically active molecules calculated at different levels of quantum chemical theory
The dataset can be downloaded at https://doi.org/10.57760/sciencedb.30005. Archives must be unpacked with 7z:
```bash
7z x QURES1-main.7z # geometries, xtb output, ORCA property reports
7z x QURES2-full_outfiles.7z # full ORCA output files
7z x QURES3-wfns.7z # wavefunctions, electron densities, and xtb electrostatic potentials
7z x QURES4-other.7z # all other files produced during ORCA calculations
7z x crest.7z # CREST output files
```
The molecular properties calculated by quantum chemical methods are compiled in the `props.csv` file. The properties of the conformer-rotamer
ensembles produced by CREST are provided in the `ensemble_props.csv` file. The correspondence between the initial structures of pharmaceuticals
and the processed standardized molecules (including those filtered out or failed in the calculations) is provided in the `drugs.csv` file.
An explanation of the data fields in the .csv files is given in the `annotation.pdf` file.<p>
To extract calculation data for individual molecules from large archives, use the following command: 
```bash
7z x archive.7z subset/InChIKey -o/destination_directory
```
For example:
```bash
7z x QURES3-wfns.7z part2_geom_conf/BKJIXTWSNXCKJH-UHFFFAOYSA-N -o./
```
The input files for the conformer-rotamer ensemble and quantum chemical calculations are provided in the `input.zip` archive. `crest.sh`
script is used to produce ensembles from `mol.sdf` files in all subdirectories. Then `dft.sh` can be used together with `r2scan.inp` and
`d4tzvp.inp` to perform quantum chemical calculations using `mol.xyz` files in all subdirectories as input.
