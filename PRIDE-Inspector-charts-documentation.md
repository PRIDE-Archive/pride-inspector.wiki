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

## Number of Missed Tryptic Cleavages

This is a histogram representing the percentage of peptides in the experiment with a different number of missed tryptic cleavages in peptides. This graph is only applicable to experiments where trypsin is used. Two assumptions were made for these calculations: first, the enzyme used in the experiment is trypsin; second, the cleavage rule used by the enzyme is “C-terminal side of K or R except if P is C-term to K or R”. This chart can be used to compare several experiments where the same number of missed cleavages has been used as a parameter for the search, and the same experimental conditions used. Then a dramatic change in the shape of the chart could mean a change in the efficiency of the trypsin used (though many other factors can also be the reason for it, such as a change in the parameters of the search engine, database size and other experimental causes). 

In a more practical way, this chart has two immediate applications: first, checking that the search engine is working correctly and the number of missed cleavages found in the identified peptides matches with the "missed cleavages" parameter used in the search engine. Second, by knowing the distribution of this chart, the researcher can adjust the number of missed cleavages used in future searches: e.g. maybe the use of 4 missed cleavages instead of 1 is producing only a 0.1% increase in peptide identifications with searches that are 10 times longer.

![Miss-cleavages](https://raw.githubusercontent.com/PRIDE-Toolsuite/pride-toolsuite.github.io/master/pride-inspector/javaDoc/docs/misscl.png)

Figure 3 shows an example where only about 72% of the target peptides do not have a missed cleavage. However, it is interesting to see that most of the decoy identifications contain missed cleavages.

## Average MS/MS spectrum

This graph is obtained adding all the MS/MS spectra in a given experiment. The result is an averaged spectrum. The highest peaks will reflect abundant and intense peaks in the overall set of MS/MS spectra. Most intense and ubiquitous peaks (both conditions needed) will be displayed here: contaminants, reagents used in the experiment, frequent fragmentations from highly common peptides. The next chart (Figure 4) shows an example of a public experiment in PRIDE, using iTRAQ reagents for quantification. The zoom has been used to show in detail the highlighted information.

![Spectrum average](https://raw.githubusercontent.com/PRIDE-Toolsuite/pride-toolsuite.github.io/master/pride-inspector/javaDoc/docs/spectrum-average.png) 

