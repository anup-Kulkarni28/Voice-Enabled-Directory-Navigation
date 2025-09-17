
# Project Title: Speech Command-Based Folder Navigation

## Overview

This project is a console application that utilizes speech commands for folder navigation. The application processes audio input and uses machine learning algorithms (LPC, Cepstral Analysis, and HMM) to recognize speech commands "0" and "1". Based on these commands, the application navigates through predefined folders.

### Key Features:
1. **Speech Recording**: The application records a 2-second audio clip for command input.
2. **Signal Processing**: The recorded audio is processed using various techniques like DC offset correction, Hamming window application, LPC, and Cepstral analysis.
3. **Speech Recognition**: Machine learning techniques (LBG Algorithm and Hidden Markov Models) are used to recognize the spoken digit ("0" or "1").
4. **Folder Navigation**: Based on the recognized command:
   - **Command "1"**: Opens the project folder.
   - **Command "0"**: Opens the parent folder.

## Project Folder Structure

```
├── main.cpp                 # Main application code
├── RECORDING/               # Stores raw audio recordings
├── OUTPUTRECORDING/         # Stores processed cepstral coefficients of recordings
├── OUTPUT_CEPSTRAL/         # Stores cepstral coefficients of dataset files
├── OUTPUT_OBSERVATION/      # Stores observation sequences
├── UNIVERSE.csv             # Stores all cepstral coefficients for clustering
├── CODEBOOK.csv             # Stores codebook centroids for clustering
├── output_final/            # Stores trained model parameters for each digit
├── output_a_b/              # Stores intermediate matrices for training
└── RECORDINGSEQUENCE/       # Stores observation sequence for testing
```

## How It Works

### Step 1: Signal Processing
- The application records a 2-second audio clip.
- The audio signal is processed:
  - **DC Offset Correction**: Removes any offset in the signal.
  - **Normalization**: Normalizes the signal amplitude.
  - **Frame Selection**: Divides the signal into frames of 320 samples.
  - **Hamming Window**: Applies a Hamming window to each frame.
  - **LPC and Cepstral Analysis**: Computes LPC and Cepstral coefficients for each frame.

### Step 2: Cepstral Coefficient Clustering
- The cepstral coefficients are clustered using the **LBG Algorithm**:
  - Initializes the codebook with a single centroid.
  - Repeatedly splits and adjusts centroids until 32 clusters are formed.
- The resulting centroids are stored in `CODEBOOK.csv`.

### Step 3: Observation Sequence Generation
- The processed cepstral coefficients of the recorded command are matched with the centroids in the codebook.
- An observation sequence is generated and saved.

### Step 4: Model Training (Hidden Markov Model)
- The application uses the observation sequences to train Hidden Markov Models (HMM) for each digit (0-9).
- The HMM model parameters (A, B, and π matrices) are estimated and stored.

### Step 5: Testing
- During testing, the application compares the observation sequence of the recorded command against the trained models using the Viterbi Algorithm.
- The digit with the highest probability is selected as the recognized command.

### Step 6: Folder Navigation
- If the recognized command is "1", the project folder is opened.
- If the recognized command is "0", the parent folder is opened.

## How to Run the Application

1. **Compile the Code**: Compile the C++ project using your preferred compiler (e.g., MSVC, g++).
2. **Start the Application**: Run the executable.
3. **Give Command**:
   - Speak **"1"** to navigate to the project folder.
   - Speak **"0"** to navigate to the parent folder.
4. **Repeat or Exit**:
   - Enter "1" to record another command.
   - Enter "0" to exit the application.

## Dependencies

- **Windows OS** (for ShellExecute and Wave APIs)
- **C++ Standard Libraries** (`#include <iostream>`, `#include <fstream>`, etc.)
- **Windows API** (`<windows.h>`, `<mmsystem.h>`)
- **Compiler**: MSVC or MinGW is recommended for Windows-specific functions.

## Notes
- Ensure that the microphone is connected and working before running the application.
- The application currently supports only two commands: "0" and "1".
- The accuracy of the model may vary depending on the quality of the recorded audio.

## Future Enhancements
- Support for additional speech commands.
- Improve model accuracy by training on a larger dataset.
Enjoy navigating your folders hands-free using speech commands!
