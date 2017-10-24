<h1 align="center">
  <br>
  <strong>ACOUSTIC GUITAR PITCH DETECTION<strong>
  <br>
  using Cepstral Analysis Excel-GUI Analyzer
  <br>
</h1>
<p align = "center">
<a href = "www.github.com/l3stb3sabe">Lester Besabe</a> | <a href = "www.github.com/tiandelieer">Christian Erick Cimbracruz</a> | <a href = "www.github.com/espinovanessa9">Vanessa Espino</a> | <a href = "www.github.com/JDFelarca">John Denver Felarca</a> | <a href = "www.github.com/princejulius">Prince Julius Hari</a> <br> <a href ="www.github.com/lalainemorasa">Hannah Lalaine Morasa </a> | <a href = "www.github.com/daryllmoya">John Daryll Moya</a>
</p>


### Abstract

Pitch detection of sound is one of the important technologies in audio signal processing. It can be used for interactive computer-music performance. Cepstral Analysis is one of the various Pitch Detection Algorithm. The main focus of this paper is to implement Cepstrum Analysis in detecting the fundamental frequency of an acoustic guitar. The platform used for the project is VBA with an Excel-GUI.

### Objective

This paper aims at extracting the information of the chord being played on an acoustic guitar. It involves having an effective yet computationally efficient onset detection algorithm to determine the pitch frequemcy of the chord. Cepstral Analysis with High- Time Liftering as the algorithm used in this case for the determination of the pitch frequency of the chord.

### User Guide

#### Requirements

Matlab 2013 or higher
Microsoft Excel 2007 or higher
Guide Contents

1. Exporting a audio signal raw data
Run the export_data.m in Matlab<br>
![matlab_run](dsap1718_group2_proj/Others/Matlab.JPG) <br>
There are two options: <br>a. Record a Guitar Strum <br>
![actual_record](dsap1718_group2_proj/Others/actual.JPG)
<br>b. Get audio file from files<br>
After choosing an option, the system will read the audio data and export it to guitar_pitch.xlsm sheet 1 in the same directory
Generate Cepstrum for Pitch Detection

Open guitar_pitch.xlsm and you will see the exported data
Go to sheet 2
A step by step generation of cepstrum will be implemented in the said sheet, with the step button as the controller per step
The first step will get the data from sheet 1 to sheet 2
The next step will perform windowing
The next step will perform fast fourier transform of each window
The next step will perform the log magnitude of each window
The next step will perform inverse fast fourier transform of each window
The next step will perform cepstral analysis and will output the pitch frequency
There is a look-up table to compare the results










