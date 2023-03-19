# Welcome to the PerchPicker wiki!

The American silver perch (Bairdiella chrysoura) is a numerically dominant and ecologically important species found throughout coastal habitats along the eastern United States and the Gulf of Mexico.  During spawning in the spring and summer, male silver perch produce distinctive knocking sounds to attract females (Figure 1).  These sounds are readily identifiable through aural and visual analysis of underwater acoustic recordings, providing a means to track their distribution and spawning activity.  PerchPicker is a MATLAB program designed to automate cataloging American Silver Perch (Bairdiella chrysoura) calls in passive acoustic datasets. 

![image](https://user-images.githubusercontent.com/56642536/210232691-acc4d4b5-7f94-49ad-8843-69d8136c6d65.png)

**Figure 1.**  Example a) spectrogram and b) waveform of silver perch chorusing. Red and black shaded areas identify periods with and without Silver Perch calling. c) Spectra and d) waveforms for these time windows. 

PerchPicker's approach to automated cataloging of silver perch vocalizations involves three main steps: (1) detection of candidate sounds of interest, (2) extraction of relevant acoustic features from the sounds, and (3) binary classification of the sounds based on these features.  


## Installation:
1.  Place the PerchPicker folder in your MATLAB path 
2.  Install the ResNET50 model in MATLAB 

    -> In MATLAB, try opening the Add-Ons Explorer (in the home tab of the toolstrip)
    -> In the Add-Ons Explorer, search for "reset-50".
    -> Open the "Deep Learning Toolbox Model for ResNet-50 Network" page in the search results.
    -> Click the Install button.

#### System Requirements:

The code is developed assuming the user has a multi-core CPU and CUDA-enabled NVIDIA GPU (i.e., a modern workstation running windows v10/11 or Linux).  It will, however, run just fine -- although more slowly -- on Windows or Linux machines without GPUs or an OSX computer (where NVIDIA GPUs are not supported).   

The code has been developed and tested on MATLAB 2022a,b on windows 11, Redhat Linux 8 and OSX v12 Monterey 
MATLAB Toolbox Requirements: Statistics and Machine Learning, Signal Processing, Deep Learning 

## Using Perch Picker:

**1.** Load a sample of passive acoustic data, apply pressure corrections and resample at 24,000 Hz. One would typically feed in a 
       few minutes of data at a time. 

        >> [y,fs]=audioread('201351190.170417222002.wav');  % soundtrap data sampled at 96 kHz. 
        >> y=y(6*fs:126*fs); % trim off calibration pulse at the start of the file and read 120 seconds. 
        >> gain=172.2; y=(y-mean(y))*(10^(gain/20));  % apply calibration to uPa 
        >> y=resample(y,1,4);  % resample to 24kHz, with anti-alias filter and correct for filter delay. 


        {Note that if your original sample rate is not an easy multiple of 24,000, use the MATLAB rat 
         function to determine by what factor 'p' to first upsample the data, before applying an 
         anti-aliasing filter and downsampling by 'q'. For example, if you collected data at 50,000 Hz.  
         [p,q] = rat(24000/50000); y = resample(y,p,q) } 

**2.** Call the ppPerchPicker code: 

     >>[predictedLabels,predictedScores, etimes, Pcount, Ocount]= ... 
        ppDeepPerchDetector(y,'BB','201351190.170417222002.wav','./results',classifier,'none',datetime([2017,04,18,02,20,00]))

**[predictedLabels,predictedScores, etimes, Pcount, Ocount]=ppDeepPerchDetector(v24,station,fileID,rootdir,classifier,deleteflag)** 

**INPUT**  

        **v24** =   waveform sampled at 24kHz unfiltered.   
        **station** =  character string with name of station or site e.g., 'CB'.  
        **fileID**  =  character string with ID for recording. e.g., If feeding 2-min 
           files use the file name from which the data were extracted.  
        **rootdir** =  output directrories perch and other live here (for classified 
            scalogram images).  
        **classifier** =  the name of the classification object.  
        **deleteflag** = 'perch', 'other', 'all', 'none'-specify what scalograms NOT 
              to keep for review.   
        **fstartdatetime** = datetime object with start time of recording.  Used to 
                 assign absolute time information to the detector.     

**OUTPUT**
  
        **predictedLabels** =  labels returned for each detection considered.  
        **predictedScores** =  detection scores 
        **etimes**  =  event times in seconds since the beginning of file.   
        **Pcount**  =  total number of Perch Detections in waveform.  
        **Ocount**  =  total number of Other Detections in waveform.  

 ./perch and ./other directories are created in the rootdir 
 here scalogram are stored, along with a Otable.mat and Ptable.mat.    
 Note, if no perch sounds are classified Ptable.mat is not written.  


