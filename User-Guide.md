# Acoustic Guitar-Pitch Detection using Cepstral Analysis Excel-GUI Analyzer User Guide


#### Requirements
- Matlab 2013  or higher
- Microsoft Excel 2007 or higher


#### Guide Contents
1. Exporting a audio signal raw data
2. Generate Cepstrum for Pitch Detection

#### Exporting audio signal raw data
1. Run the export_data.m in Matlab
2. There are two options: a. Record a Guitar Strum b. Get audio file from files
3. After choosing an option, the system will read the audio data and export it to guitar_pitch.xlsm sheet 1 in the same directory

#### Generate Cepstrum for Pitch Detection
1. Open guitar_pitch.xlsm and you will see the exported data
2. Go to sheet 2
3. A step by step generation of cepstrum will be implemented in the said sheet, with the **step button** as the controller per step
4. The first step will get the data from sheet 1 to sheet 2
5. The next step will perform windowing
6. The next step will perform fast fourier transform of each window
7. The next step will perform the log magnitude of each window
8. The next step will perform inverse fast fourier transform of each window
9. The next step will perform cepstral analysis and will output the pitch frequency
10. There is a look-up table to compare the results
