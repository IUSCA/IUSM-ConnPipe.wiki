## 3.1 Performing DICOM to NIfTI file format conversion}
**Usage Context:** 'dcm2niix()' is a tool written in C that will convert DICOM files to the NIfTI format. The tool is included as a part of MRIcroGL, a program provided by the NeuroImaging Tools and Resources Collaboratory (NITRC). The IUSM Connectivity Pipeline utilizes this tool at various stages whenever DICOM-to-NIfTI conversion is required.

**Background Information:** DICOM stands for Digital Imaging and Communications in Medicine. This file format is used for storing data pertaining to medical images. It contains an in-built network communications protocol that allows scanners and other medical hardware to transmit data safely and efficiently. The acronym NIfTI stands for Neuroimaging Informatics Technology Initiative. This file format is simple compared to the DICOM format, however, it contains more unambiguous information regarding spatial orientation and is a more easily integrated format for performing complex data operations.

**Pipeline Script:** ../src/scripts/fMRI_A.sh

**File Outputs:** 0_epi.nii.gz | 0_epi.json

**Additional Information:**

* Li, X., Morgan, P. S., Ashburner, J., Smith, J., & Rorden, C. (2016). The first step for neuroimaging data analysis: DICOM to NIfTI conversion. Journal of neuroscience methods, 264, 47-56.

---

## 3.2 Read information from DICOM headers
**Usage Context:** The pipeline searches for DICOM files to extract header information. If none are found, the pipeline searches for JSON files that may have been generated in a previous DICOM-to-NIfTI conversion. The following parameters are identified in either the DICOM or the JSON file: repetition time, echo time, flip angle, effective echo spacing, bandwidth per pixel, and slicing time. If extracting information from DICOM files, two tools, 'dicom_hinfo' and 'dicom_hdr', which are part of the software suite AFNI (Analysis of Functional Neuro Images), are utilized.

**Background Information:** In addition to imaging data and communication protocols, the DICOM file format also contains *header* information. Information within the DICOM header is organized as a standardized set of tags. The header stores important meta-information such as patient demographic information, acquisition parameters, and imaging format meta-data. The tool 'dcm2niix()' allows the user to save header information from the DICOM file in JSON (JavaScript Object Notation) format for easy accessibility. In this section of the pipeline, the pipeline reads DICOM file header information and extracts necessary information. If DICOM files cannot be found, any JSON outputs from 'dcm2niix()' available from a potential previous conversion are read to extract important header information necessary for further analysis. The following parameters are identified in either the DICOM or the JSON file: repetition time, echo time, flip angle, effective echo spacing, bandwidth per pixel, and slicing time. The *repetition time* is the time between a radio-frequency (RF) pulse and another pulse during the image acquisition procedure. The *echo time* is the time between an RF pulse and a detected echo (see **Section 3.3** for a description of *spin echo*). The *flip angle* is the angle for which net magnetization is rotated about compared to the main magnetic field after having applied a RF pulse. The *effective echo spacing* is the time between echoes adjusted for effects such as parallel imaging and phase oversampling. The *bandwidth per pixel* is the range of frequencies utilized during the imaging procedure divided by the total number of pixels. Finally, the *slicing time* is the time between each 2D slice used to construct a 3D image of the brain (see **Section 3.4** for information on slice timing correction).

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_ReadHeaders.sh

**File Outputs:** 0_param_dcm_hdr.mat | slicetimes_fract.txt

**Additional Information:**

* Elster, A. MRI Questions and Answers; MR imaging physics and technology. Retrieved from https://www.mriquestions.com/, electronically published in 2015

* Varma, D. R. (2012). Managing DICOM images: Tips and tricks for the radiologist. The Indian journal of radiology & imaging, 22(1), 4.

* Wang, J., Mao, W., Qiu, M., Smith, M. B., Constable, R. T. Factors  influencing  flip  angle  mapping in  MRI:  RF  pulse  shape,  slice-select  gradients,  off-resonance  excitation,  and  B0  inhomogeneities. Magnetic Resonance in Medicine:  An Official Journal of the International Society for Magnetic Resonance in Medicine, 2006

