# NoiseZap
Mass spectrometry signal calibration java program based on theoretical isotope patterns.
# Introduction
 Proteomics is a discipline that investigates the composition, structure, function, and interactions of proteins within an organism. Liquid chromatography coupled with tandem mass spectrometry (LC-MS/MS) has become a common analytical technique in proteomics. Noise in LC-MS/MS proteomics data arises from various sources such as electronic and instrumental imperfections, sample impurities, and chemical interferences, which can introduce random fluctuations or distortions in the signal, potentially leading to inaccurate or misleading results. We thus developed a software tool, called NoiseZap, to eliminate noises in LC-MS/MS data and improve quantitation efficiency.
 
 ![圖片1](https://github.com/user-attachments/assets/0a7974ff-6dfb-403a-acd1-c016eb3f8c04)
**Figure 1: Workflow** 

**A.** Mass spectrometry data in mzML format and peptide spectrum matches (PSM) files are used as software input.

**B.** The main program includes the following steps:
1. Calculate theoretical isotope patterns using the peptide sequences and post-translational modification data from the peptide spectrum matches file.
2. Match the theoretical isotope patterns with the corresponding isotope patterns in the mass spectrometry data.
3. Calculate the potential noise in the data by performing a least-squares fit between the two intensity patterns.
4. Search for and calculate all potential noise in the extracted ion chromatogram for this protein in the original data.
5. Remove the potential noise in the extracted ion chromatogram from the original data.
   
**C.** Output the modified PSM file.
 
# System Requirement
* Java SE Runtime Environment 17(or above) is required to be installed prior to use NoiseZap.

# How to Use
### Step1. Prepare Suitable PSM

Ensure that you have prepared the PSM (Peptide-Spectrum Matches) using a compatible software. 
- Ensure that the compatible software for PSM is confirmed: `fragpipe`.

### Step2. Download and Extract Files

- Download the necessary files from the provided release.
- Extract the downloaded files.
- Make sure that both the `runnable jar` file (e.g., `NoiseZap_vx.x.x.jar`) and `PTMlist.txt` are in the same directory to ensure proper execution.

### Step3. Execute the Program

1. Open the Command Prompt (CMD).
2. Use the `cd` command to navigate to the directory containing the jar file. For example:
   ```bash
   cd path\to\your\directory
   ```
3. Run the NoiseZap tool by entering the following command:
    ```bash
   java -jar NoiseZap_vx.x.x.jar
   ```
### Step4. Program Execution

Once the program starts, you will be prompted to enter the following paths:

1. **Mzml File Directory**  
   - `輸入Mzml檔案資料夾路徑:`  
   - Enter: `The directory path of the Mzml files`

2. **PSM.tsv File Path**  
   - `輸入psm.tsv檔案路徑:`  
   - Enter: `The path of the psm.tsv file`

3. **Output File Location**  
   - `輸入欲輸出檔案位置:`  
   - Enter: `The desired output file location`

### Step5. Wait for Completion

- The program will process the input files and generate the output. 
- Please wait until the execution is complete. Depending on the size of your data, this may take some time.

### Step6. Output file

The output file will be the original PSM file with an additional new column named `Intensity in FWHM:`. This column records the new values calculated by the NoiseZap for protein quantification.

