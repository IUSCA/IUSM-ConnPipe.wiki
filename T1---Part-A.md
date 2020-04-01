# T1 Processing: Part A

---

## Section 1.1: Perfoming DICOM to NIfTI file format conversion

**Usage Context:** 'dcm2niix()' is a tool written in C that will convert DICOM files to the NIfTI format. The tool is included as a part of MRIcroGL, a program provided by the NeuroImaging Tools and Resources Collaboratory (NITRC). The IUSM Connectivity Pipeline utilizes this tool at various stages whenever DICOM-to-NIfTI conversion is required.

**Background Information:** DICOM stands for Digital Imaging and Communications in Medicine. This file format is used for storing data pertaining to medical images. It contains an in-built network communications protocol that allows scanners and other medical hardware to transmit data safely and efficiently. The acronym NIfTI stands for Neuroimaging Informatics Technology Initiative. This file format is simpler compared to the DICOM format, and it contains more unambiguous information regarding spatial orientation. It is also a more easily integrated format for performing complex data operations.

**Pipeline Script:** ../src/scripts/t1_prepare_A.sh

**File Outputs:** T1.nii | dcm2niix.log

**Additional Information:** 

* Li, X. and Morgan, P. S. and Ashburner, J. and Smith, J. and Rorden, C.,The first step for neuroimagingdata analysis:  DICOM to NIfTI conversion, J Neurosci Methods, 2016

---

## Section 1.2: Denoising T1 data

**Usage Context:** The connectivity pipeline uses an optimized blockwise nonlocal means (ONLM) denoising filter to denoise T1 MRI data. First, the pipeline reads data from the preceding DICOM-to-NIfTI conversion step using the FreeSurfer function 'MRIread()'. Then the data is processed using 'f_denoise_T1()' where the ONLM filter is applied. Finally, the data is rewritten to '.nii' format using 'MRIwrite()' another function provided by FreeSurfer.

**Background Information:** In MRI, the term *T1* refers to the longitudinal relaxation time of excited protons. A *T1-weighted image* refers to an image acquired by measuring the variations in longitudinal relaxation due to fluctuations in proton spin within varying densities of proton-containing tissue across the brain. In signal analysis, *noise* is any unwanted aspect  (oftentimes of a random nature) of an acquired signal. Like any measurement technique, T1-weighted MRI data is prone to noise artifacts in the acquired signal. To handle image distortions due to noise, a filtering algorithm can be applied to the imaging data. In this case, a filter which is popular for T1 image noise removal, an optimized blockwise nonlocal means (ONLM) filter, is used to quantify and remove redundancy in the acquired image.

**Pipeline Script:** ../src/scripts/t1_prepare_A.sh

**File Outputs:** T1_denoised.nii

**Additional Information:** 

* Coupe, P. and Yger, P. and Prima, S. and Hellier, P. and Kervrann, C. and Barillot, C., An optimized blockwise nonlocal means denoising filter for 3-D magnetic resonance images, IEEE Trans Med Imaging, 2008

* Fischl, B. FreeSurfer,  NeuroImage, 2012

---

## Section 1.3: Performing bias field correction and subcortical segmentation

**Usage Context:** The pipeline employs a separate pipeline provided by the FMRIB Software Library (FSL) called FSL ANAT. The flags '--noreg, --nononlinreg, --noseg' are used within FSL ANAT to ensure that only bias field correction and subcortical segmentation is performed. These two analyses are part of two separate FSL features, FSL FAST and FSL FIRST, which are contained within the FSL ANAT pipeline. Additional settings for bias field correction and cropping are provided using the '--nobias, --weakbias', and/or '--nocrop' flags.

**Background Information:** In MRI, a *bias field signal* is a commonly-detected low-frequency signal that negatively affects the quality of acquired images. The presence of this deleterious signal is due to magnetic field inhomogeneities that appear as a result of subtle differences in the application of the magnetic field within separate field-generating devices of the scanner. The overall effect of a bias field on the acquired image is to blur the image and to reduce the clarity of high-frequency contents within the image. In addition to bias field correction, this portion of the pipeline also performs *subcortical segmentation*. Below the cortex, several distinct structures (such as the hippocampus, amygdala, thalamus, etc.) are worth identifying and segmenting from the original image. Subcortical segmentation refers to the process of using algorithms to identify and segment these important structures from the subcortical portion of the brain. In this section, all subcortical structures are lumped into a single segmented image to separate cortex from non-cortex.

**Pipeline Script:** ../src/scripts/t1_prepare_A.sh

**File Outputs:** T1_fov_denoised.nii | T1_denoised.anat

**Additional Information:** 

* Juntu, J., Sijbers, J., Van Dyck, D., Gielen, J. Bias field correction for MRI images. In Computer Recognition Systems, 2005

*  Patenaude, B. and Smith, S. M. and Kennedy, D. N. and Jenkinson, M.,A  Bayesian  model  of  shape and appearance for subcortical brain segmentation, NeuroImage, 2011

* Zhang, Y. and Brady, M. and Smith, S., Segmentation of Brain MR Images Through a Hidden Markov Random Field Model and the Expectation-Maximization Algorithm, IEEE Trans Med Imaging, 2001

---

### Section 1.4: Performing brain extraction

**Usage Context:** The pipeline provides different options for removing any non-brain tissue from the data being processed. Two main options are provided: ANTs (Advanced Normalization Tools) brain extraction, or FSL BET (FMRIB Software Library Brain Extraction Tool). If ANTs is utilized for extraction, two additional configurations are provided: an MICCAI (Medical Image Computing and Computer Assisted Intervention) version or an NKI (Nathan Kline Institute) version provided through ANTs. During this portion of the pipeline, these tools are utilized to extract the brain from any surrounding non-brain tissue.

**Background Information:** The process of *brain extraction* involves removing portions of the skull and other non-brain matter from an acquired 3D image of the brain. In this case, brain extraction is performed using data acquired from T1-weighted EPI procedures. This step in the pipeline is a crucial step in the process of *deidentification*. Under U.S. law, the Health Insurance Portability and Accountability Act (HIPAA) mandates safeguarding the anonymity of subjects during medical analysis procedures. Removal of skull and facial artifacts are just one step toward ensuring that no personally identifying data remains in the data. In data analysis, the process of removing unwanted information such as patient information related to personal identity is known as *scrubbing*. This is not to be confused with another term in neuroimaging known as *scrubbing* which describes the process of removing low quality frames from fMRI analysis to enhance the detection of motion-related artifacts.

**Pipeline Script:** ../src/scripts/t1_prepare_A.sh

**File Outputs:** T1_brain.nii.gz | T1_brain_mask.nii.gz | T1_brain_mask_filled.nii.gz

**Additional Information:** 

* Power,  J.  D.,  Barnes,  K.  A.,  Snyder,  A.  Z.,  Schlaggar,  B.  L.,  Petersen,  S.  E.  (2012).  Spurious  but systematic correlations in functional connectivity MRI networks arise from subject motion. Neuroimage,59(3), 2142-2154.

* Smith, S. M., Fast robust automated brain extraction, Hum Brain Mapp, 2002

*  Tustison, N. J., Cook, P. A., Klein, A., Song, G., Das, S. R., Duda, J. T., Avants, B. B. Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements. Neuroimage, 2014

---