---

## 3.3 Performing spin echo unwarping
**Usage Context:** During this section, the pipeline corrects for susceptibility-induced distortions and magnetic field inhomogeneities using two tools available with FSL: 'topup' and 'fugue'. First, the pipeline imports AP and PA fieldmaps (see this section's Background Information for a description of AP and PA) and concatenates them into a single 4D image using the tool 'fslmerge'. Next, the tool 'topup' is applied on the resulting concatenated file in order to generate a spin echo field map. To generate the field map, two versions of the file 'acqparams.txt' (representing acquistion parameters) are required (one for each of AP and PA). These files are generated immediately before 'topup' is utilized. The '--datain' flag with 'topup' is used to specify the 'acqparams.txt' file necessary for field map generation. After generating the field map, 'applytopup' is utilized to perform spin echo field map correction and effectively unwarp susceptibility-induced distortions. Next, files are prepared for 'fugue' corrections. First, the AFNI tool 'dicom_hinfo' is utilized to extract the first and second echo times from DICOM image file of interest. The second echo time is subtracted from the first echo time to find the change in echo time: 'DeltaTE'. This parameter is used later alongside the FSL tool 'fsl_prepare_fieldmap' to prepare a phase map. Before doing so, however, additional parameters must be prepared: the magnitude of the spin echo field map (SEFM) acquired from 'topup', as well as gradient echo magnitudes and gradient echo phase differences. After these parameters are prepared, 'fsl_prepare_fieldmap' may be utilized, and subsequently, 'fugue' can be performed to effectively correct for magnetic field inhomogeneities with fMRI data.

**Background Information:** This same description also appears in the Background Information of **Section 4.2**. In the presence of a radio-frequency electromagnetic signal, hydrogen atoms in a subject's brain produce a spin magnetization effect. *Spin echo* is a phenomenon describing the reorientation of spin in-between pulses of electromagnetic radiation. This phenomenon also occurs during another phenomenon known as susceptibility-induced distortions. *Magnetic susceptibility* describes the susceptibility for a material to become magnetized in the presence of an applied magnetic field. The 'topup' tool provided by FSL can be used for estimating and correcting susceptibility-induced distortions. During echo-planar imaging, the subject's head contains a susceptibility distribution that will generate susceptibility-induced distortions during image processing. Oppositely phase-encoded electromagnetic signals may be utilized to suppress each other and leave behind a measurable field that exists only due to the inherent susceptibility of the subject. The oppositely phase-encoded signals used to uncover the susceptibility field can be labeled respectively, *AP* and *PA*. *Spin echo unwarping* describes the process of unwarping susceptibility-induced distortions that are a result of the spin echo effect during echo-planar imaging. In addition, this section of the pipeline performs corrections for *magnetic field inhomogeneities* (see **Section 1.3** for more information).

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_SpinEchoUnwarp.sh

**File Outputs:** 0_epi_unwarped.nii.gz | 0_param_dcm_hdr.mat

**Additional Information:**

* Andersson, Jesper L. R. and Skare, Stefan and Ashburner, John,How to correct susceptibility distortionsin spin-echo echo-planar images:  application to diffusion tensor imaging, NeuroImage, 2003

* Elster,   A.MRI   Questions   and   Answers;   MR   imaging   physics   and   technology.Retrieved  fromhttps://www.mriquestions.com/, electronically published in 2015

* Graham, M. S., Drobnjak, I., Jenkinson, M., & Zhang, H. (2017). Quantitative assessment of the susceptibility artefact and its interaction with motion in diffusion MRI. PloS one, 12(10).

*  Smith, S. M. and Jenkinson, M. and Woolrich, M. W. and Beckmann, C. F. and Behrens, T. E. and Johansen-Berg, H. and Bannister, P. R. and De Luca, M. and Drobnjak, I. and Flitney, D. E. and Niazy, R. K. and Saunders, J. and Vickers, J. and Zhang, Y. and De Stefano, N. and Brady, J. M. and Matthews, P. M.,Advances in functional and structural MR image analysis and implementation as FSL, NeuroImage, 2004

*  Wang, J., Mao, W., Qiu, M., Smith, M. B., Constable, R. T. Factors  influencing  flip  angle  mappingin  MRI:  RF  pulse  shape,  slice-select  gradients,  off-resonance  excitation,  and  B0  inhomogeneities. Magnetic Resonance in Medicine:  An Official Journal of the International Society for Magnetic Resonance inMedicine, 2006

---

## 3.4 Performing slice timing correction
**Usage Context:** This section of the pipeline utilizes the FSL tool 'slicetimer' to perform slice timing correction. Before doing so, the orientation of each slice must be aligned. The FSL tool 'fslreorient2std' aligns slices to standard space (MNI standard) orientation. The pipeline provides different options for slice timing correction specified by the user. The user may specify a custom interleave timing file, perform sequential slice timing acquisition or perform interleaved slice timing acquisition.

**Background Information:** Statistical analyses during fMRI are performed on a 3D brain image, but echo planar imaging only acquires 2D images at a time. Moreover, due to the time it takes to collect an image, each 2D slice is acquired at a different point in time. *Slice timing correction* describes the process of correcting for differences in slice times while constructing a 3D image of the brain from 2D slices. This is necessary because effective statistical analysis requires that each coordinate in 3D space corresponds to the same point in time.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_SliceTimingCorr.sh

**File Outputs:** 0_epi_unwarped.nii.gz | 1_epi.nii.gz

**Additional Information:**

* Sladky, R., Friston, K. J., Tröstl, J., Cunnington, R., Moser, E., & Windischberger, C. (2011). Slice-timing effects and their correction in functional MRI. Neuroimage, 58(2), 588-594.

---

## 3.5 Performing motion correction
**Usage Context:** The pipeline utilizes the tool 'mcflirt' to perform motion correction on fMRI data. First, the pipeline checks to see if outputs from slice timing correction exist. If slice timing correction outputs do not exist, the pipeline checks if unwarped data from **Section 3.3** exists. If unwarped data does not exist (i.e. if something went wrong during the unwarping procedure), the pipeline will use the original data that has not undergone unwarping. After identifying the available input file, the pipeline utilizes the FSL tool 'fslval' to extract the total number of volumes from the NIfTI header of the input file and outputs this number to the command line. Finally 'mcflirt' is performed on the input file to perform the necessary motion correction.

**Background Information:** During fMRI, motion of the subject's head will affect the statistical significance of regional activation, a crucial metric for fMRI analysis. Certain individuals will move more than others during the imaging process. It is essential during fMRI analysis to utilize robust algorithms that will allow for effective correction of motion artifacts. In this section, a motion-correcting algorithm within the FSL tool 'mcflirt' is applied to remove imaging artifacts related to head motion.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_MotionCorr.sh

**File Outputs:** 2_epi.nii.gz | 2_epi_mean_reg.nii.gz | motion.txt

**Additional Information:** See reference(s)

* Jenkinson, Mark and Bannister, Peter and Brady, Michael and Smith, Stephen, Improved Optimization for  the  Robust  and  Accurate  Linear  Registration  and  Motion  Correction  of  Brain  Images,  NeuroImage,2002

* Power, J. D., Schlaggar, B. L., & Petersen, S. E. (2015). Recent progress and outstanding issues in motion correction in resting state fMRI. Neuroimage, 105, 536-551.

---

## 3.6 Performing fMRI and T1 registration
**Usage Context:** In this section, the pipeline registers fMRI data to T1 data. Since fMRI data is 4-dimensional and T1 data is 3-dimensional, an average of the fMRI data across time must be performed. This averaging is accomplished using the 'fslmaths' flag '-Tmean'. After '-Tmean' is applied, the FSL tool 'bet' is utilized to extract a 3D brain image. Next, a mean volume mask is applied to the original image using the '-mas' flag as part of 'fslmaths'. After performing these steps, the final output is ready for rigid body registration to T1 using 'flirt'. The registration is performed, and an inverse of the transformation is generated using the 'convert_xfm' utility which is part of 'flirt'. Next, 'flirt' is utilized again with the '-applyxfm' flag to apply a transformation to the T1 WM mask. Afterwards, a 'flirt' registration of fMRI data to the T1 space is performed based on WM segmentation data. Finally, a series of conversions are performed on the data using 'convert_xfm' and the resulting output is saved.

**Background Information:** In neuroimaging, *registration* ensures that the location of individual voxels corresponds with actual anatomical locations in the brain. In this case, instead of registering to a standard space as was performed in **Section 2.1**, the fMRI data is transformed to the T1 structural space. A *transformation* involves utilizing mathematical operations to transform data into another desired format. Transformations can be linear or non-linear. For linear registrations, FSL provides the tool 'flirt'. For non-linear registrations, 'fnirt' may be utilized. In neuroimaging, two main types of transformations are worth distinguishing: rigid body transformations and affine transformations. Rigid body transformations utilize 6 degrees of freedom and are typically used for within-subjects transformations. Affine transformations utilize 12 degrees of freedom and are typically used for eddy current correction and initializing non-linear registrations. In this section, a rigid body registration is performed. In addition, another type of registration, a *boundary-based registration (BBR)*, is performed. In a BBR, registration is performed by maximizing the intensity gradient across tissue boundaries.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_RegT1.sh

**File Outputs:** 2_epi_meanvol.nii.gz | 3_epi.nii.gz | rT1_brain_dof6.nii.gz | rT1_WM_mask.nii.gz | rT1_brain_dof6bbr.nii.gz | T1_2_epi_bbr.mat | T1_2_epi_dof6_bbr.mat | epi_2_T1_bbr_dof6.mat

**Additional Information:**

* Jenkinson, M., Bannister, P., Brady, M., & Smith, S. (2002). Improved optimization for the robust and accurate linear registration and motion correction of brain images. Neuroimage, 17(2), 825-841.

* Jenkinson, M., & Smith, S. (2001). A global optimisation method for robust affine registration of brain images. Medical image analysis, 5(2), 143-156.

* Smith, S. M. (2002). Fast robust automated brain extraction. Human brain mapping, 17(3), 143-155.

* Tustison, N. J., Cook, P. A., Klein, A., Song, G., Das, S. R., Duda, J. T., Avants, B. B. Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements. Neuroimage, 2014

---

## 3.7 Applying transformations to tissue and parcellation images
**Usage Context:** In this section, several transformations are performed with the mean volume EPI data from the previous section. The '-applyxfm' flag (part of FSL 'flirt') is utilized to transform fMRI data to an existing WM mask, eroded WM mask, CSF mask, eroded CSF mask, CSF ventricle mask, and a GM mask. For a brief overview of eroded masks, see **Section 2.6**. In addition, in this section, transformations are performed with each of the specified user input parcellations for the pipeline.

**Background Information:** Similar to as was performed in **Sections 2.3** and **2.4**, the analysis of specific types of tissue in fMRI data can provide useful insight within a clinical or research context. In this section, several transformations are performed to allow for an analysis of WM, GM, and CSF trends with fMRI data. In addition, transformations are performed with fMRI data to parcellations specified by the user. For more information on parcellations, see **Section 2.8**.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_RegOthers.sh

**File Outputs:** rT1_brain_mask | rT1_WM_mask | rT1_WM_mask_eroded | rT1_CSF_mask | rT1_CSF_mask_eroded | rT1_CSFvent_mask_eroded | rT1_GM_mask_prob | rT1_GM_mask | (rT1_GM_parc_{parcellation}.nii.gz * N) for N # of parcellations | (rT1_GM_parc_{parcellation}_clean.nii.gz * N) for N # of parcellations

**Additional Information:**

* Amann, M., Andělová, M., Pfister, A., Mueller-Lenke, N., Traud, S., Reinhardt, J., ... & Stippich, C. (2015). Subcortical brain segmentation of two dimensional T1-weighted data sets with FMRIB's Integrated Registration and Segmentation Tool (FIRST). NeuroImage: Clinical, 7, 43-52.

* Caspers, S., Eickhoff, S. B., Zilles, K., & Amunts, K. (2013). Microstructural grey matter parcellation and its relevance for connectome analyses. Neuroimage, 80, 18-26.

* Eickhoff, S. B., Yeo, B. T., & Genon, S. (2018). Imaging-based parcellations of the human brain. Nature Reviews Neuroscience, 19(11), 672-686.

* Thirion, B., Varoquaux, G., Dohmatob, E., & Poline, J. B. (2014). Which fMRI clustering gives good brain parcellations?. Frontiers in neuroscience, 8, 167.

---

## 3.8 Normalizing to the 4D mean of 1000
**Usage Context:** The operations available through 'fslmaths' are utilized to perform intensity normalization to a global 4D mean. The '-ing' flag is utilized to perform intensity normalization, while the indicator '1000' is used to specify the global 4D mean being used for normalization.

**Background Information:** Normalization is a concept within image processing that alters the range of intensities of individual data-points (in this case voxels). Within neuroimaging, different scanners and subjects may produce different ranges of intensity values across an entire image. This may produce difficulties in discerning differences between two or more individuals with respect to their corresponding images. A normalization process is necessary to ensure that separate images are easily comparable.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_IntNorm4D.sh

**File Outputs:** 4_epi.nii.gz

**Additional Information:**

* Shinohara, R. T., Sweeney, E. M., Goldsmith, J., Shiee, N., Mateen, F. J., Calabresi, P. A., Alzheimer’s Disease  Neuroimaging  Initiative. Statistical  normalization  techniques  for  magnetic  resonance imaging. NeuroImage, 2014

---

## 3.9 - Performing nuisance/motion parameter regression}

#### 3.9.1 - Denoising with ICA-AROMA
**Usage Context:** Before ICA-AROMA denoising can be performed, some additional pre-processing steps must be performed. First, the outputs from **Section 3.8** undergo a linear transformation (EPI to T1) utilizing 'flirt'. Next, the transformed outputs undergo a nonlinear transformation to the MNI space using 'fnirt'. Finally, a pre-processing technique known as spatial smoothing is utilized to perform spatial averaging of the data before inputs are fed to the ICA-AROMA denoising algorithm. A 6mm FWHM smoothing filter is utilized for the spatial smoothing step. To apply the filter, 'fslmaths' is utilized along with the '-kernel' flag with a 'gauss' specification where the 6mm width is captured in terms of standard deviations from the distribution (in this case approximately '2.548' standard deviations). After pre-processing, data undergoes denoising using ICA-AROMA to further remove any deleterious head motion artifacts.

**Background Information:** The analysis of fMRI data may also require an additional denoising step. ICA-AROMA stands for an ICA-Based Strategy for Automatic Removal of Motion Artifacts where the term ICA refers to independent component analysis. The presence of motion artifacts in fMRI data can be thought of as a form of noise. Subject head motion can significantly affect the statistical significance of regional activation even after traditional motion artifact removal has been performed. Commonly used regression-based strategies may be effective in removing linear motion artifacts, but more complex algorithms may be necessary to effectively remove nonlinear head motion artifacts. ICA-AROMA is an alternative strategy which decomposes data into independent spatial components. The algorithm can then be used to remove components that correspond to noise. This approach has been shown to be a potentially more robust method of noise removal for head motion artifacts in fMRI data. Before data can be denoised with ICA-AROMA, it is ideal for the data to undergo additional pre-processing. *Spatial smoothing* is a pre-processing technique which performs spatial averaging on a signal of interest. In fMRI analysis, spatial smoothing is most often implemented with a Gaussian smoothing kernel. The nature of the Gaussian smoothing kernel is described by a parameter called the *full width at half maximum (FWHM)*. In simplified terms, FWHM can be thought of as the specified width of the top portion of the curve on a Gaussian distribution. In this case a six-millimeter (6mm) FWHM gaussian filter is utilized for spatial smoothing before ICA-AROMA is performed.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_AROMA.sh

**File Outputs:** AROMA-output (folder containing AROMA outputs) | s6_4_epi.nii.gz | T1_2_MNI2mm_dof12.mat | rT1_dof12_2mm.nii.gz | rT1_warped_2mm.nii.gz | T1_2_MNI2mm_warpfield.nii.gz

**Additional Information:**

* Carone, D., Licenik, R., Suri, S., Griffanti, L., Filippini, N., & Kennedy, J. (2017). Impact of automated ICA-based denoising of fMRI data in acute stroke patients. NeuroImage: Clinical, 16, 23-31.

* Eklund, A., Knutsson, H., & Nichols, T. E. (2019). Cluster failure revisited: Impact of first level design and physiological noise on cluster false positive rates. Human brain mapping, 40(7), 2017-2032.

* Mikl, M., Marecek, R., Hluˇst ́ık, P., Pavlicov ́a, M., Drastich, A., Chlebus, P., Krupa, P. Effects of spatial smoothing on fMRI group inferences. Magnetic resonance imaging, 2008

* Pruim, R. H., Mennes, M., van Rooij, D., Llera, A., Buitelaar, J. K., & Beckmann, C. F. (2015). ICA-AROMA: A robust ICA-based strategy for removing motion artifacts from fMRI data. Neuroimage, 112, 267-277.

* Pruim, R. H., Mennes, M., Buitelaar, J. K., & Beckmann, C. F. (2015). Evaluation of ICA-AROMA and alternative strategies for motion artifact removal in resting state fMRI. Neuroimage, 112, 278-287.

#### 3.9.2 - Head motion parameter regression
**Usage Context:** In this section, motion regressors are loaded from the file 'motion.txt'. From this data, the derivatives of the regressor data are calculated. In addition, the squares of the regressors are calculated. Finally, the squares of the derivatives are calculated. These values are then saved to separate files to be utilized in **Section 3.11** when applying regressors to the fMRI data.

**Background Information:** The influence of head-motion is an inevitable component of an acquired fMRI signal. Some subjects move more than others, for example, children have been shown to move more than adults during fMRI procedures. The intensity of head motion artifacts in an fMRI signal varies according to the subject, and simple filtering techniques are insufficient to effectively remove noise in all cases. Thus, research toward novel effective techniques to remove noise due to head motion has heavily influenced the field of fMRI analysis. *Head motion parameter regression* is a popular approach to remove head motion artifacts from an fMRI signal. In this approach, instead of using a single metric to quantify noise, multiple metrics are utilized with respect to head motion. The ideal number of parameters in this context is uncertain, but many signal analysts use up to 36 unique regressors. In the 36-parameter regression approach, 24 of the parameters pertain to subject motion (motion/acceleration along the X, Y, and Z axis and their squares), while the remaining 12 correspond to physiological regressors (see **Section 3.10**).

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_HeadMotionParam.sh

**File Outputs:** motion_deriv.txt | motion.txt | motion_sq.txt | motion_deriv_sq.txt

**Additional Information:**

* Ciric, R., Rosen, A. F., Erus, G., Cieslak, M., Adebimpe, A., Cook, P. A., ... & Satterthwaite, T. D. (2018). Mitigating head motion artifact in functional connectivity MRI. Nature protocols, 13(12), 2801-2826.

* Lydon-Staley, D. M., Ciric, R., Satterthwaite, T. D., & Bassett, D. S. (2019). Evaluation of confound regression strategies for the mitigation of micromovement artifact in studies of dynamic resting-state functional connectivity and multilayer network modularity. Network Neuroscience, 3(2), 427-454.

* Mikl, M., Mareček, R., Hluštík, P., Pavlicová, M., Drastich, A., Chlebus, P., ... & Krupa, P. (2008). Effects of spatial smoothing on fMRI group inferences. Magnetic resonance imaging, 26(4), 490-503.

* Power, J. D., Mitra, A., Laumann, T. O., Snyder, A. Z., Schlaggar, B. L., & Petersen, S. E. (2014). Methods to detect, characterize, and remove motion artifact in resting state fMRI. Neuroimage, 84, 320-341.

* Van Dijk, K. R., Sabuncu, M. R., & Buckner, R. L. (2012). The influence of head motion on intrinsic functional connectivity MRI. Neuroimage, 59(1), 431-438.

---

## 3.10 - Physiological regressors
**Usage Context:** First, the pipeline checks which version of physiological regression has been selected (either aCompCor or mean CSF and WM). Next, the pipeline checks which version of motion regression has been selected (ICA-AROMA or head motion parameter regression). Afterwards, the pipeline loads the whole brain mask 'rT1_brain_mask.nii.gz' and mean volume mask '2_epi_meanvol_mask.nii.gz'. All non-zero values from the mean volume mask are used as a reference for which data to select from the whole brain mask, and the resulting data is saved to a third file 'rT1_brain_mask_FC.nii.gz'. Next, if aCompCorr is chosen as the desired regression methodology, principal component analysis (PCA) is applied to CSF and WM data, and the resulting outputs are saved. Else, if mean CSF and WM regression is chosen, the mean values, derivatives, and quadratics are calculated for WM and CSF signals. Finally, the mean values, derivatives, and quadratics of the GS are calculated and saved.

**Background Information:** In addition to head motion regression parameters as described in **Section 3.9.2**, physiological regressors are also utilized to remove noise from the fMRI signal. The pipeline provides the user with two options for physiological parameter regression: aCompCor or mean CSF/WM regression. *CompCor* is a principal component analysis-based method for removing noise from fMRI signals. *aCompCor* is another style of CompCor. In this version, an anatomical noise ROI is utilized by combining CSF and WM ROIs, hence the 'a' term standing for 'anatomical noise' in aCompCor. *Principal component analysis (PCA)* is a mathematical algorithm that derives linearly uncorrelated components from a data-set with unknown properties. PCA uses orthogonal transformations to derive uncorrelated components. This approach is useful in the context of removing noise in fMRI time-series since the source of noise is often nonlinear.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_PhysiolReg.sh

**File Outputs:** rT1_brain_mask_FC.nii.gz | dataPCA_WM-CSF.npz | dataMnRg_WM-CSF-CSF-CSF.npz | dataGS.npz

**Additional Information:** See reference(s) \texttt{-} \cite{RN101} \cite{RN102} \cite{RN103}

* Behzadi, Y., Restom, K., Liau, J., & Liu, T. T. (2007). A component based noise correction method (CompCor) for BOLD and perfusion based fMRI. Neuroimage, 37(1), 90-101.

* Viviani, R., Grön, G., & Spitzer, M. (2005). Functional principal component analysis of fMRI data. Human brain mapping, 24(2), 109-129.

---

## 3.11 - Applying regressors
**Usage Context:** This section of the pipeline incorporates outputs from previous sections regarding user-specified options for noise removal via regression. A regressor matrix is constructed of varying dimensions based upon user-specified regression options. See **Sections 3.9.1, 3.9.2,** and **3.10** for an overview of the various regressor options. If head motion parameter regression is selected, an additional 12 or 24 head motion regressors is added to the regression matrix. If AROMA is selected instead of head motion parameter regression, no additional regressors are added. If global signal regression is specified, an additional 4, 2, or 1 global signal regressors are added to the matrix. If mean CSF and WM are selected for physiological regressors, an additional 8, 4, or 2 regressors are added to the matrix. Insted, if aCompCor is selected, additional regressors equal to the number of PCA components specified are added to the matrix. After all regressors have been added, the Z-scores for all regressors are calculated and stored in a separate matrix. These values are utilized in multiple linear regression to model the effects of the regressors on fMRI time series data. The results from multiple linear regression are then subtracted from the time-series data to effectively remove noise that is captured within the regressors.

**Background Information:** *Linear regression* is a statistical technique that models a linear relationship between two variables. Similarly, *multiple linear regression* models the linear relationship between several variables and a single variable of interest. In this section of the pipeline, several user-specified regressors are utilized with multiple linear regression to remove noise from the fMRI signal. Each regressor contains features of noise that can also be detected in corresponding regressors. Thus, by utilizing multiple regressors, each containing the same sources of noise, characteristics of the noise can be quantified and subtracted from the signal being analyzed.

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_ApplyReg.sh

**File Outputs:** NuisanceRegression_{regression_method}_output.npz

**Additional Information:**

* Power, J. D., Mitra, A., Laumann, T. O., Snyder, A. Z., Schlaggar, B. L., & Petersen, S. E. (2014). Methods to detect, characterize, and remove motion artifact in resting state fMRI. Neuroimage, 84, 320-341.

* Van Dijk, K. R., Sabuncu, M. R., & Buckner, R. L. (2012). The influence of head motion on intrinsic functional connectivity MRI. Neuroimage, 59(1), 431-438.

---

## 3.12 - Demeaning and detrending data
**Usage Context:** Before detrending the data, the FreeSurfer function 'MRIread()' is utilized to read in brain mask data, and the '-fillh' flag as part of 'fslmaths' is used to fill holes in the mask. Next, for each voxel in the 3D mask, a detrending function is applied. Finally, the data is rewritten using the FreeSurfer function 'MRIwrite()'.

**Background Information:** fMRI analysis is heavily concerned with identifying signals of interest, oftentimes of an event-related nature. Detrending is one method of feature extraction that can be used to clarify aspects of your data. This approach is useful when there are easily noticeable trends in the data that are potentially a distraction from more interesting and less obvious trends. Two exemplary and equivalent demeaning/detrending tools are the 'detrend()' function provided in MATLAB, or the 'detrend()' function provided with the SciPy package in Python.  

**Pipeline Script:** ../src/scripts/fMRI_A_EPI_DemeanDetrend.sh

**File Outputs:** rT1_brain_mask_FC.nii.gz | 6_epi.nii.gz

**Additional Information:**

* Friman, O., Borga, M., Lundberg, P., & Knutsson, H. (2004). Detection and detrending in fMRI data analysis. NeuroImage, 22(2), 645-655.

---

## 3.13 - Generating physiological regressors
**Usage Context:** First, each of the previously generated WM, CSF, and GM masks are read using the FreeSurfer function \texttt{MRIread()}. Next, GM-specific time-series data is calculated using resting volume data acquired from \textbf{Section 3.10}. No principal component analysis (PCA) is performed on GM data. Similar time-series metrics are acquired for WM and CSF data. In addition, PCA is performed for these tissue types. Finally, global signal (GS) time-series data is acquired in this section.

**Background Information:** After fMRI data has been thoroughly processed, it is useful to generate metrics, or physiological regressors, that can be used to summarize the data and provide evidence for specific conclusions. Within neuroimaging, regressors often serve as descriptors for unique aspects of WM, GM, or CSF data. In this case, WM, GM, and CSF regressors are generated using a technique known as *principal component analysis (PCA)* along with a fourth regressor which describes a feature unique to fMRI known as the *global signal (GS)*. PCA is a useful mathematical technique for extracting prominent features from a dataset. It may be contrasted with a similar technique known as *independent component analysis (ICA)* which was utilized in **Section 3.9**. A reference is provided describing PCA with fMRI data. Another reference is provided describing the GS regressor.

**Pipeline Script:** ../src/scripts/fMRI\_A\_EPI_MotionRegressors.sh

**File Outputs:** motion.txt | motion_deriv.txt | motion_sq.txt | motion_deriv_sq.txt

**Additional Information:**

* Liu, T. T., Nalci, A., & Falahpour, M. (2017). The global signal in fMRI: Nuisance or Information?. Neuroimage, 150, 213-229.

* Viviani, R., Grön, G., & Spitzer, M. (2005). Functional principal component analysis of fMRI data. Human brain mapping, 24(2), 109-129.
