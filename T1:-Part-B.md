### Section 2.1 - Transforming subject data into the MNI space
**Usage Context:** At this stage of the pipeline, the option 'useExistingMats' is provided to the user to use existing materials from processing results in **T1: Part A** to save time in case the pipeline was halted after any previous processing was performed. After checking for existing materials, a linear rigid body registration of T1 data to the MNI (Montreal Neurological Institute) space using FLIRT (FMRIB's Linear Image Registration Tool) is performed. The 'convert_xfm' utility provided with FLIRT is utilized to convert between various transformation file formats. In addition, FNIRT (FMRIB's Non-linear Image Registration Tool) is utilized to register data to a standard space in a non-linear fashion. Several files are generated at this stage of the pipeline with each file representing a variety of transformations and registrations that may be useful in different data analysis contexts.

**Background Information:** In neuroimaging, a *registration* ensures that the location of individual voxels corresponds with actual anatomical locations in the brain. To ensure that anatomical locations are pinpointed, atlas regions of interest (ROIs) such as the standard MNI space are used as anatomical references to transform structural T1 images into a standard space. In this case, an affine registration and transformation is performed, as opposed to a rigid body transformation. Rigid body transformations utilize 6 degrees of freedom and are typically used for within-subjects transformations. Affine transformations utilize 12 degrees of freedom and are typically used for eddy current correction and initializing non-linear registrations.

**Pipeline Script:** ../src/scripts/t1_prepare_B.sh

**File Outputs:** T1_mask_CSFvent.nii.gz | (T1_parc_{parcellation_name} * N) for N # of parcellations

**Additional Information:** 

* Jenkinson, M. and Smith, S., Non-linear registration aka Spatial normalisation, FMRIB Centre, 2007

* Jenkinson, Mark and Bannister, Peter and Brady, Michael and Smith, Stephen, Improved Optimization for  the  Robust  and  Accurate  Linear  Registration  and  Motion  Correction  of  Brain  Images,  NeuroImage, 2002

* Smith, S. and Jenkinson, M., A global optimisation method for robust affine registration of brain images, Medical Image Analysis, 2000

---

