1. **Key Features**:

   1.1.	Rapid loading of Peaks files: mzML, mgf, pkl, ms2, dta, apl, mzData, mzXML

   1.2.	Rapid loading of identification and quantitation files: PRIDE XML, mzIdentML, mzTab

   1.3.	Search, access and download PRIDE Archive ‘complete’ public experiments through web-services, with search capabilities for modifications, species, disease, tissue, etc

   1.4.	Distinct views on mass spectra, chromatograms, proteins, peptide-spectrum-matches, peptides, protein-groups, quantification and experiment details: Visualize all spectra and chromatograms with their fragment annotations; Automatic annotation of Fragment Ion information; Visualization of Quantitation Results by supporting study variables and abundances for Quantitation Experiments at protein and peptide levels 
	
   1.5 Download additional protein details, such as the protein name and the most up-to-date protein sequence (for the following protein sequence databases: UniProt, UniParc, Ensembl).
9.	
Visualize original information from search engines, scores, p-values, thresholds and annotations 
10.	Visualization of protein group information in tree tables from original files and also visualization of Protein Inference information using graph representation
11.	Protein inference algorithm to those experiments without protein group information
12.	A decoy identification filter is available for both the protein and peptide tabs and also filtering by PSM scores is supported
13.	Display short summary of key measurements on experiment quality like delta masses, protein modification annotations
14.	Ability to perform an initial data quality assessment using a statistical view with different charts for four different categories: all spectra, identified spectra, decoy identifications and target identifications
15.	User-friendly download facility for private PRIDE experiments (suitable for journal reviewers and editors)
16.	Metadata about the peptide/protein identification protocols: software properties, parameters, databases, files used, etc 
17.	Rich documentation on usage and features
B. Spectrum and Chromatogram Related Features
1.	Automatic annotation for spectra using MS/MS fragment ions (if ion assignments are not included)
2.	Support for various ion types, including co-eluting and immonium ions and amino acid annotation for different fragment ion series within a spectrum
3.	Filtering based on types of fragment ions and amino acid annotations
4.	Ability to show/hide mass differences for amino acid annotations
5.	Configurable fragment ion mass error tolerance for performing the amino acid annotations
6.	Visualization of Mass Table to see the differences between assigned ions and spectrum peaks
7.	Visualization of the delta mass at Fragment Ion level
8.	Save a spectrum or chromatogram as an image. Supported formats include SVG, PNG, JPEG, GIF and PDF file. 
9.	Highlight peaks with m/z and intensity values in a spectrum.
10.	Export spectra data to mgf
11.	Show mass differences for selected peaks and annotated fragment ions, showing the sequence of the assigned peptide
12.	Automatic suggestion on possible amino acids and charges based on mass differences of the selected peaks
13.	Highlight peak with its m/z and intensity value
14.	Show categorized metadata for each spectrum or chromatogram and annotated precursor ions
15.	Batch loading for experiments containing large number of spectra
16.	Easy adjustment on the display size of spectra and chromatogram
17.	Show MS level and precursor details for each spectrum
C. Protein and Peptide Related Features
1.	Show all protein identifications, together with the peptide-spectrum-matches and the spectra used for identification
2.	Show general details about protein identifications (such as search engine, search database, search parameters, number of PSMs, number of unique peptides) from original data
3.	Automatic correction of poorly formatted protein accessions by using web services to retrieve protein names, protein status and protein sequences from different protein databases (for UniProt, UniParc, Ensembl)
4.	Show Protein sequence information for those files that contains sequences such as mzIdentML and mzTab
5.	Calculate the theoretical pI for both protein and peptide identifications
6.	Sow the protein group for those files that contains Protein Group information
7.	Calculate delta m/z for each peptide (difference between the theoretical and the experimental m/z). Highlighting is also done according to the chosen threshold (4 Da)
8.	Show for each peptide the list of PSM with the corresponding information of protein modifications, scores, etc 
9.	Hyperlink all valid protein accessions and protein modifications accessions.
10.	Possibility to filter by PSM ranks 
D. Protein Inference Visualization 
1.	Display Protein group information and the relation between protein-peptides-PSMs
2.	Select different topologies to visualize the protein group information
3.	Collapse and un-collapse peptide and PSMs information
4.	Highlight the differences between peptides and PSMs 
5.	Filter the data by PSMs scores
6.	Compute the number of shared peptides and PSMs by protein 
7.	Highlight the overlapping peptides and the protein groups
E. Decoy Filter Features
1.	Set a decoy filter based on position of the decoy filter string for each protein identification
2.	Show only decoy protein and peptide identifications
3.	Show only non-decoy protein and peptide identifications
4.	Undo decoy filter
5.	Set PSM filter
F. Experiment Detail Related Features
1.	Display experiment details, including sample, protocol and instrument configurations. The overview tab is split in three different views: ‘Experiment General’, ‘Sample and Protocol’, and ‘Instrument and Processing’
2.	Information about the peptide/protein identification protocols: databases, software, search parameters, etc
3.	Possibility to export the peptide/protein identifications to mzTab files
H. Quantification Related Features
1.	Show the quantification method that has been used and the current study variables and abundances for each variable
2.	Show a summary of sample study variables and the abundances details for each quantification reagent
3.	Show quantification ratios for both proteins and peptides based on a selected for all the study variables or for abundances depending of the selection of (abundances or study variables)
4.	Possibility to multi-select peptide isoforms for the same Protein 
5.	Display bar charts based on quantification ratios
6.	Map filtered proteins identifications to the Ensembl web Karyotype Viewer
7.	Save/Print the protein quantification data to a file
I. Summary Chart Related Features
1.	‘Delta m/z’ distribution for all peptides, including all spectra, identified, non-identified, target and decoy identifications
2.	Histogram on number of peptides per protein identification (percentage of controversial identifications)
3.	Histogram on the distribution of missed tryptic cleavages for all peptides including all spectra, identified, non-identified, target and decoy identifications
4.	Average MS/MS spectrum (for all spectra, or filtering between identified and unidentified spectra)
5.	Histogram on the distribution of precursor ion charge for identified spectra including all spectra, identified, non-identified, target and decoy identifications 
6.	Precursor ion masses distribution for all spectra including all spectra, identified, non-identified, target and decoy identifications. It is also possible to visualize a human, mouse and PRIDE reference curves
7.	Histogram on number of peaks per spectrum including all spectra, identified, non-identified, target and decoy identifications 
8.	Histogram on peak intensity for all spectra (for all, or filtering between identified and unidentified spectra) including all spectra, identified, non-identified, target and decoy identifications
9.	Histogram on number of peaks per spectrum including all spectra, identified, non-identified, target and decoy identifications
10.	Distribution of Peptide per Ratio showing all the quantitation study variables and abundances
11.	Save/Print all charts as images
12.	Zoom in/out ability for all the charts
13.	Easy navigation between charts
J. Other Features
1.	Multiple table row selection for export
2.	Sorting for all table columns
3.	Show/hide table columns
4.	Search content within a table
5.	Show/hide the side panel
6.	Open compressed (gzipped) PRIDE XML and mzML files
