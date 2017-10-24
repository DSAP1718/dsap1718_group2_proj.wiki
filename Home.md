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

#### 1. Exporting a audio signal raw data<br>
Run the _export_data.m_ in Matlab<br>
![matlab](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Matlab.JPG)<br>
There are two options: <br>a. Record a Guitar Strum <br>
![](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/actual.JPG)
<br>b. Get audio file from files<br>
 - This open the file manager to choose the audio file 
<br>
<br>

#### 2. Open _guitar_pitch.xlsm_ Sheet 1<br>
After choosing an option, the system will read the audio data and export it to guitar_pitch.xlsm Sheet 1 in the same directory<br>

![input](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Input.jpg)

<br>
<br>

#### 3. Start Cepstrum Generation in Sheet 2
In Sheet 2, there are two buttons, namely Step Button and Reset Button. Step Button once clicked, will walk you through the process of cepstrum generation. <br>

**Now we look at processes involved in Cepstrum Generation** <br>


a. The first step will **import the chord raw data** <br><BR>
![step1](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Step1.jpg) <br> <br>
b. The next step will perform **windowing** <br><br>
![step2](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Step2.jpg)<br><br>
c. The next step will perform **fast fourier transform** of each window<br><br>
![step3](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Step3.jpg)<br><br>
d. The next step will perform the **log magnitude** of each window<br><br>
![step4](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Step4.JPG)<br><br>
e. The next step will perform **inverse fast fourier transform** of each window<br><br>
![step5](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Step5.JPG)<br><br>
f. The next step will perform **cepstral analysis** and will output the pitch frequency<br><br>
![step6](https://github.com/DSAP1718/dsap1718_group2_proj/blob/master/Others/Step6.JPG)