### Section 2.2 - Performing fast tissue-type segmentation
**Usage Context:** The pipeline utilizes FAST (FMRIB's Automated Segmentation Tool) to separate brain tissue into grey matter (GM), white matter (WM), and cerebrospinal fluid (CSF). This tool also corrects for radio-frequency inhomogeneities that occur during magnetic resonance imaging. Some of these inhomogeneities were also removed in **Section 1.3**. The '-H' flag is utilized to control the amount of spatial smoothing performed during segmentation.

**Background Information:** In neuroscience, the study of neural tissue reveals three broad tissue-based classifications: white matter (WM), grey matter (GM), and cerebrospinal fluid (CSF). The distinction between these three tissue types lies in a delineation of their biomolecular components. WM contains a higher concentration of lipids (fat molecules) due to its higher prevalence of myelinated axons. GM, on the other hand, refers to relatively non-myelinated neuronal tissue. Lastly, CSF protects the brain from volatile head motion while supporting additional homeostatic processes such as the storage and delivery of nutritional biomaterials and the clearing of cellular waste. Since three tissue types make up the three most basic types of tissue classification in the brain, abnormalities in the relative distributions of these tissue types in the brain serves as a valuable metric for describing various brain-related diseases and disorders. Thus, it is paramount during neuroimaging to be able to identify these tissue types.

**Pipeline Script:** ../src/scripts/t1_prepare_B.sh

**File Outputs:** T1_brain_mixeltype.nii.gz | T1_brain_pve_0.nii.gz | T1_brain_pve_1.nii.gz | T1_brain_pve_2.nii.gz | T1_brain_pveseg.nii.gz

**Additional Information:**

* Zhang, Y. and Brady, M. and Smith, S., Segmentation of Brain MR Images Through a Hidden Markov Random Field Model and the Expectation-Maximization Algorithm, IEEE Trans Med Imaging, 2001

---

### Section 2.3 - Generating CSF masks

**Usage Context:** The pipeline uses 'fslmaths' (part of FSL UTILS) to perform various basic mathematical operations on acquired data. This utility can be used, for example, to subtract qualities of two images from each other. In this case, the operations available through 'fslmaths' are utilized to generate a mask highlighting CSF data that can be overlayed on corresponding images.

**Background Information:** A reference is provided exemplifying the utilization of a CSF mask with neuroimaging data. Tissue masks are generally stored in integer format using 1's or 0's to represent the presence or absence, respectively, of a particular type of tissue at a particular location in a neuroimage. In this case, a tissue mask of CSF data is generated that can be overlayed on corresponding data to provide a visual representation of the relative distribution of CSF across the brain.

**Pipeline Script:** ../src/scripts/t1_prepare_B.sh

**File Outputs:** T1_CSF_mask.nii.gz | T1_CSF_mask_inv.nii.gz

**Additional Information:**

* Amann, M., Andelov ́a, M., Pfister, A., Mueller-Lenke, N., Traud, S., Reinhardt, J., Stippich, C. Subcortical brain segmentation of two  dimensional T1-weighted data sets with  FMRIB’s Integrated  Registration and Segmentation Tool (FIRST)., NeuroImage, 2015

---

### Section 2.4 - Generating subcortical masks

**Usage Context:** In this section, the operations available through 'fslmaths' are utilized to generate a mask highlighting subcortical structures that can be overlayed on corresponding images. The data from **Section 1.3** as well as data from the previous step which generated CSF masks is utilized with 'fslmaths' to construct the subcortical mask in this step.

**Background Information:** A reference is provided exemplifying the utilization of a subcortical mask with neuroimaging data. Tissue masks are generally stored in integer format using 1's or 0's to represent the presence or absence, respectively, of a particular type of tissue at a particular location in a neuroimage. In this case, a tissue mask of subcortical data is generated that can be overlayed on corresponding data to provide a visual representation of the relative distribution of subcortical structures across the brain.

**Pipeline Script:** ../src/scripts/t1_prepare_B.sh

**File Outputs:** T1_subcort_mask.nii.gz | T1_subcort_mask_inv.nii.gz | T1_subcort_seg.nii.gz

**Additional Information:**

* Amann, M., Andelov ́a, M., Pfister, A., Mueller-Lenke, N., Traud, S., Reinhardt, J., Stippich, C. Subcortical brain segmentation of two  dimensional T1-weighted data sets with  FMRIB’s Integrated  Registration and Segmentation Tool (FIRST)., NeuroImage, 2015

---

### Section 2.5 - Adding the subcortical segmentation into the tissue segmentation

**Usage Context:** In this section, the operations available through 'fslmaths' are utilized to add the subcortical mask from the previous step into the segmented brain tissue data.

**Background Information:** A reference is provided exemplifying the utilization of a subcortical mask with neuroimaging data. The operations performed in this section allows for a visualization of subcortical structures against other tissue data by overlaying the mask generated from **Section 2.4** on top of corresponding subcortical imaging data.

**Pipeline Script:** ../src/scripts/t1_prepare_B.sh

**File Outputs:** T1_brain_seg_best.nii.gz | T1_subcort_seg_add.nii.gz

**Additional Information:**

* Amann, M., Andelov ́a, M., Pfister, A., Mueller-Lenke, N., Traud, S., Reinhardt, J., Stippich, C. Subcortical brain segmentation of two  dimensional T1-weighted data sets with  FMRIB’s Integrated  Registration and Segmentation Tool (FIRST)., NeuroImage, 2015

---

### Section 2.6 - Separating tissue types via erosions

**Usage Context:** The pipeline uses 'fslmaths' (part of FSL UTILS) to perform various operations on the data. In this section, the '-ero' flag available through 'fslmaths' is utilized to erode tissue data into finer segmentations. In the case of WM, the operations available through 'fslmaths' are utilized to perform cycles of WM erosion to progressively remove any WM data (as opposed to a single application of erosion with GM and CSF).

**Background Information:** Although tissue-type segmentation was already performed in **Section 2.2**, further segmentation is performed using an erosion algorithm available through 'fslmaths'. The purpose of erosion is to further refine any resulting tissue segmentations. In this case, erosion is utilized with WM, GM, and CSF data to generate more refined masks that can be used to precisely visualize brain structures. A reference is provided exemplifying WM erosions with neuroimaging data. Each series of WM erosions progressively removes WM data. Multiple erosions are performed to ensure no remaining WM data exists in the image after processing.

**Pipeline Script:** ../src/scripts/t1\_prepare\_B.sh

**File Outputs:** T1_CSFvent_mask_eroded.nii.gz | T1_WM_mask_eroded.nii.gz | T1_WM_mask.nii.gz | T1_GM_mask_eroded.nii.gz | T1_GM_mask.nii.gz | T1_CSF_mask_eroded.nii.gz | T1_CSF_mask.nii.gz

**Additional Information:**

* Power,  J.  D.,  Plitt,  M.,  Laumann,  T.  O.,  Martin,  A. Sources  and  implications  of  whole-brain  fMRI signals in humans., NeuroImage, 2017

---

### Section 2.7 - Generating a WM-CSF sandwich to filter the GM mask

**Usage Context:** The pipeline uses 'fslmaths' (part of FSL UTILS) to perform various operations on the data. In this case, the operations available through 'fslmaths' are utilized to perform multiple operations. First the existing white matter is dilated using the '-dilD' flag. The CSF mask is also dilated using this approach. Next, the two dilated masks are added together, and a threshold is applied to the resulting image using the '-thr' flag to isolate the WM-CSF interface. This image is then multiplied by the native space ventricle mask using the '-mul' flag. Another FSL tool called 'cluster' is then used to identify the largest contiguous cluster of WM-CSF mask data, and a threshold is applied before saving the resulting cluster as a separate mask. Afterwards, another 'fslmaths' flag, '-binv', is used to binarize and invert the previously acquired single cluster mask. Finally, the inverted single cluster is multiplied with the GM mask using the '-mul' flag to effectively filter the GM mask with the obtained CSF-WM sandwich.

**Background Information:** While generating the WM-CSF sandwich, a technique known as cluster-wise inferencing is used via the FSL tool 'cluster'. This is a statistically-based method of feature extraction which may be contrasted with similar techniques such as voxel-wise inferencing. The purpose of generating the WM-CSF sandwich mask is to ensure that no remaining GM remains in the acquired GM mask. The WM-CSF sandwich mask is filtered with the GM mask to remove any aspects of the GM mask that may erroneously contain WM or CSF data. A reference is provided exemplifying the utilization of masks with neuroimaging data.

**Pipeline Script:** ../src/scripts/t1_prepare_B.sh

**File Outputs:** T1_GM_mask.nii.gz | T1_WM_CSF_sandwich.nii.gz | WM_CSF_sandwich_clusters.txt | T1_CSF_mask_dil.nii.gz | T1_WM_mask_dil.nii.gz

**Additional Information:**

* Amann, M., Andelov ́a, M., Pfister, A., Mueller-Lenke, N., Traud, S., Reinhardt, J., Stippich, C. Subcortical brain segmentation of two  dimensional T1-weighted data sets with  FMRIB’s Integrated  Registration and Segmentation Tool (FIRST)., NeuroImage, 2015

* Eklund, A., Nichols, T. E., Knutsson, H. Cluster failure:  Why fMRI inferences for spatial extent have inflated false-positive rates. Proceedings of the national academy of sciences, 2016

---

### Section 2.8 - Intersecting parcellations with GM

**Usage Context:** The pipeline allows for multiple parcellations to be specified as inputs at the beginning of data processing. All specified parcellations are intersected in this step with an existing GM mask from a previous portion of the pipeline. As in previous steps, 'fslmaths' is utilized to perform the operations necessary for this step. First the parcellation of interest is dilated using the '-dilD' flag with 'fslmaths'. Next, the dilated parcellation is multiplied with the GM mask using the '-mul' flag. These two steps, dilation and multiplication, are repeated a number of times specified by the user, until the GM mask is intersected as needed.

**Background Information:** In neuroscience, a brain *parcellation* corresponds to any segregation of brain features whether it be by mapping a series of anatomical features or by mapping a series of interrelated yet distinct networks of anatomical pathways and/or pathways for information-flow. The concept of parcellations is an emerging field in neuroscience revolving around the idea that no single universal brain map can accurately encapsulate the multitude of various brain processes, therefore, parcellations are useful to accentuate different types of organizational properties of the brain for distinct types of analyses. The IUSM Connectivity Pipeline allows the user to specify their own desired brain parcellations to be utilized for analysis. In this section, each parcellation chosen by the user comes into play by intersecting the parcellation with acquired GM data. Parcellations themselves can provide great insight into connectivity-based properties of the brain, and an intersection of GM with parcellations (isolating portions of the parcellation corresponding specifically to GM) provides further insight.

**Pipeline Script:** ../src/scripts/t1_prepare_B.sh

**File Outputs:** (T1_GM_parc_{parcellation_name} * N) for N # of parcellations | (T1_GM_parc_{parcellation_name}_dil * N) for N # of parcellations

**Additional Information:** 

* Caspers,  S.,  Eickhoff,  S.  B.,  Zilles,  K.,  Amunts,  K. Microstructural  grey  matter  parcellation  and  its relevance for connectome analyses. Neuroimage, 2013

* Eickhoff, S. B., Yeo, B. T., Genon, S. Imaging-based parcellations of the human brain. Nature Reviews, Neuroscience, 2018

* Thirion,  B.,  Varoquaux,  G.,  Dohmatob,  E.,  Poline,  J.  B. Which  fMRI  clustering  gives  good  brain parcellations? Frontiers in neuroscience, 2014

---

### Section 2.9 - Cleaning up the cortical parcellation

**Usage Context:** The operations available through \texttt{fslmaths} are utilized along with tools provided with FSL FIRST to generate a clean cortical parcellation image by removing subcortical and cerebellar GM data. First, the existing subcortical mask is dilated using the \texttt{-dilD} flag. Next, the \texttt{-mas} flag is used to mask the dilated subcortical mask with the existing GM mask. Finally, the resulting data is binarized and inverted using the \texttt{-binv} flag. These three initial steps effectively generate an inverse subcortical mask to be used for isolating the cortical portion of a parcellation. After these steps are performed, the subcortical inverse is applied to cortical parcellations using the \texttt{-mas} flag. Next, the \texttt{first\_flirt} tool (part of FSL's model-based segmentation/registration tool) is used to find the affine transformation to the standard space for the cortical parcellations with the subcortical inverse applied. After using \texttt{first\_flirt}, the tool \texttt{run\_first} is utilized to extract a single structure (the cerebellum) from the data. The tool \texttt{first\_boundary\_corr} is then used to clean up the edges of the cerebellar mask. The tools \texttt{run\_first} and \texttt{first\_boundary\_corr} are run twice in total: once for each side (left or right) of the cerebellum. Finally, \texttt{fslmaths} is utilized once more to fill holes (\texttt{-fillh}), invert the cerebellar mask (\texttt{-binv}), and remove any parcellation contamination (\texttt{-mas}). Lastly, any unnecessary intermediate files are removed using the BASh \texttt{rm} command.

**Background Information:** An overview of the concepts behind \textit{parcellations} is provided in the previous section, \textbf{Section 2.8}. This section takes already existing cortical parcellations and performs operations on the data to remove any unwanted data and unnecessary features. Specifically, this section removes GM data pertaining to subcortical and cerebellar structures to generate a clean parcellation containing only cortical data.

**Pipeline Script:** \color{green}{../src/scripts/t1\_prepare\_B.sh}\color{black}

**File Outputs:** \color{darkgray}{Cerebellum\_Inv.nii.gz | Cerebellum\_bin.nii.gz | T1\_subcort\_mask\_dil\_inv.nii.gz \newline | T1\_subcort\_mask\_dil.nii.gz | (T1\_GM\_parc\_\{parcellation\_name\} * N) for N \# of parcellations}\color{black}

**Additional Information:**

*  Eickhoff, S. B., Yeo, B. T., Genon, S. Imaging-based parcellations of the human brain. Nature Reviews, Neuroscience, 2018

* Patenaude, B. Bayesian  statistical  models  of  shape  and  appearance  for  subcortical  brain segmentation, Doctoral dissertation, University of Oxford, 2007

* Patenaude, B. and Smith, S. M. and Kennedy, D. N. and Jenkinson, M., A Bayesian model of  shape and appearance for subcortical brain segmentation, NeuroImage, 2011

---

### Section 2.10 - Adding the subcortical parcellation to the cortical parcellation

**Usage Context:** This final processing step of \textbf{Section 2, T1 Analysis: Part B} is relatively simple compared to previous processing steps. First, the data for subcortical and cortical parcellations is read using the FreeSurfer function \texttt{MRIread()}. Then simple data operations (no \texttt{fslmaths} is required) are used to add the subcortical parcellation to the cortical parcellation. Finally, the FreeSurfer function \texttt{MRIwrite()} is used to write the data.

**Background Information:** An overview of the concepts behind \textit{parcellations} is provided in \textbf{Section 2.8}. Since a clean cortical parcellation and a clean subcortical parcellation were developed in previous portions of the pipeline, a full-brain parcellation is acquired in this section by simply adding the two parcellations together.

**Pipeline Script:** \color{green}{../src/scripts/t1\_prepare\_B.sh}\color{black}

**File Outputs:** \color{darkgray}{(T1\_GM\_parc\_\{parcellation\_name\} * N) for N \# of parcellations}\color{black}

**Additional Information:**

*  Eickhoff, S. B., Yeo, B. T., Genon, S. Imaging-based parcellations of the human brain. Nature Reviews, Neuroscience, 2018