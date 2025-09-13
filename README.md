This project was developed as a final project for class Introduction of Machine Learning taken by Professor Xu Yuan At University of Delaware.
Question was to use the data given above and segment the images into different aspects according to the requirement.

This assignment is to develop a deep learning-based model for benthic habitat segmentation 
and classification, through WorldView-3 imagery at Guam (13.4°N, 144.8°E). Specifically, 
we focus on two regions, descripted as below.

 


 Region 1 (Agana Bay): Shallow coastal waters (1-5m depth) with mixed seagrass beds
 and patchy coral formations. Key factors: urban runoff, moderate turbidity.
 • Region 3 (Manell-Geus): Barrier reef system (5-25m depth) with depth-dependent
 habitat zonation. Key factors: wave energy, substrate type.
 We target at seven classes: 1) Class 0: Background, 2) Class 1: Seagrass, 3) Class 2:
 Coral, 4) Class 3: Macroalgae, 5) Class 4: Sand, 6) Class 5: Land, 7) Class 6: Ocean.

The target were seven classes: 1) Class 0: Background, 2) Class 1: Seagrass, 3) Class 2:
 Coral, 4) Class 3: Macroalgae, 5) Class 4: Sand, 6) Class 5: Land, 7) Class 6: Ocean

Dataset Overview
 Key Specifications
 • 9 images: Agana Bay (6), Manell-Geus (3)
 • 8 spectral bands: Coastal, Blue, Green, Yellow, Red, Red Edge, NIR1, and NIR2
 • 7 classes: Background, Seagrass, Coral, Macroalgae, Sand, Land, Ocean
 Figure 1 presents one example for the imagery data, where the left one is the original
 satellite image and the right one is the corresponding annotation.
 Dataset Class Distribution
 The following percentages represent the relative frequency of each habitat class across the
 entire labeled dataset, highlighting significant class imbalance:
 • Class 0- Background: 3.50% (sparse non-habitat areas)
 • Class 1- Seagrass: 3.06% (critical but rare habitat)
 • Class 2- Coral: 7.65% (ecologically vital communities)
 • Class 3- Macroalgae: 11.91% (common reef component)
 • Class 4- Sand: 8.60% (prevalent seafloor substrate)
 • Class 5- Land: 37.89% (dominant miscellaneous class, includes Land etc.)
 • Class 6- Ocean: 27.41% (open water regions)
 Note: The percentages indicate the distribution by pixels across all training mask



Dataset Organization
 The provided dataset contains the following structure:
 • raw labeled data/ (Training/Validation)– images/: 9 GeoTIFF files (8-band multispectral)– annotations/: 9 GeoTIFF files (1-band, 7-class labels)– colored/: Standard RGB visualizations of the dataset
 • test data/ (Evaluation)– 1/ (Agana test set)
 ∗ images/: 15 unlabeled GeoTIFFs (8-band multispectral)
 ∗ annotations/: Hidden ground truth PNGs (use these to compare your results)
 ∗ colored/: Reference visualizations for the images
– 3/ (Manell test set)
 ∗ images/: 6 unlabeled GeoTIFFs
 ∗ annotations/: Hidden ground truth PNGs
 ∗ colored/: Reference visualizations for the images
 Key Features:
 • File correspondence: WV3
 001.tif ↔ WV3
 001.tif
 • colored/ uses standardized color mapping




Note: No Pre-trained Models were Added in the github repository.