The ppDeepPerchDetector function calls ppKSpicker.m (the kurtosis-SNR detector) and ppMakescalo.m (generates wavelet scalogram images for ResNET50). These use the functions fastsnr.m, fastkurt.m  and bandass_del.m 

## Making a wrapper 
Most users will what to make a wrapper script to feed data into the ppDeepPerchDetector function.  As everyone organizes their data somewhat differently, I have not included a wrapper here.  But if you'd like an example, feel free to reach out:
drbohnen [AT] ncsu.edu 

## How it works: 

Please see: 
Bohnenstiehl, D.R (Bioacoustics in review), Automated cataloging of American silver perch (Bairdiella chrysoura) calls using machine learning.

The approach presented here utilizes a (1) detection stage, where candidate calls are identified based on the properties of signal kurtosis and signal-to-noise ratio, (2) a feature extraction stage where layer activations are returned from the pre-trained ResNet-50 convolutional neural network operating on a wavelet scalogram of the candidate signals, and (3) a one-vs-all supported-vector-machine classifier.  The labeled dataset used for training and testing consists of 6,000 perch calls and 6,000 other signals, which sample diverse acoustic conditions across eight sites within Pamlico Sound, NC USA.  The classifier accuracy is 98.9% when evaluated against the test data. Accompanying MATLAB codes provide a robust and efficient tool that can be used to monitor the vocalizations of American silver perch in passive acoustic datasets. 

<img width="285" alt="image" src="https://user-images.githubusercontent.com/56642536/211027577-12c8b6c9-6f5d-4c2e-bbdf-24bd3e6223f2.png">


**Figure 2.**  Detection workflow. a) Spectrogram and b) unfiltered waveform over a data segment containing a series of four silver perch calls, a low-frequency toadfish boatwhistle beginning near 0.15 s and transient broadband signal near 0.32 s.  c) signal-to-noise ratio, d) kurtosis and e) derivative of kurtosis calculated on a 2-3.5 kHz bandpassed waveform.  Circles identify peaks in the differentiated kurtosis time series and associated signal-to-noise ratios in the 2-3.5 kHz band.  These candidate detections are passed to the classifier.    


<img width="367" alt="image" src="https://user-images.githubusercontent.com/56642536/211027713-be61c4eb-cd6e-4f26-ad86-99f7994195d1.png">

**Figure 3.** Classification workflow applied to the same data segment shown in Figure 4. A 30-ms-duration window of data (red box) is extracted from the unfiltered waveform around each detection and used to form a wavelet scalogram.  These images are fed into ResNet50 CNN, and activations from the fully connected layer (fc1000) are used as a feature vector for each detected signal.  SVM classifier is used to classify the detections based on the layer activations. 

## Accessing the labeled data: 
A Dryad Repository has been established to provide access to the labeled data used in training and testing: 

Bohnenstiehl, DelWayne (2023), PerchPicker classifier model v7: A catalog of American silver perch (Bairdiella chrysoura) calls for machine learning , Dryad, Dataset, https://doi.org/10.5061/dryad.4qrfj6qf0

These data would be needed IF you want to retrain a model, perhaps with new/additional site-specific training data (see below).  Users are encouraged to experiment with other machine learning approaches using this massive archive of >6000 labeled perch and >6000 labeled other signals.  The workflow is not MATLAB-specific, so feel free to port PerchPicker to other languages. 

<img width="287" alt="image" src="https://user-images.githubusercontent.com/56642536/211027388-88895427-705e-4098-8682-7eecede73519.png">

**Figure 4.**  A random sample of labeled data for a) perch and b) other classes.  Wavelet scalogram formed from 30 ms of data.  Each image's frequency range (y-axis) extends from 1 to 12 kHz.  

## Labeling your own data and training a new classifier. 
Users may want to incorporate additional (site-specific) training data and retrain a classifier.  

The function will let you assign labels and save labeled scalograms in subfolders 'perch', 'other' 

**ppLabel(v24, station, filename, starttime, rootdirectory)** 

**INPUTS**

     **v24** = 24kHz sampled waveform; pressure corrected, unfiltered 
                 (e.g., 2 min record).  
     **station** = e.g.,'C2'. 
 
     **fname** = file name, e.g., '1074286637.190619031500.wav' used in file name.

     **starttime** = start time of vector, e.g., [yyyy,mm,dd,hh,MM,ss].  
     **rootdir** = where to store the labeled folders.  