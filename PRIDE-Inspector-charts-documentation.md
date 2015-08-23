# PRIDE chart Documentation 

PRIDE Inspector Toolsuite ‘Quality Chart’ is a library to provide quality charts for quality assessment of MS/MS proteomics experiments ranging from spectrum and peptide/protein identifications to quantitation results. It provides at present nine charts: Delta m/z, Number of peptides identified per protein, Number of missed tryptic cleavages, Average MS/MS Spectrum, Precursor ion charge distribution, Precursor ion masses distribution, Number of peaks per spectrum, Peak intensity distribution and Quantitation variables distribution per peptides. For all the charts five different categories are used: unidentified spectra, identified spectra, target identifications, decoy identifications, all spectra.

## Delta m/z

This chart represents the distribution of the relative frequency of experimental precursor ion mass (m/z) - theoretical precursor ion mass (m/z). Mass deltas close to zero reflect more accurate identifications and also that the reporting of the amino acid modifications and charges have been done accurately. This plot can highlight systematic bias if not centered on zero. Other distributions can reflect modifications not being reported properly. Also it is easy to see the different between the target and the decoys identifications.

![Delta Mass Chart](https://raw.githubusercontent.com/PRIDE-Toolsuite/pride-toolsuite.github.io/master/pride-inspector/javaDoc/docs/delta.png)

In Figure 1, we can clearly see that the distribution for this experiment is centred close to zero with for target identifications, but for decoy identifications peaks at 0.5 and around 0.7 m/z units show that are wrong identifications. Peptide sequences, charges and modifications, have been accurately reported and the instrument calibration was fine.

## Distribution of Peptides per Proteins

This is a bar chart displaying the percentage of protein identifications in the whole experiment according to the total number of peptides used to report the identification. Proteins supported by more peptide identifications can constitute more confident results.

**Note**: To investigate further, in the Protein view, one can sort the proteins by number of peptide identifications.

![Peptides Per Proteins](https://raw.githubusercontent.com/PRIDE-Toolsuite/pride-toolsuite.github.io/master/pride-inspector/javaDoc/docs/peptidesproteins.png)

In the experiment represented in Figure 2, 60% of the proteins were identified through one PSM only. The rest of the protein identifications, especially the ones with higher peptide numbers can be considered more reliable identifications.

