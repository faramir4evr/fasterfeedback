# **Advanced Mathematical Frameworks and Engineering Architectures for Real-Time Mobile Neurofeedback**

## **Theoretical Foundations of Real-Time Neuroregulation**

The contemporary paradigm of closed-loop neuroscience has transitioned from high-fidelity laboratory settings to the agile environments of mobile health (mHealth) and neurotechnology. Neurofeedback (NFB) operates as a real-time operant conditioning protocol wherein subjects learn to volitionally modulate specific parameters of their neural activity—typically extracted from electroencephalographic (EEG) signals—by receiving contingent sensory feedback.1 The efficacy of this self-regulation is fundamentally constrained by the "latency-accuracy trade-off." Research indicates that approximately 38% of participants fail to achieve successful neural modulation, a phenomenon known as the neurofeedback inefficacy problem.3 A primary contributor to this failure is the significant delay between a neuronal event and the presentation of feedback, which can disrupt the temporal association necessary for neuroplastic adaptation.4

Traditional signal processing pipelines often introduce delays exceeding 250 milliseconds due to buffering and causal filtering.4 However, recent advancements in digital signal processing (DSP) and machine learning (ML) have demonstrated the potential to reduce this latency to as little as 10 milliseconds, effectively monitoring transitions from excitation to inhibition phases with negligible delay.4 Achieving this level of performance on mobile devices requires a sophisticated integration of high-performance mathematical frameworks and native hardware acceleration on Android and iOS platforms.

## **Signal Acquisition and Mobile Synchronization Protocols**

The deployment of neurofeedback on mobile devices necessitates a robust pipeline for data acquisition that adheres to clinical standards while navigating the limitations of consumer-grade hardware. The International Federation of Clinical Neurophysiology (IFCN) prescribes specific standards for EEG quality, including a minimum sampling rate of 200 Hz, 12-bit resolution, and at least 24 channels for clinical research.5

### **Hardware Interfacing and Bluetooth Low Energy**

Mobile EEG systems, such as the DreamMachine, utilize Bluetooth Low Energy (BLE) to stream real-time brain activity to mobile applications.5 To ensure signal integrity, samples are typically time-stamped at the amplifier level before transmission, allowing the mobile application to correct for jitter and transmission delays.8 This is critical for maintaining the phase accuracy required by methodologies like the Hilbert Transform.9

| Parameter | IFCN Standard Requirement | Mobile Implementation (Example: DreamMachine) |
| :---- | :---- | :---- |
| **Sampling Rate** | **![][image1]** Hz | 250 Hz / 167 Hz configurable 5 |
| **Resolution** | **![][image2]**\-bit | 24-bit ADC (10, 14, 16-bit options) 5 |
| **Channel Count** | **![][image2]** channels | 24 EEG \+ EOG/ECG capabilities 6 |
| **Latency** | Millisecond precision | \~10-14 ms aggregate hardware lag 10 |

### **Software-Level Synchronization: Lab Streaming Layer (LSL)**

For multi-app architectures—where acquisition, processing, and visualization reside in separate processes—the Lab Streaming Layer (LSL) serves as the backbone for time-synchronized data exchange.8 LSL utilizes TCP/IP protocols to facilitate reliable communication between acquisition applications (e.g., Smarting) and processing engines (e.g., SCALA).8 This unified time-base is essential when the DSP core is implemented in a separate native module, as it ensures that the feedback presented to the user is precisely aligned with the neural features extracted in the C++ layer.8

## **Methodology 1: Wavelet Transforms (The Burst Specialist)**

Wavelet analysis represents a departure from traditional frequency-domain methods by providing localized time-frequency representations of non-stationary EEG data.13 In clinical psychology, particularly in the treatment of ADHD, the brain is understood to communicate in discrete "packets" or bursts of activity rather than continuous waves.15 Wavelets are uniquely capable of "seeing" these packets, allowing for the detection of the exact start of a focus-state burst.17

### **Mathematical Framework of Wavelet Decomposition**

The Wavelet Transform (WT) involves the convolution of the signal ![][image3] with a family of functions derived from a mother wavelet ![][image4] through scaling (![][image5]) and translation (![][image6]) 13:

![][image7]  
For real-time mobile applications, the Discrete Wavelet Transform (DWT) is standard, as it uses a dyadic sampling of ![][image5] and ![][image6], reducing computational complexity.13 The DWT is implemented through a filter bank consisting of high-pass filters (![][image8]) and low-pass filters (![][image9]), which extract detail coefficients (![][image10]) and approximation coefficients (![][image11]) respectively.14

### **Optimization for ADHD Burst Detection**

In ADHD paradigms, psychologists target specific rhythmic components such as the sensorimotor rhythm (SMR) or the theta/beta ratio (TBR).19 DWT allows for the decomposition of EEG into these sub-bands with high temporal precision.21 Research utilizing Daubechies-6 wavelets at level 9 has demonstrated that localized features in the wavelet domain can classify ADHD states with over 78% accuracy by analyzing the energy decay (spectral slope) of coefficients.17

| Wavelet Family | Characteristics | Clinical Utility |
| :---- | :---- | :---- |
| **Daubechies (db)** | Asymmetric, orthogonal | Standard for spectral slope analysis in ADHD 17 |
| **Symlets (sym)** | More symmetric than Daubechies | Recommended for EEG artifact removal (sym5) 23 |
| **Coiflets (coif)** | Higher vanishing moments | Used in hybrid EOG removal algorithms (coif5) 25 |
| **Morlet** | Complex-valued | Ideal for CWT-based phase synchrony analysis 21 |

### **Engineering Implementation: Android NDK and SIMD**

To prevent the performance degradation associated with the Java/Kotlin runtime, wavelet processing must be offloaded to the Android Native Development Kit (NDK).12

1. **C++ Native Layer:** The implementation of Mallat's pyramidal algorithm in C++11 enables deterministic memory management and high-speed execution.27  
2. **SIMD (Single Instruction, Multiple Data):** Developers should leverage ARM Neon intrinsics to parallelize the convolution operations within the wavelet filter bank.12 This is particularly critical when processing high-density EEG (e.g., 64 channels) where the computational load scales linearly with the number of electrodes.29  
3. **Stationary Wavelet Transform (SWT):** While more computationally expensive than DWT due to its redundant nature, the SWT is shift-invariant and does not suffer from aliasing caused by down-sampling.14 For clinical seizure detection or fine-grained burst analysis, SWT provides a superior signal-to-noise ratio (SNR).14

## **Methodology 2: Infinite Impulse Response (IIR) Filters (The Speed King)**

For neurofeedback applications that require the feedback to feel like an instantaneous extension of the user's proprioceptive system—analogous to a bio-mechanical limb—IIR filters are the optimal choice.31 Known as the "Speed King" of DSP, IIR filters provide a computationally efficient means to isolate rhythmic activity with minimal mathematical overhead.32

### **Biquad Architectures and Recursive Efficiency**

IIR filters are recursive, using both input and output feedback to achieve desired frequency responses with very few coefficients.32 In mobile neurofeedback, they are implemented as cascaded "biquads" or second-order sections (SOS).31 The transfer function ![][image12] for a biquad is:

![][image13]  
The primary advantage is that a 12th-order Butterworth bandpass filter can be implemented as a series of 6 biquads, requiring significantly less processing power than a comparable Finite Impulse Response (FIR) filter.31 This makes IIR filters the "lightest" math option for resource-constrained wearable devices.34

### **Phase Shift and Waveform Distortion**

The recursive nature of IIR filters introduces non-linear phase response.36 Frequencies near the cutoff frequency lead or lag the phase of the raw signal differently than frequencies further away.37 In neurofeedback, this means a reward may be triggered 10 milliseconds after the target brainwave, but the actual morphology of the wave is slightly warped.32 For tasks involving phase-dependent stimulation, this distortion can cause misinterpretation of the underlying timing information.37

### **Engineering Mitigation Strategies**

1. **Circular Buffering:** The application of circular buffering algorithms in the native C++ layer allows for the manipulation of phase angles within the 0–180° range, compensating for acoustic or visual delays in the feedback hardware.36  
2. **Coefficient Feathering:** When adjusting filter parameters (e.g., changing the alpha band center frequency) in real-time, developers must use linear interpolation of coefficients to prevent transients and distortions in the output signal.39  
3. **Linear-Phase IIR:** Newer techniques involve cascading a prototype IIR filter with shaping all-pass filters (APFs) to achieve an almost linear phase response over the passband while maintaining reduced complexity compared to FIR designs.40

| Platform | Recommended IIR Implementation | Library Resources |
| :---- | :---- | :---- |
| **Android** | NDK-based C++ templates | iir1 library (Butterworth/Chebyshev) 41 |
| **iOS** | Accelerate vDSP Biquads | vDSP\_biquad\_create\_setup / vDSP\_biquad\_process 43 |
| **FPGA** | Parallel Direct Form II | Xilinx System Generator (XSG) 44 |

## **Methodology 3: Hilbert Transform (The Phase Specialist)**

For applications prioritizing spiritual, meditative, or mindfulness outcomes, the Hilbert Transform is the definitive methodology.46 If the developer intends for a sound to rise and fall in perfect "breathing" sync with the user's Alpha or Theta rhythm, the Hilbert Transform provides the instantaneous phase and amplitude metrics required for such high-fidelity coupling.47

### **The Analytic Signal and Instantaneous Metrics**

The Hilbert Transform ![][image14] of a signal ![][image3] is defined by the principal value of the integral:

![][image15]  
By constructing the analytic signal ![][image16], one can derive the instantaneous amplitude ![][image17] (envelope) and the instantaneous phase ![][image18].48 In meditative applications, this allows for the real-time modulation of visual bars or auditory tones that perfectly track the rising and falling of neural oscillations.46

### **Artifact Sensitivity and the "All-or-Nothing" Risk**

The Hilbert Transform is non-local and highly sensitive to non-stationary transients.9 While excellent for stable rhythmic activity, it is prone to producing "spikes" of fake data if the user moves their eyes or performs muscular actions.10 Furthermore, when target oscillations are absent (SNR is low), the phase values produced by bandpass filtering followed by a Hilbert Transform become meaningless and can introduce spurious results.9

### **Implementation on iOS Accelerate and Android**

Implementation typically involves a frequency-domain approach using Fast Fourier Transforms (FFT).52

* **Stage 1:** Execute a forward FFT on the incoming signal buffer.52  
* **Stage 2:** In the frequency domain, zero the components corresponding to negative frequencies and double the positive frequency components (except for DC and Nyquist).52  
* **Stage 3:** Execute an inverse FFT to return to the time domain, yielding the complex analytic signal.52

On iOS, the vDSP\_DFT\_Execute routines are optimized for this interleaved complex data.52 On Android, developers should utilize vectorized FFT libraries such as PocketFFT or FFTS to maintain real-time performance.56

## **Methodology 4: Autoregressive (AR) Modeling (The Predictor)**

AR modeling represents the vanguard of low-latency neurofeedback by attempting to achieve "negative latency".58 Rather than waiting for complete samples to pass through a causal filter, AR models characterize the historical trends of the signal to "guess" or predict the next few milliseconds of activity.10

### **Mathematical Mechanism of Forward Prediction**

An AR model of order ![][image19] expresses the signal ![][image20] as a linear combination of previous samples 59:

![][image21]  
In real-time closed-loop setups, such as those used for phase-locked visual stimulation, the coefficients ![][image22] are calculated using the Yule-Walker (YW) equations or adaptive Least Mean Square (LMS) algorithms.10 Unlike YW, which assumes stationarity, the LMS approach uses recurrent updates to account for the non-stationary, stochastic nature of EEG.10

### **Efficacy in Pre-movement Intent Detection**

A significant clinical application of AR modeling is the early detection of the Readiness Potential (RP) or Bereitschaftspotential.61 AR-based feature extraction has enabled the detection of braking intentions or motor onset with a "negative latency" of \-384 ms to \-600 ms.62 This allows neurofeedback systems for paralyzed subjects or stroke patients to provide reinforcement *before* the intended movement would have reached clinical visibility.61

### **Computational Load and Mobile CPU Constraints**

AR modeling has a lower computational load than deep learning models, as it relies on basic linear algebra.10 However, it is fundamentally a "guess"; if the brain exhibits sudden unexpected shifts (e.g., a sudden sensory stimulus), the feedback will be erroneous for a split second until the adaptive coefficients converge.10 On mobile CPUs, using the Eigen library for the underlying matrix inversions or the iir1 library for the prediction filter provides a high-performance path for implementation.41

## **Methodology 5: Least Squares Complex-Valued Filtering (LSCF)**

The Least Squares Complex-Valued Filter (LSCF) is widely considered the "Professional Choice" for clinical mobile neurofeedback.66 Derived from the principles of modal analysis and high-order system identification (e.g., PolyMAX), LSCF provides a framework for explicit optimization of the speed-accuracy trade-off in brain rhythm quantification.66

### **Optimal Complex FIR Design**

The LSCF approach utilizes complex-valued finite impulse response (cFIR) filters that perform bandpass filtering and analytic signal reconstruction in a single step.66 This removes the lag introduced by the software filters themselves, which is a major bottleneck in conventional neurofeedback.66

Empirical data from studies involving 10 human participants demonstrated that weighted LSCF algorithms outperformed both standard Fourier-based methods and AR extrapolation in terms of envelope correlation and phase estimation accuracy.66

### **Recruitment and Implementation Complexity**

The primary barrier to using LSCF on mobile devices is its implementation complexity. Finding a mobile developer who possesses the necessary background in complex-valued digital filters is difficult and expensive.66

* **Android Challenges:** The lack of standardized clinical LSCF toolboxes for the NDK environment means developers must often port research-grade MATLAB code to C++ manually, ensuring numerical stability across different mobile ABIs.12  
* **Optimization Requirement:** To maintain low delay, the cFIR weights must be pre-calculated and loaded into high-performance convolution engines that leverage the device's vector processors.28

| Feature | LSCF Performance Metric |
| :---- | :---- |
| **Accuracy** | 75% accuracy at zero latency for alpha episode detection 66 |
| **Speed** | Outperforms STFT and rectification-based methods 66 |
| **Stability** | Suitable for both lowly- and highly-damped neural structures 67 |
| **Lag** | Eliminates secondary filtering phase shifts 66 |

## **Engineering the Mobile Neurofeedback Architecture: Native Development**

To achieve professional-grade performance on mobile devices, developers must move beyond high-level frameworks (e.g., React Native, Flutter) and implement the DSP core in native C/C++.12 This allows for direct memory control, custom allocators, and access to low-level hardware APIs.12

### **Android Native Development (NDK)**

The Android NDK is the standard toolset for performance-critical signal processing.12

* **JNI Integration:** The Java Native Interface (JNI) defines how the managed bytecode (Java/Kotlin) interacts with the native C/C++ binary.12 Developers must follow strict naming conventions (e.g., Java\_package\_class\_methodName) and use extern "C" to prevent name mangling.12  
* **Build Systems:** CMake is the recommended build system for integrating NDK libraries with Android Studio.12 Heavy dependencies, such as FFmpeg or OpenSSL, should be included as prebuilt .so libraries in the jniLibs/ directory to reduce build times.12  
* **CPU Performance:** C++ code can outperform Java by 2–5x in tight DSP loops, which is the difference between a functional and a lagging neurofeedback app.12

### **iOS Accelerate and vDSP**

Apple's Accelerate framework provides the high-performance math engine for iOS.43

* **vDSP Library:** Specifically designed for digital signal processing, vDSP includes optimized routines for FFTs, biquadratic filtering, and vector-scalar arithmetic.43  
* **Energy Efficiency:** By leveraging the CPU's vector processor, Accelerate routines consume less power than equivalent loops in Swift or Objective-C, a critical consideration for wearable integration.43  
* **SIMD and Swift:** While Swift now supports SIMD directly, the Accelerate framework remains the gold standard for large-scale array processing.43 Swift 5.9 allows for direct C++ interoperability, simplifying the integration of a shared cross-platform DSP core.73

## **Online Artifact Rejection: Ensuring Signal Integrity**

In a mobile environment, artifacts from eye blinks (EOG), muscle tension (EMG), and movement are inevitable.60 Psychologists must ensure that the neurofeedback system is rewarding brain activity and not these artifactual components.47

### **Online Recursive ICA (ORICA)**

Independent Component Analysis (ICA) is a standard blind source separation technique used to remove artifacts.47 Standard ICA is non-causal and computationally heavy, but Online Recursive ICA (ORICA) provides an incremental learning rule based on recursive least squares (RLS) whitening.29

* **Mechanism:** ORICA updates its weight matrix ![][image23] with every new sample, allowing it to adapt to the non-stationarity of mobile EEG.11  
* **Implementation:** ORICA is integrated into the Real-time EEG Source-mapping Toolbox (REST) and can be implemented in C++ for mobile use.30

### **Deep Learning and Autoencoders**

Advances in smartphone hardware have enabled the deployment of Deep Neural Networks (DNN) for real-time cleaning.35

* **Deep Autoencoders (DAE):** Models like LSTEEG (LSTM-based) or CNN-based autoencoders can be trained to recognize the "clean" ground truth of an EEG signal and reconstruct it from an artifact-contaminated input.35  
* **TensorFlow Lite:** These models are deployed on Android and iOS using TensorFlow Lite with hardware acceleration delegates (GPU or NPU), providing low-power, single-channel signal cleaning.80

| Artifact Type | Frequency Range | Detection/Removal Strategy |
| :---- | :---- | :---- |
| **Eye Blink (EOG)** | 0–5 Hz (Slow) | ICA/ORICA, Wavelet thresholding (symlet) 23 |
| **Muscle (EMG)** | 20–300 Hz (High) | Passband filtering (1–50 Hz), CCA thresholding 47 |
| **Movement** | Variable | Deep Autoencoder (DAE), Artifact Subspace Reconstruction (ASR) 78 |
| **Line Noise** | 50/60 Hz | IIR Notch filter (Speed King) 47 |

## **Clinical Efficacy and Paradigm Design on Mobile Platforms**

As neurofeedback moves toward mobile AR/VR paradigms, the complexity of the feedback stimulus becomes a significant moderator of clinical success.84

### **Augmented Reality (AR) Gamification**

The integration of AR with neurofeedback training (NFT) provides immersive, high-engagement environments that increase motivation and adherence.86 For children with Autism Spectrum Disorder (ASD), games like "Eggly" use Mu rhythm suppression to reward social attention.2 AR allowsthe patient to see their real-world environment while task-relevant alerts are overlaid, reducing the "cybersickness" and anxiety associated with fully virtual environments (VR).87

### **Standardized Reporting and the CRED-NF Checklist**

To ensure that mobile neurofeedback results are replicable and clinically sound, developers and researchers should adhere to the "Consensus on the Reporting and Experimental Design of Clinical and Cognitive-Behavioral Neurofeedback Studies" (CRED-NF) checklist.3 Key factors include:

1. **Target Oscillations:** Explicitly defining the frequency bands (e.g., Alpha/Theta or TBR) and the logic for their selection.3  
2. **Pre-Training Rehearsal:** Including a "no-feedback run" to allow participants to familiarize themselves with the mental imagery task, which has been shown to improve modulation acquisition.89  
3. **Thresholding Optimization:** Using numerical optimization techniques to determine the optimal reward thresholds, ensuring a balanced success rate for the trainee.90

## **Synthesis: An Actionable Implementation Roadmap**

For the psychological and technical team developing a mobile neurofeedback platform, the choice of methodology must be driven by the specific clinical goal.

### **Scenario A: ADHD Attention Training (Wavelet-IIR Hybrid)**

For ADHD focus-state detection, a hybrid pipeline is recommended.

* **IIR King:** Use a lightweight IIR bandpass filter (NDK implementation) for continuous, high-speed power estimation.31  
* **Wavelet Specialist:** Run a concurrent DWT-based burst detector to identify the "packets" of focused activity, triggering larger rewards when a focused state is sustained.13

### **Scenario B: Deep Mindfulness and Meditation (Hilbert Transform)**

For spiritual apps requiring Alpha-sync music, the Hilbert Transform is the standard.

* **Artifact Safeguard:** Mandatory ORICA or DAE preprocessing must be implemented to prevent eye blinks from hijacking the feedback audio.30  
* **vDSP Path:** On iPhone, use the Accelerate framework's complex FFTs to maintain a "breathing" sync with the user's brain rhythm.52

### **Scenario C: High-Precision Motor Rehab (AR Modeling)**

For stroke recovery apps where detecting "intent to move" is vital, AR modeling provides the edge.

* **Negative Latency:** Implement an adaptive LMS-based linear predictor to deliver feedback 100-200 ms *before* a traditional filter would react, maximizing the operant reinforcement of the motor cortex.10

### **The Engineering Conclusion**

Mobile neurofeedback is no longer a theoretical pursuit but a high-performance engineering reality. By utilizing native C++ shared cores, leveraging Android NDK and iOS Accelerate frameworks, and implementing recursive artifact rejection, developers can deliver clinical-grade interventions that address the critical needs of populations with ADHD, epilepsy, and cognitive impairments.2 The integration of these five frameworks allows for the creation of nuanced, individualized training experiences that are ecologically valid and robust to the challenges of mobile neuroimaging.7

#### **Works cited**

1. NFBLab—A Versatile Software for Neurofeedback and Brain-Computer Interface Research \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC6311652/](https://pmc.ncbi.nlm.nih.gov/articles/PMC6311652/)  
2. Eggly: Designing Mobile Augmented Reality Neurofeedback Training Games for Children with Autism Spectrum Disorder \- Jian Zhao, accessed February 17, 2026, [https://www.jeffjianzhao.com/papers/eggly.pdf](https://www.jeffjianzhao.com/papers/eggly.pdf)  
3. Systematic review and meta-analysis of the relationships between real-time neurofeedback training parameters and acquisition of neural modulation \- Frontiers, accessed February 17, 2026, [https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2025.1652607/full](https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2025.1652607/full)  
4. HSE neuroscientists use neural network to enhance neurofeedback technology | EurekAlert\!, accessed February 17, 2026, [https://www.eurekalert.org/news-releases/1004538](https://www.eurekalert.org/news-releases/1004538)  
5. Enhancing mobile EEG: Software development and performance insights of the DreamMachine \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC12448038/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12448038/)  
6. Enhancing Mobile EEG: Software Development and Performance Insights of the DreamMachine \- Preprints.org, accessed February 17, 2026, [https://www.preprints.org/manuscript/202501.0503](https://www.preprints.org/manuscript/202501.0503)  
7. Eggly: Designing Mobile Augmented Reality Neurofeedback Training Games for Children with Autism Spectrum Disorder \- arXiv, accessed February 17, 2026, [https://arxiv.org/html/2503.04984v1](https://arxiv.org/html/2503.04984v1)  
8. EEG Recording and Online Signal Processing on Android: A Multiapp Framework for Brain-Computer Interfaces on Smartphone \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC5733949/](https://pmc.ncbi.nlm.nih.gov/articles/PMC5733949/)  
9. The shaky ground truth of real-time phase estimation \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC7284312/](https://pmc.ncbi.nlm.nih.gov/articles/PMC7284312/)  
10. Real-Time Implementation of EEG Oscillatory Phase-Informed ..., accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC7828009/](https://pmc.ncbi.nlm.nih.gov/articles/PMC7828009/)  
11. goodshawn12/orica: Online Recursive Independent Component Analysis \- GitHub, accessed February 17, 2026, [https://github.com/goodshawn12/orica](https://github.com/goodshawn12/orica)  
12. Unlocking the Power of C++ on Android: A Deep Dive into the NDK \- Medium, accessed February 17, 2026, [https://medium.com/@Max\_Sir/unlocking-the-power-of-c-on-android-a-deep-dive-into-the-ndk-4fd2d7dbbd51](https://medium.com/@Max_Sir/unlocking-the-power-of-c-on-android-a-deep-dive-into-the-ndk-4fd2d7dbbd51)  
13. A high-performance seizure detection algorithm based on Discrete Wavelet Transform (DWT) and EEG | PLOS One \- Research journals, accessed February 17, 2026, [https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0173138](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0173138)  
14. Wavelet Transform for Real-Time Detection of Action Potentials in Neural Signals \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC3139942/](https://pmc.ncbi.nlm.nih.gov/articles/PMC3139942/)  
15. Wavelet Correlation of Non-stationary Bursts of EEG \- SciTePress, accessed February 17, 2026, [https://www.scitepress.org/Papers/2021/101967/101967.pdf](https://www.scitepress.org/Papers/2021/101967/101967.pdf)  
16. Designing a Model to Detect Beta Burst in EEG Using Nonlinear Dynamic Features Based on Machine Learning \- bioRxiv.org, accessed February 17, 2026, [https://www.biorxiv.org/content/10.1101/2025.10.13.682006v1.full.pdf](https://www.biorxiv.org/content/10.1101/2025.10.13.682006v1.full.pdf)  
17. Wavelet-based approach for diagnosing attention deficit hyperactivity disorder (ADHD) \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC9763347/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9763347/)  
18. Development of Real-Time EEG Application on an Ultra-Low- Power DSP, accessed February 17, 2026, [https://www.isip.uni-luebeck.de/fileadmin/files/publications/EEG\_DWT.pdf](https://www.isip.uni-luebeck.de/fileadmin/files/publications/EEG_DWT.pdf)  
19. Effects of Mobile Neurofeedback on Theta–Gamma Coupling and Clinical Outcomes in Children with ADHD \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC12683163/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12683163/)  
20. Advanced machine learning techniques reveal multidimensional EEG abnormalities in children with ADHD \- Semantic Scholar, accessed February 17, 2026, [https://pdfs.semanticscholar.org/2f65/788f2993716e879395f6d73f8306be983701.pdf](https://pdfs.semanticscholar.org/2f65/788f2993716e879395f6d73f8306be983701.pdf)  
21. Wavelet Transform as a Helping Tool During EEG Analysis in Children with Epilepsy \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC8443131/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8443131/)  
22. (PDF) Wavelet-based approach for diagnosing attention deficit hyperactivity disorder (ADHD) \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/366412581\_Wavelet-based\_approach\_for\_diagnosing\_attention\_deficit\_hyperactivity\_disorder\_ADHD](https://www.researchgate.net/publication/366412581_Wavelet-based_approach_for_diagnosing_attention_deficit_hyperactivity_disorder_ADHD)  
23. Adaptive single-channel EEG artifact removal with applications to clinical monitoring \- IEEE Xplore, accessed February 17, 2026, [https://ieeexplore.ieee.org/iel7/7333/4359219/09694664.pdf](https://ieeexplore.ieee.org/iel7/7333/4359219/09694664.pdf)  
24. Adaptive single-channel EEG artifact removal with applications to clinical monitoring, accessed February 17, 2026, [https://www.medrxiv.org/content/10.1101/2021.10.19.21265197.full](https://www.medrxiv.org/content/10.1101/2021.10.19.21265197.full)  
25. Real-Time Hybrid Ocular Artifact Detection and Removal for Single Channel EEG \- The University of Memphis, accessed February 17, 2026, [https://www.memphis.edu/esarp/pdfs/2015c\_eit\_charvi.pdf](https://www.memphis.edu/esarp/pdfs/2015c_eit_charvi.pdf)  
26. An ADHD Diagnostic Interface Based on EEG Spectrograms and Deep Learning Techniques \- arXiv, accessed February 17, 2026, [https://arxiv.org/html/2412.02695v1](https://arxiv.org/html/2412.02695v1)  
27. A library for online estimation of the Continuous Wavelet Transform \- GitHub, accessed February 17, 2026, [https://github.com/ircam-ismm/wavelet](https://github.com/ircam-ismm/wavelet)  
28. Architecture of the HexagonTM 680 DSP for Mobile Imaging and Computer Vision \- Hot Chips, accessed February 17, 2026, [https://old.hotchips.org/wp-content/uploads/hc\_archives/hc27/HC27.24-Monday-Epub/HC27.24.20-Multimedia-Epub/HC27.24.211-Hexagon680-Codrescu-Qualcomm.pdf](https://old.hotchips.org/wp-content/uploads/hc_archives/hc27/HC27.24-Monday-Epub/HC27.24.20-Multimedia-Epub/HC27.24.211-Hexagon680-Codrescu-Qualcomm.pdf)  
29. Real-Time Adaptive EEG Source Separation Using Online Recursive Independent Component Analysis \- PubMed, accessed February 17, 2026, [https://pubmed.ncbi.nlm.nih.gov/26685257/](https://pubmed.ncbi.nlm.nih.gov/26685257/)  
30. Real-time Adaptive EEG Source Separation using Online Recursive Independent Component Analysis \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC4824543/](https://pmc.ncbi.nlm.nih.gov/articles/PMC4824543/)  
31. Staging: FIR vs IIR filtering \- miniDSP, accessed February 17, 2026, [https://www.minidsp.com/applications/dsp-basics/429-staging-fir-vs-iir](https://www.minidsp.com/applications/dsp-basics/429-staging-fir-vs-iir)  
32. FIR vs IIR Filters: Understanding Digital Filters for Biomedical Applications \- Medium, accessed February 17, 2026, [https://medium.com/@anurpat05/fir-vs-iir-filters-understanding-digital-filters-for-biomedical-applications-016922423586](https://medium.com/@anurpat05/fir-vs-iir-filters-understanding-digital-filters-for-biomedical-applications-016922423586)  
33. Real-Time IIR Filter Design Guide | PDF \- Scribd, accessed February 17, 2026, [https://www.scribd.com/document/70288914/Real-Time-Implementation-of-IIR-Filters](https://www.scribd.com/document/70288914/Real-Time-Implementation-of-IIR-Filters)  
34. The Analysis and Comparison of LMS-Based Filtering Techniques for EEG Signals \- Seventh Sense Research Group, accessed February 17, 2026, [https://www.internationaljournalssrg.org/IJECE/2024/Volume11-Issue8/IJECE-V11I8P113.pdf](https://www.internationaljournalssrg.org/IJECE/2024/Volume11-Issue8/IJECE-V11I8P113.pdf)  
35. An Epileptic EEG Detection Method Based on Data Augmentation and Lightweight Neural Network \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC10697289/](https://pmc.ncbi.nlm.nih.gov/articles/PMC10697289/)  
36. An Innovative Embedded Processor-Based Signal Phase Shifter Algorithm \- Koya University Eprints, accessed February 17, 2026, [https://eprints.koyauniversity.org/466/1/ARO.11358.VOL12.NO1.2024.ISSUE22-PP19-28.pdf](https://eprints.koyauniversity.org/466/1/ARO.11358.VOL12.NO1.2024.ISSUE22-PP19-28.pdf)  
37. Filter-Based Phase Shifts Distort Neuronal Timing Information \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC5952323/](https://pmc.ncbi.nlm.nih.gov/articles/PMC5952323/)  
38. EE 445S Real-Time DSP Lab: Lab \#3 Digital Filters \- The University of Texas at Austin, accessed February 17, 2026, [https://users.ece.utexas.edu/\~bevans/courses/rtdsp/lectures/laboratory/c6748winDSK/lab3/index.html](https://users.ece.utexas.edu/~bevans/courses/rtdsp/lectures/laboratory/c6748winDSK/lab3/index.html)  
39. Changing IIR coefficients in real time : r/DSP \- Reddit, accessed February 17, 2026, [https://www.reddit.com/r/DSP/comments/1fu8hir/changing\_iir\_coefficients\_in\_real\_time/](https://www.reddit.com/r/DSP/comments/1fu8hir/changing_iir_coefficients_in_real_time/)  
40. Tips & Tricks, accessed February 17, 2026, [https://read.nxtbook.com/ieee/signal\_processing/signal\_processing\_nov\_2023/tips\_tricks.html](https://read.nxtbook.com/ieee/signal_processing/signal_processing_nov_2023/tips_tricks.html)  
41. iir1: DSP IIR Realtime C++ filter library \- GitHub Pages, accessed February 17, 2026, [https://berndporr.github.io/iir1/](https://berndporr.github.io/iir1/)  
42. berndporr/iir1: DSP IIR realtime filter library written in C++ \- GitHub, accessed February 17, 2026, [https://github.com/berndporr/iir1](https://github.com/berndporr/iir1)  
43. Accelerate Overview \- Apple Developer, accessed February 17, 2026, [https://developer.apple.com/accelerate/](https://developer.apple.com/accelerate/)  
44. Optimised Design and Implementation of Band-Pass Filter for Neural Recording System, accessed February 17, 2026, [https://www.researchgate.net/publication/364029368\_Optimised\_Design\_and\_Implementation\_of\_Band-Pass\_Filter\_for\_Neural\_Recording\_System](https://www.researchgate.net/publication/364029368_Optimised_Design_and_Implementation_of_Band-Pass_Filter_for_Neural_Recording_System)  
45. Realization of IIR Digital Filter Structures for ECG Denoising \- IIETA, accessed February 17, 2026, [https://www.iieta.org/download/file/fid/127977](https://www.iieta.org/download/file/fid/127977)  
46. Realtime neurofeedback application based on Hilbert phase estimation \- FieldTrip toolbox, accessed February 17, 2026, [https://www.fieldtriptoolbox.org/example/realtime/ft\_realtime\_hilbert/](https://www.fieldtriptoolbox.org/example/realtime/ft_realtime_hilbert/)  
47. Optimization of Real-Time EEG Artifact Removal and Emotion Estimation for Human-Robot Interaction Applications \- Frontiers, accessed February 17, 2026, [https://www.frontiersin.org/journals/computational-neuroscience/articles/10.3389/fncom.2019.00080/full](https://www.frontiersin.org/journals/computational-neuroscience/articles/10.3389/fncom.2019.00080/full)  
48. Decoding Brain's Electrical Activity: Leveraging Hilbert Transforming Techniques for EEG Analysis \- Crimson Publishers, accessed February 17, 2026, [https://crimsonpublishers.com/cojec/pdf/COJEC.000552.pdf](https://crimsonpublishers.com/cojec/pdf/COJEC.000552.pdf)  
49. Comparison of Hilbert and wavelet methods for the analysis of neuronal synchrony | Request PDF \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/283917917\_Comparison\_of\_Hilbert\_and\_wavelet\_methods\_for\_the\_analysis\_of\_neuronal\_synchrony](https://www.researchgate.net/publication/283917917_Comparison_of_Hilbert_and_wavelet_methods_for_the_analysis_of_neuronal_synchrony)  
50. Circulant Singular Spectrum Analysis and Discrete Wavelet Transform for Automated Removal of EOG Artifacts from EEG Signals \- MDPI, accessed February 17, 2026, [https://www.mdpi.com/1424-8220/23/3/1235](https://www.mdpi.com/1424-8220/23/3/1235)  
51. A state space modeling approach to real- time phase estimation \- eLife, accessed February 17, 2026, [https://elifesciences.org/articles/68803.pdf](https://elifesciences.org/articles/68803.pdf)  
52. Hilbert Transform (Analytical Signal) using Apple's Accelerate Framework? \- Stack Overflow, accessed February 17, 2026, [https://stackoverflow.com/questions/21893481/hilbert-transform-analytical-signal-using-apples-accelerate-framework](https://stackoverflow.com/questions/21893481/hilbert-transform-analytical-signal-using-apples-accelerate-framework)  
53. Digital Signal Processing in Swift | by Ashish Patil \- Medium, accessed February 17, 2026, [https://medium.com/@sheeshnator4000/digital-signal-processing-in-swift-2d91270ef17a](https://medium.com/@sheeshnator4000/digital-signal-processing-in-swift-2d91270ef17a)  
54. Fast Fourier transforms | Apple Developer Documentation, accessed February 17, 2026, [https://developer.apple.com/documentation/accelerate/fast-fourier-transforms](https://developer.apple.com/documentation/accelerate/fast-fourier-transforms)  
55. andrej5elin/accelerate\_fft: A simple fft using apple's accelerate (vDSP) library. \- GitHub, accessed February 17, 2026, [https://github.com/andrej5elin/accelerate\_fft](https://github.com/andrej5elin/accelerate_fft)  
56. Juce FFT vs FFTW benchmarking?, accessed February 17, 2026, [https://forum.juce.com/t/juce-fft-vs-fftw-benchmarking/18787](https://forum.juce.com/t/juce-fft-vs-fftw-benchmarking/18787)  
57. project-gemmi/benchmarking-fft: choosing FFT library... \- GitHub, accessed February 17, 2026, [https://github.com/project-gemmi/benchmarking-fft](https://github.com/project-gemmi/benchmarking-fft)  
58. Towards Zero-Latency Neurofeedback \- bioRxiv, accessed February 17, 2026, [https://www.biorxiv.org/content/10.1101/424846v1](https://www.biorxiv.org/content/10.1101/424846v1)  
59. Deep learning approaches for EEG-based healthcare applications: a comprehensive review, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC12876152/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12876152/)  
60. EEG artifact removal – State-of-the-art and guidelines \- ADDI, accessed February 17, 2026, [https://addi.ehu.es/bitstream/handle/10810/71401/3\_EEG\_Artifact\_Removal.pdf?sequence=3\&isAllowed=y](https://addi.ehu.es/bitstream/handle/10810/71401/3_EEG_Artifact_Removal.pdf?sequence=3&isAllowed=y)  
61. Comparison of beamformers for EEG source signal reconstruction \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/265129844\_Comparison\_of\_beamformers\_for\_EEG\_source\_signal\_reconstruction](https://www.researchgate.net/publication/265129844_Comparison_of_beamformers_for_EEG_source_signal_reconstruction)  
62. A robust beamforming approach for early detection of readiness potential with application to brain-computer interface systems \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/320113705\_A\_robust\_beamforming\_approach\_for\_early\_detection\_of\_readiness\_potential\_with\_application\_to\_brain-computer\_interface\_systems](https://www.researchgate.net/publication/320113705_A_robust_beamforming_approach_for_early_detection_of_readiness_potential_with_application_to_brain-computer_interface_systems)  
63. A new method for accurate detection of movement intention from single channel EEG for online BCI \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/354044297\_A\_new\_method\_for\_accurate\_detection\_of\_movement\_intention\_from\_single\_channel\_EEG\_for\_online\_BCI](https://www.researchgate.net/publication/354044297_A_new_method_for_accurate_detection_of_movement_intention_from_single_channel_EEG_for_online_BCI)  
64. Floating Point versus Fixed point Tradeoffs in FPGA Implementations of QR Decomposition Algorithm \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/336133904\_Floating\_Point\_versus\_Fixed\_point\_Tradeoffs\_in\_FPGA\_Implementations\_of\_QR\_Decomposition\_Algorithm](https://www.researchgate.net/publication/336133904_Floating_Point_versus_Fixed_point_Tradeoffs_in_FPGA_Implementations_of_QR_Decomposition_Algorithm)  
65. OpenCV vs. Armadillo vs. Eigen on Linux revisited \- Nghia Ho, accessed February 17, 2026, [https://nghiaho.com/?p=954](https://nghiaho.com/?p=954)  
66. Digital filters for low-latency quantification of brain rhythms in real time \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/340642512\_Digital\_filters\_for\_low-latency\_quantification\_of\_brain\_rhythms\_in\_real\_time](https://www.researchgate.net/publication/340642512_Digital_filters_for_low-latency_quantification_of_brain_rhythms_in_real_time)  
67. Modernization of the Polynomial Series Method for Modal Test Data Processing, accessed February 17, 2026, [https://www.researchgate.net/publication/400067339\_Modernization\_of\_the\_Polynomial\_Series\_Method\_for\_Modal\_Test\_Data\_Processing](https://www.researchgate.net/publication/400067339_Modernization_of_the_Polynomial_Series_Method_for_Modal_Test_Data_Processing)  
68. Digital filters for low-latency quantification of brain rhythms in real time \- PubMed, accessed February 17, 2026, [https://pubmed.ncbi.nlm.nih.gov/32289760/](https://pubmed.ncbi.nlm.nih.gov/32289760/)  
69. Android NDK \- Android Developers, accessed February 17, 2026, [https://developer.android.com/ndk](https://developer.android.com/ndk)  
70. Adding NDK to an existing Android app and using C++ to log \- DEV Community, accessed February 17, 2026, [https://dev.to/theplebdev/adding-ndk-to-an-existing-android-app-and-using-c-to-log-525d](https://dev.to/theplebdev/adding-ndk-to-an-existing-android-app-and-using-c-to-log-525d)  
71. Add C and C++ code to your project | Android Studio, accessed February 17, 2026, [https://developer.android.com/studio/projects/add-native-code](https://developer.android.com/studio/projects/add-native-code)  
72. Boost Performance by Over 100x Using the Accelerate Framework, accessed February 17, 2026, [https://getstream.io/blog/accelerate-framework/](https://getstream.io/blog/accelerate-framework/)  
73. Bridging to C++ Code from Swift (iOS) and Kotlin (Android) \- ROONIQ, accessed February 17, 2026, [https://www.rooniq.com/blog/bridging-to-c-code-from-swift-ios-and-kotlin-android](https://www.rooniq.com/blog/bridging-to-c-code-from-swift-ios-and-kotlin-android)  
74. EEG Artifact Detection and Correction with Deep Autoencoders \- arXiv, accessed February 17, 2026, [https://arxiv.org/html/2502.08686v1](https://arxiv.org/html/2502.08686v1)  
75. Artifact detection and localization in single-channel mobile EEG for sleep research using deep learning and attention mechanisms \- arXiv, accessed February 17, 2026, [https://arxiv.org/html/2504.08469v2](https://arxiv.org/html/2504.08469v2)  
76. Optimizing spatial specificity and signal quality in fNIRS: an overview of potential challenges and possible options for improving the reliability of real-time applications \- Frontiers, accessed February 17, 2026, [https://www.frontiersin.org/journals/neuroergonomics/articles/10.3389/fnrgo.2024.1286586/full](https://www.frontiersin.org/journals/neuroergonomics/articles/10.3389/fnrgo.2024.1286586/full)  
77. A Systematic Review of Techniques for Artifact Detection and Artifact Category Identification in Electroencephalography from Wearable Devices \- MDPI, accessed February 17, 2026, [https://www.mdpi.com/1424-8220/25/18/5770](https://www.mdpi.com/1424-8220/25/18/5770)  
78. Online Automatic Artifact Rejection using the Real-time EEG Source-mapping Toolbox (REST) \- PubMed, accessed February 17, 2026, [https://pubmed.ncbi.nlm.nih.gov/30440352/](https://pubmed.ncbi.nlm.nih.gov/30440352/)  
79. goodshawn12/REST: Real-time EEG Source-Mapping Toolbox (REST): Online ICA and Source Localization \- GitHub, accessed February 17, 2026, [https://github.com/goodshawn12/REST](https://github.com/goodshawn12/REST)  
80. Deep autoencoder for real-time EEG artifact removal and its Android smartphone implementation \- University of Manchester \- Figshare, accessed February 17, 2026, [https://figshare.manchester.ac.uk/articles/software/Deep\_autoencoder\_for\_real-time\_EEG\_artifact\_removal\_and\_its\_Android\_smartphone\_implementation/23093759](https://figshare.manchester.ac.uk/articles/software/Deep_autoencoder_for_real-time_EEG_artifact_removal_and_its_Android_smartphone_implementation/23093759)  
81. Deep autoencoder for real-time single-channel EEG cleaning and its smartphone implementation using TensorFlow Lite with hardware \- The University of Manchester, accessed February 17, 2026, [https://pure.manchester.ac.uk/ws/portalfiles/portal/309231872/aam.pdf](https://pure.manchester.ac.uk/ws/portalfiles/portal/309231872/aam.pdf)  
82. Run C++ library on Android \- Edge Impulse Documentation, accessed February 17, 2026, [https://docs.edgeimpulse.com/hardware/deployments/run-cpp-android](https://docs.edgeimpulse.com/hardware/deployments/run-cpp-android)  
83. Real-Time EEG Signal Enhancement Using Canonical Correlation Analysis and Gaussian Mixture Clustering \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC5823426/](https://pmc.ncbi.nlm.nih.gov/articles/PMC5823426/)  
84. Systematic review and meta-analysis of the relationships between real-time neurofeedback training parameters and acquisition of neural modulation \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC12426165/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12426165/)  
85. ZenG: AR Neurofeedback for Meditative Mixed Reality | Request PDF \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/333792892\_ZenG\_AR\_Neurofeedback\_for\_Meditative\_Mixed\_Reality](https://www.researchgate.net/publication/333792892_ZenG_AR_Neurofeedback_for_Meditative_Mixed_Reality)  
86. The Role of Machine Learning in AR/VR-Based Cognitive Therapies: A Systematic Review for Mental Health Disorders \- MDPI, accessed February 17, 2026, [https://www.mdpi.com/2079-9292/14/6/1110](https://www.mdpi.com/2079-9292/14/6/1110)  
87. User Experience in Neurofeedback Applications Using AR as Feedback Modality \- MDPI, accessed February 17, 2026, [https://www.mdpi.com/2073-431X/13/5/110](https://www.mdpi.com/2073-431X/13/5/110)  
88. Using Neurofeedback from Steady-State Visual Evoked Potentials to Target Affect-Biased Attention in Augmented Reality \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC9801955/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9801955/)  
89. Predictors of real-time fMRI neurofeedback performance and improvement \- A machine learning mega-analysis \- PubMed, accessed February 17, 2026, [https://pubmed.ncbi.nlm.nih.gov/34048901/](https://pubmed.ncbi.nlm.nih.gov/34048901/)  
90. A Portable Neurofeedback Training System for Attention Improvement Based on High-Performance Edge CNN Accelerator \- ResearchGate, accessed February 17, 2026, [https://www.researchgate.net/publication/393351414\_A\_Portable\_Neurofeedback\_Training\_System\_for\_Attention\_Improvement\_Based\_on\_High-Performance\_Edge\_CNN\_Accelerator](https://www.researchgate.net/publication/393351414_A_Portable_Neurofeedback_Training_System_for_Attention_Improvement_Based_on_High-Performance_Edge_CNN_Accelerator)  
91. How to build a shared C++ library for iOS and Android | by Yuzhou Zhu | SafetyCulture Engineering | Medium, accessed February 17, 2026, [https://medium.com/safetycultureengineering/how-to-build-a-shared-c-library-for-ios-and-android-a3817aba5798](https://medium.com/safetycultureengineering/how-to-build-a-shared-c-library-for-ios-and-android-a3817aba5798)  
92. Real-time neurofeedback to alter interpretations of a naturalistic narrative \- PMC, accessed February 17, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC9451129/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9451129/)

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACsAAAAUCAYAAAAUccS4AAAAuklEQVR4Xu2VIQoCURRFn4iICBZBsU8Wm2DTLFjNugA3MMwGxGZyF67AYDGIuAgX4rn84p8yFpkH/gMn3fJ4/Pu+WSKR+DlzvOEaW6XMJR3c4BO32I1jn2iz2vAdc+zFsU+auMAr7rEfxz5p4BQveMRRHPukjQW+MCtlbvgs3s6cFk9DabiHOT5par+ugO7uykLR3KHiqEAq0sycDimWeMaxhfYn/hI1fWjh3VY5sJrf8wRPX3qwmn6xN64lGV3AEz/CAAAAAElFTkSuQmCC>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACMAAAAUCAYAAAAHpoRMAAAAuUlEQVR4XmNgGAWjYBgARyA+AcQRQMyKJjcggBOIk4D4AhAnAzE3qvTAAFDIgELoDBDXADEfqvTAAGYgdgLiw0DcDcTCqNIDAxiB2ByI9wPxFCCWRJUeGMAOxHVA/ASIVdDk6AaQE3Y+wwAlbJClIMvPMQxglgflHlAuApU7/gyQhEx3AEqYoAQKSqhWDAPkCBDwAeKNQKzHAMk9o2BQAlBOEWeApBtCWIyBxunJAIhnEYl7GWhUCgMAmowZXTBPwpwAAAAASUVORK5CYII=>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACEAAAAYCAYAAAB0kZQKAAACUElEQVR4Xu2WP0iVURjGn9BASYkyClERIoJKioi2HAwVQ0qopahWW9OGBh0uWGMRNShShIJKEEhLgUO6NQhRQxBEQw01tQi2ONjz3Pec+3293u/+447+4Me933m/P+855z3n+4Bd6sd+utc3OhroAbrHB+rBMH2E8kno4ffoWPhfN87SVXrYBzJQovP0mg/USjN9Q6/7QOAEXae9rr2HfqBdrr0mhuhnesQHAnfoH1gyaRrpEs259qrRnL6kT30goPgCbCRUjJ6byI7lK/gcHaT7YDc7Tgdgwx85RL/Qq6k2oTnXyJyiX2GJttOW9EnkDP1Bz7v2/DJbpON0AjbUT+hD+oIu06ZwrhL9GX7TnKYzdIVuh99ZeiV9EiwxJfFfJ9TjB0iKKJ6kudONNbdrSHp0mf6mR8OxJ6seIrrPGr2fbjxIJ5H0VMO1AZs7DfFtejLEhJJQkkrWU64eRExCo5yJHr6JncMdKZVErJesohUxieeuvUCs/FI9KZWEiu0vrCNZFJ0OFeUzOoqkJ0okbq9aHYpFLtBfsGnzqB40lTF2g44k4TzqnDqpRVDgEqya9Q7oo1tIslSCc/RYOBYqOCXRn2qLaBriKHbTadg90nTS73DXq8o/wgpKW/Fd+g22NN/Si8mpeeJwqtcejZJWziv6GvZAj87RaHf4gFaGXkTasIode3Kwh2gb9lRyrZZ/sWurQtPzCfZCqoY2+h47X2w1o++Dx6ju++AWbFct9/1RMbqRVlWl3wcavXewgq0retFNIXsLj7TCdshihbpLgX9C3l+x7SgtvAAAAABJRU5ErkJggg==>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACMAAAAYCAYAAABwZEQ3AAACfUlEQVR4Xu2WTahNURTHl1BEIfKIEpnIZ+mJYkYYoJgQAxMZk4+SwSsMlUhkgoHkowykJOWFDJiYiAGFRAYmBqb8f2/tfd+27nbOvQMjfvXv3L33OWevvdZ/73PN/vP3mSxNiJ0VpkjjY2evMEHbJCuky+YTtbFKuma93dvFQWlt7CyYKz2SFseBBvZIF63PDJGR89KcOJAYI52RhkJ/ZpH0QloX+idKd6Xtob+RBdI5aVwcSCyR3qRrjf3SN/OgIjulZ9ZHudZLB2JnwVHpntU9RdbwBpmZFsaAhb61igXGSivTAL8zx1MfLJSWFmMEQCDHij7ABwPmHiJrGHu2+W4rmSQ9tPA8D1N3Oh9Lp1N/6Rde/i6J38AEH6QtqZ1ZZm7OB9LPdL0kbS1vSlw1zx5ZHGGDeQao3RPphnl2Sr9w8xHpvXkQQCa/WiXNiSa/ZCjzsBVZ22f+AC//bm4siH4huOs2+iD3f0zXSJtfMgRTvWdI+iTNT+3SLzAonSzaTcHMkF5JZ+NAgGDK0o/Aaoel2+ZliecLKyWQNakNTcEQ+A9pdxwIdJUJshmzszlVMXU+X3aENlC2z9Lmoi+DXyj58tTeJW0bHe5wynxHsbM6kIk75s4nyuwXMrLR6t+SXAomjlCe7IV50gXrfj77qlrKWdJN6bX00jyw+9Jh8+M7wss4Q2ovw2tfzHcmpSfTEQJ9bvUt32GqdMX8gGv7kLHzeGHXbjDP9kz7/RAtwX8sPG+YKm3fo5Lp0lNpUxxogayeSOoceDXi+dIGab5l9VL+CT4tGBc/NbLX/A9Qr7AyfIUaV5mg9Hitr78P/cAEh6TVcaACJ36/Zf3H+QUmnWepCD2noQAAAABJRU5ErkJggg==>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAZCAYAAAAIcL+IAAAAx0lEQVR4Xu3RMQtBURjG8VeYKIsYZVHKdidllDJQrMpqsbDJB7iTxcw38AXEcEerMimbbEaTgf/r3HM7mSwmnvp1nee87j1ckX++kTjKaCD1thelhB189BHggrEzIwUcMUEs7Hp4oG2HEljgjKItxdzpKuYor3w8qB+0WIn5kkavug6QDjtpiTnLwBYkjxPmThcNNp2uhju6qGKkZUXMo+2vy2CLGzxMUdcN/TuG2GOJDTo4YI0Zkjpoo4fOiXk7Gt3MOusfzBNijSGBwLzOUwAAAABJRU5ErkJggg==>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAgAAAAZCAYAAAAMhW+1AAAAy0lEQVR4XtXRvwuBQRzH8RPKYCCDZBCDMlvZzBL/hGRmMkl2u8Fksdrt7KQUFpPRQPnx/nruns4tNuVTr0fn83V3eZT6aQJIIOYWkh5ueGLgdH4quKPqFiZdnJBzC0kEcywQ/ay8pLHHEHnUkLIH5PwHDuijiS3qZkDOlws2zBdkorwjVQgzvbDPlwHZ8fuAueDIKuNYYieLIi7KuhAp4IypGTjqT5M2rijLIosNSrrMYI2O8l7g+9HCCmNdyg5B/QM/8ncnEXaL/88LjiombpkggYgAAAAASUVORK5CYII=>

[image7]: <data:image/png;base64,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>

[image8]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA8AAAAYCAYAAAAlBadpAAABJUlEQVR4Xu3TsSsAYRjH8Z+kiKJYFJGk8DcoyWBUbEaLySCDZFDyD0gpGbD5A6RMNpJisTApMVkkA4Xv47n3etydjEp+9am393muu+feO+lPpgnDmEQ/arP9RnRk61IGcIwn7GEOuzjEIA4wmndnqcMSXrCAhq9lDeERtyrc2S7cwCsmYiGkHvsZW+eZwTtWUBMLhexgMW704g7X6IyFimypMO+y/K5rcfObNMtH/IwdxxHeVPEGf0o7bvAgP8sYm71V3hO1pIZ0sbF1jH0MdnQn8uOz0c4xnRracKnqi1PSaPfoiQV7tHX5zGOxEGLj2Fil87V04QoXKn+z9mY35Y+8Wqjl6cMpnrGNKXnzGWYxj5HUXBUboRvj8j/JfoL8TP/zm/kAj68y31zxjSIAAAAASUVORK5CYII=>

[image9]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAYCAYAAAD3Va0xAAAA6klEQVR4Xu3TMWoCURSF4RuwCFpJbIIrsLJIayNkAWksJLiJNO7DUgQhELCwtbKydhFOlSKihWiTmOh/fCgzFxkiFjZz4APnnRne4/I0y3Jp6phjF7NECyVM8Bvr1higoI/PpYc/PPvCwpq6Pu5cl0gRU0QoJ6tD2hZO8+oLnwoWGCLnOj1rXb3eS4120o7a2UcnjCycWCdPTQdbvODRaViYj95JzXE+G7yj68zsVvN584VdOB/dnx/UfGFhTd2/5xPZlffnycKQz83nHiOsUHXdKbryn5b8f32hiQeM8R3r9PsDeX2cJQvZA21eQcXZsucZAAAAAElFTkSuQmCC>

[image10]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACgAAAAYCAYAAACIhL/AAAACfUlEQVR4Xu2WPWgVQRSFTzApREWDMVFU1EoEfwpthBAMxMJCUdMIgoiCCtpYhSiEFEoKUTAI2khIERRRbP0DgwnBUiVViKBia6mgInoOd8c3e9+83fcgJhY58PH2zd2dOTtz7+wAi/q/tJysIx2kxcXKtAr27GrS5GKF0qDtZIkPJNRHnpGbZHM+VKrTZIQ8gI1Zqm7ynfwmL8iyfDgpGTzoGxuQjF3JfuvSBvKZXPWBGpp3g52wWTzkAzU07wY14BeyzQdq6J8bVCHIjAZRJT4k4yh4wMkbVDXuIl2oVLX61T17oragQoMy9oYMkTPZ9Q8yHN9UIm9Q19fIK3KXDJDb5BiZIo/I0r93FxjcRGZIPyp70ElYBdebf1JsUANru9GMjZJfpDeLSbr3I2zvC0oabCb3YNW6JWovyr815Dyq3zQ2uJFcJCvJBHmM/JJqZd7DXiAoaVAGZET5JrOSfovyT3l1C9Uxv8RS6P9s1CbTr5EfU0oaVIdayriD9eQDGss/KWXwKPkJ27KC9pJvsFyMVWjwQNSmztSpOldnWipJS3QK9uY7s7ZYKYOppRxEJaX2k+NZe9LgdtgShGLQ9OvT9pXsJpdJTxY7ATMmI3eytlje4ApY/sVLqcHHyRjs86mqDrmfNKiqvUDewraC5+QImSZPyXXYzGmArbC9Up2Ht47lDWp30EzpIBCk8QbJLHlCDkexpMEgNcanFplqi/4HqW0SNrte3qDMtKK6D0nHK2+k0GC9kjHNsgb28gYb1ZwYVLXr3JY6VC64QZmSuVT+SQtmcB/sU6it6CXsnJjSOfKJvCM7XKxMN2DP3kd9h+Oc1sIq7xKsSBYV9AfdRnQRIDSuMgAAAABJRU5ErkJggg==>

[image11]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACgAAAAYCAYAAACIhL/AAAACSElEQVR4Xu2WTaiMURjHH6F8htKVkK8iRbqxUbLxEYV8bJSysaDYsKBL6ZZkIQs2Siws7MjCxlcalGxJKbEg2Vmykfj9e95z55lz3jEzLrly//VrZs5z5nn/55znOTNmoxpZmgKzYRaMz2KdlL7bB2Oz2G/TcbgHF2BBa6ijtsBleGhu9I9IBrflgz3qtI0aHJ7+bYPqnmWwCSZnsW6UGxwDK2GdNbtaHa45q8NYVFuDS+AZnIV90ICPcDTM6aTcoN6fg8dwFU7BJdgDT+EmTBya7ao1OB9ew4D5qqW98B22p0ldKBrUg3XdaMeuwTfYXcUkzX1npZnC4Di4Ah9gYRjXzn0yP/JcevghK5NHg/PgCEyDJ3DLWo/0Irw1X0BUYVAGZOSGuVlJr/rcML/hc801X9TPDCal/AfCmEyrnOIzkwqDSqijjAm0Kq1Oq+xFdQZ3wVdYG8bWwBfzWszV1qB+apKUTEmVXMl0VJLqU/NV3Or0XHUG645y0JoltdG83pMKg8vNjyA1g7b/AXyGVXASNlSxzbDe3MRdmFSNJ+UGp5rXXzxKlUwDrptfZerqWPuFQe3KYXhufhXch53w0tzEeWsW99Lq/Qk4U41F5QZ1O2in9ocxPW8Q3sAd2BFiUmEwSSuLf3VkZGb4nDQBblv99ZMblJkZVuaQplt9A7Y12K3mmB/bojxgpcFf0bANqh71n69u9SPCoEzU1Z/01wyqOV7BVngE/a3hIR2E9/ACVmSxTkrfVfmoF3qSroNj5qtbnMX+b/0AM9BqXsusWMwAAAAASUVORK5CYII=>

[image12]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACsAAAAYCAYAAABjswTDAAACg0lEQVR4Xu2WzavNQRjHH6G8SxSiRDaysFCkWBCxISlFXnZCKaLI3Un+AKKQEkWSspBSxJWyYCdFIXdlQSzExvv3c+Y39859zvycOffeo9T91KdzzjzzmzNn5pnnjNkw/x+j5WTf2AL689w/hS89J5f4QAvof8UKf+RK+UH+Tvwkd8hp8qH8mcS+yGtyPA9XjJJn5J6krR22y7PWxgpfkL/kah+w0EbsohzhYrBGdlvh6mQYK2/JTT6QY4p8KnvkrP6hBkcsrOo2H7DwRXfkPh9oky3ysRX84AXyo7xhYUtT+Ew7cfp5FstXlo+1wzz5Wi73AQ8rxsqxgh5WusfCyrMDnt3ykZzoAwlT5Vo5qfpMvi/qC/e23ZNdrr2JU/KH3ChnOjdbyFf65LhUWQeT/GphMd7IpfKo3JB2qmAcKkPuXDSI+cqAl+V551urz9cJFg7WCdceIf+uWpjgbLlePpOHLT8hdrbbwrhZBpOvcbK59PEwOXaJba4rUYxTl24NYr4e9AFrna+lk2WiO+UhOdLFUhiHVJnuAxHq63fLn0LaiNXla8lkmdwBudfyW5/y1zQYTH2FmCb84BxMlNVk++NEeT1moeR5yH0qQvrv2AsPcLBy+TpG3pafrbnMpLDq9KN/CpPiIFFl7lfvKfwc4psW/kxS6E8laNpF/j7fWf/7wHu51UJNvCu/JTHeM9A4HnZQgp5buEekrJAnLUxqlfXdP1i5GUm/CLv8xPIlbciYK19ac86zlempZ+VZiLq8XSZfWBivY/Dlx+Xp6v1AiGPgQMcohoL/QC70gULmW0iPOT7QKbhEX7eCW5ODVOHqWXQ9HEo4SPt9Ywt2yXW+cZhO8wdl9oECX3XTsQAAAABJRU5ErkJggg==>

[image13]: <data:image/png;base64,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>

[image14]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEUAAAAYCAYAAACsnTAAAAAERklEQVR4Xu2YT6hVVRTGv7BCKawwtCjQF6VIg4IsKioMLIyoQTQIEnkgGY3SQiWbXNGoBkVEkpRSJv0ZFBFEUETcGoSiAx2UYIQVolDoICrQ0Fo/19nv7bvuPvec97j6Ju+Dj3fv2fuevfa31/rWOU+axjSmGjONVxsvjQOTwAzjFcYL4kDARcbL4sUK/HaOcZ583nkFQb1v/NO4zXhz7/CEwQZeMD4SBwpg7msqz73QuNz4njy259VCHCY8atxjPG08ZXyoZ4aDeS8aP5FnQ0TH+LvxhnB9snjW+KqasySBbPjCeFscyHC38R/jY3EgxwLjd8a35cJsNf4nP6GIO4wnjU/GgQo7jV0Np2xuNO41jsQBuUjE9676D4eM+Er1MVDWvxo3xIGEa40Hjc9p/DTIEER5Jk3K0DEeM14XricMSxRieaNiKUuuNP5gfD0OyEv4e9VnQqMoW+QekBsUWYAoD2TXAGbHyX0sr9EShiXKNcZDxmVxoMKt8hJ4PA5UIIvq4mwUpQTUx4xuCtfvMv6r+kBAkyh40j0V+UxnuUV+bz4nIMbP8kzOcbl8U+vkMS41zlXvbwEHysbj78GERbnE+LU8I8iMHKh/3Lg4XM8xSJT5xk+Nq+XCfyv3MTb4pfGV8alnA+6q9z4Xy0v6HeMfFfn8stxgcyD0EXlGRbQWhbolMzpyIz1sfCvjDrmXdFXeMKAEd8s3Hs1vlrxFX199J+i/5euRFWfkG0z+gbh16T/ITxLSxksdNMX5ocr3H8Pt8hr+S+4ntNXfMrIAgZc6EgLQgj8w/qhyJiHG2uw76Y34lA3ZSfbkqY4osIQmPwFJlLo5S+SH/JJ83Vh+Y+CUcHvSbiSMcfOS+QL84TO5qA+q3C0iEPcXuaGWMEgUGkFTGSdRSh0UkLlr5IdPRi7sHR5HSstS2pKqTYHcaTwhf+AaBMqvq/I6CXWiIDjdsuR5OQaVD2u+KT/EVM61oLZ5mo39PZkv3YB3hzqwGBvtqt93SNGPjPfJhUXg3OieMN6ffSeTWJO1c6SD2159x2B54o3r8Rx1VOXMToJtjAMRg0oHIRCkK198tnG9cVE2J4HT7ao/SNKY8ltlHK0+p1OkK+1SbwehRNg8IuRIglLOxEwJlN518B1iLmV26+7DxnmyLT1BppvAUeM38veLuHFQJwqGekCe+nSZzfJN09Xwoxg83emnwnW8gJe6ffKsfEr98QJE66o/DtBalHvlrfeqOCC/MYHzsLTfuFIeXAl1ogCukQ1pE/F7jtQ2S92D+fyutAagjGm3nXA9obUow8IgUSaKFfKMrDuAOmCeCFpnolMiSlNnaAuE/Vxuzm1BFm2Se14pAwGmj3eeN1Eelr8f4Rmxc0wGmDCly9824H8leE3df+AoO3yNB7foV+cUpC0tFf9pemZpA4Ln9Hn3GQQeBFm3JAi/xdQpq6fV/640jWlMEP8DWpzdoEfWy28AAAAASUVORK5CYII=>

[image15]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAmwAAAAvCAYAAABexpbOAAAFk0lEQVR4Xu3dW6htUxzH8b9cIoTIISfkwSXFw4kityQ6hULpFG+S1DmIXCJRkgd5Qccl5ZZcH5TcSlooCbk86Lx4QC558Egkl//PGMMa67/nXHvttefae829vp/6N+cac66915rr5d+4/IcZAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAGDoDo+TPD73ODmfy47/75jeAR6nxsZA13UfAABA7+3jcZHHDx5bwrVJ7eZxi8eRHg/kts3Dy/ZXdb61Op/WIDa0eM3j0tgIAADQN0rYlETdZdMnbCd6/Gwp8XvVYy+PC/O1ozx2epyeX9+aj9PS590eG1ts8/gwNgIAAPSVEqlpE7aPPF6PjW6/6nx3j4Or18vRvcd67OtxftV+jcf+1Ws5PMTeuV3vfafcBAAA0HerSdj+9jgvNq7Cwx57WvpMp3k86HGxpQRwMLztP+9aStKuy8dNlt5b6G/UiSMAAEBvTZuw7eHxk8cx8cIqnJmPT3gcZKmnTUOhMWHT0Kt64vQZnq/aa/pe+hsAAAC9N23CdobHc5YWHnTt1/A6JmyFet/ei40ZPWwAAKBz9XBebdZJhxKbU2LjBF6xblZ+Fpp3pgUMKgPybW67zIYJoYZHyxy1Ypc1L2bQe5RMAgAArJgSCU3Cj1Q37LHYmGm1paJrSpBe8Pgnx4+jl5f1laU6a13Rs9G8NK02fdPSUKeStEK9aYdUr+V3a55Dp6HQj2Nji0Nt9kkxAADoCSUkL3lcYUsTsIGNFnvVvU/ZsEdJk/GbepLWk5I8JX1rRc9Ez2ES9+SYRNfz8AAAwAak+WMnhDYNUSqxK9Rj9En1er2pvIYStrU2yS4GGlqetGjuETbaiwcAABZcqS+mnqJx9cVUouJmj3MsDdcVWjk5iwn+01CP1J+xcY1cHxuCq2NDAyV9+g3OtjTUKnq2dU03/V7z8rwBAMAa0I4Apb7YHzasLyaDfCw0T0vzwyLtJqBEIrrT47uWeKu6r0s3enwQG3tCW2kdnc8/szR/Tb/NbR7He7xs6TkfmO8BAAAL4vJ8VC+ZhjZLfTEZ5GOh4dDfQpsoYetqrlVZaNAW45QVmE/HC6sQ//8solDCXHyTj2WDepUqUcIGAAAWmOqL1XPTZBBeKxlqmq/W1sOmHqJ6KK+Oeki1K5pv94s1r86cd3pWde+lvkdtYJPPfwMAABtI2dey1BdTIjWuvpiSCCV1N9ho8nC7La1Dth40HKoeq7ivZx/omQ/yuX4D9RI+asPnWn4fAACwYJQk3G3D+mKKcfXFnvH41ONaGyZ12oJJhWrngZKceoixbzT3Tr/FfR5fW1p5KtruShvZz0NSDAAA5kypLzZuReKVHi/GxnXyvTXPseuChoLLfqIAAABzRb08KqrbRIncTfk4D9S7NovePn0/JWxs2A4AAObWubEhU72wWSVrKl1RL1LYZO17mhZK2LredUH/U6VPnrTVzyHTs6q/E/XUAABALymBecjSFln35/MLLK0qbdrrtFDvl4ZEN8cLHVAB4bjjw0pRTw0AAGw46lFTbbf3bbKera0e98bGjjQVCxYlXI+3hD5PE33GWX1OAACANbXN0qrIL2yyhE1DobOqv9blQoaBUU8NAABsAFqNWQrHqqDv9upaG/WCqcTIclSSRKVJjrM0/HqWx7MjdyylBQcaon0kXpgC9dQAAMCGoJ41Vf4XbYbetthA89resHTvrnAtDlHutFRQt0zy176dKkxb/vYl+dhEn2fc/LmVoJYaAABYKFoI8KWlVZwqL7KcugiwEkHt8qCjXFVdAwAAQIe0KfqW2DiGVp0qOdPQ6GEeb1vqpWvrxQMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACAHvoX7S7QM9MlKjQAAAAASUVORK5CYII=>

[image16]: <data:image/png;base64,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>

[image17]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACUAAAAYCAYAAAB9ejRwAAACYUlEQVR4Xu2WTahNURTHl3xEEaIn5SOSwoBSrxQToQwYmGKKASkSGSkZqadEIgaSRMQAKcUtAwMGBoqSASlDpUzIx/93997v3rvuuufc9x6ZvF/9uufudT72WXvvtY/ZOP+HyXKmbwyYLqf6xpEyXx6Xs3ygDTpzUQ76QMBieTv/jooJ8qT8JBe4WGGSPC/3+UAFG+Q96y+zXayV37IcR2yWDYsfMCCfyN2unZc9J4+69lqmyWvyo/wh13eGm3DOI7nfBzKb5Pf861kn38glPlDFDnlaHpO/5bbOcBOy906u8IEMc/GzXOoDYrZ8IXf6QC9I+x250FKK6VR08V75TM5oa5to6Xom8mP51FI2ooVyWV63NJy1HJG78jEZolPR+F/NtsOLnJF35S/5Ul6Se6z74dzTv1TIKktziXoCpVOnhs9IEG8E7YWq+VTg3h8slZ2eUABZFSzZAhOcie4zUjoVZRCq5lOBTtWd01zePy1lxvvAOitxVac4j/P9NR469VWu9oECdeaGXObaSS0pblhrSKGqUxRaCm6voS3UDt8hS6vJUzr1Xs5ra6eSs12wgjzMIzK+Nf9nOhxohYdhRfv7NmFFMG9eyUUuBmTwucVvdNbiIeLlylzh+gsW73XMu67reYMv1po33GhlW3zI0goqcY6vyCk5vl2+lnPz/8Jy+dZSWbgv13SGm5RMR8M/JiiKPDzagljJFFF+I7iWbYbt5q/C0PMVQRnxhbEOivNN693pMcFKYyuh6PbLHPnQ+vv+GjXc/JbFny8eMnpCHs7H/5SN8qBvDNhi8T44zoj4A3tecChnUscqAAAAAElFTkSuQmCC>

[image18]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACIAAAAYCAYAAACfpi8JAAACfUlEQVR4Xu2WS6iOQRjH/3KJkGuklFw2srAQpZxCLguxsJFYu5QikuIsdA7lSJJIolxKIgsbl6ScslEs3UqSUpJsFGv///fMfGaed973vKfYyK9+fefMvO/MM888M98H/OfPM5pO8o0FJtCxvrEtmmS8b0xQABfpMt9RYA69Ez6HzbZgiVH0PN3lOxrooXfRLoMZfXSJbwyspYMoDzqCHqdXkW+H2s/RQ0nbkEyBpV2fnnH0Id3jOwLT6St61neQ5fQNnes76lhMT/nGgLL0ji70HYGl9CfK26qFPUe5L2MknU+P0ZN0Wt7dYSd9Sie69sl0Fj1Iv9OVdAZszJTL9AZsqyro4a30Ne2lD+gR2BbcRF4L14IpY+h+eoV+DervAVQXoxopLaRzTC/Qx3Qq8vqI9XAGtgLdB4OwYizRVB+RjfQjLHsZB+gnuiD8r71XfcTUaQUaXJPEQOoqv6k+IgrkM52XNs6EVbGOVZx4M/KBtLr3sGeHCkT18w31hSwUiGpIB6KLTsAP2OSR9P5QbTyD1YkusaZAtBAVoU5F6dhHilujyLUCdQoVkDIQB9pCv+D3Na5gdFWr8j2xPmKfivQ0LPgUZTtmuIsGVqGqwlW0CuwEbHXr6Qe6ofu0oUDvofolFhelifT+PuSZjhxG+f3OF5tOhVL6iL6AbcclOjt5LrKJvoRlIEUn7DrsfWVtN6p3RcxoaWu7KCMKaBWql1CKrue3dIXvgE2sLfHbEdG7Ohy66mvx9VGHJutHftLasp3egi26llgfbdCWPaGLfEcDytR9tPj9sgbl4qpDA95G+aeAR5k7Crs8h5vFVqyme31jgXV0B/5SEP8evwDLXWgE5FJcZQAAAABJRU5ErkJggg==>

[image19]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAXCAYAAAAyet74AAAA0UlEQVR4XmNgGAXUBHxA7AnEslA+NxC7AbExEDPDFHEC8VQgrgLiZ0DcAcRrgDgaSs8CYlaQQhcgrgZiTSB+C8RzoJpBwBSI30PVMCQAsRkQ+wHxX5ggFNgA8W8gLoIJgNy0hwFiFQtUDESD+CBbQLaBgRIQPwficpgAECgC8RMgns6A0Ay29j8QN0D5jEDcDMRXgFgeKgYGrQwQR58A4tVAfJABYq0EsiIeID4AxFsZIL4VhophAGzuwwrSGCDuiwNiATQ5FAAKeRiOQJMbDAAAPY4is2frKHoAAAAASUVORK5CYII=>

[image20]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACEAAAAYCAYAAAB0kZQKAAAB9UlEQVR4Xu2VPyhGURjGX6HI/z+RwUBSDAzYGAgxWExKJvkzYlEYPkUsJCaDZMCiJMViUBZSymBiIauBomTgeZxzuqdzT76uL4u+p359nfOee87z3vO+9xNJ6vdKBSWgDOQ7sXiyn812YpHEDS7AJhh0YvFE04tgH4w7sUiiiS1JLJMGMOpORlHShNGfmmDlMtgJskAKqAYdINNa5zORC7pBuR6ng0bQA0rNIkteE3lgB0yAaXANVsA82BBVzRl6rWuCv+tgFjyCAXAIhkXt9Qza9VqjkAlmPAda9JiH3INdUAeewKkEh7omusCIqI1fwYmopCiz16QeG4VMFIIZCTKtBy+gX9RrZWa1Oka5JoZADegFH6BVz1OcZxJ8w7ZCJlzxcGbEhT65JoxWwQ0otub6wDtotuaoH03wavglvAQFTszIZyIHnIE9kKbn+MsrPZfgeoxCJrhgTVQhMQtmQyM0RLE7GDPymfC99gpRhRoT1V0LoEjHQibYWp9gSdR98l5NIdEgD6zSY8pnwtSD/drZnm+gSVQiU1YsZKISXIFtcADGwK2o1jwCbcHSb/lMxES1tcmU4r534FhU+9tXEjJBsTP4F8sPlm9sy2eC691CpdhdvGJ3H6+JKPKZiKqkCaOETbBW+E14AMtOLJ7sZxMy8T/1BUR5XCmKc1x0AAAAAElFTkSuQmCC>

[image21]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAmwAAAA2CAYAAAB6H8WdAAAE/ElEQVR4Xu3dT6htUxwH8CVPveL590T+9TxFGfgX0ZM/vUIMvMSAYqCUVzJSCKlXiGRCElIyQPRmL0oMbhg8MVFMlAGJkYwoyZ/1a5/dWW+dP3vf8+fec/l86tfdd+1zz917ncH5tvbaa6cEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAM7km1+25jsq1r9oHAMAK2JvruFzbcj1S7QMAYAUcHPy8LTXBDQCAFfNBrh11IwAAqyHmrb1cNwIAAAAAAAAAAMCCfZLrn1zv1TsqO3Ndn+v3XH/k2nPkbgCA/4dTc51YN1ZOy7W9bpxTBLaoK+odE1yV69u6cQEiFEbFTQ/LdkxaTl+WTk/d7x+vObpuBABW1+e57q0bKy/kuqVunNNrqQlsX9c7poinICza+7keSt0hZxHOScvpy9KXuS6pGyvR9xHaAIAt4s26YYJlhIwrUxPa7qh3bKC+5z+vv4vtZfRlq+8TIgQ2ANhC+gaWZYWMQ6kJbR/XOzZI3/NfpK6+jDA165MeBDYA2MIuy3VsauZq3VC0l4Hl5sHPmGtVh4r690XZlYbz2WadR3ZCrvPT9L/vc/5Xp2ZuV7zm1sH2vKIvr01HHltXX/YNbPHel+c6u2grA1v7ecbl3huL9iCwAcAKiaDw1GD7+1zv5PolDQNBG1huSk2oiZGuCEDxhV5++Y8LGSfn+mFKPTF86VRPpiawrfemgji3h1MzN+ykXF+k0aDT9/zjZoC4AePXNLwRYi2Nvt963ZXrzFwHirZxfVnqE9heSs15hweK9vYz25+a/xPz1SLYxWdb/l+BDQBW1G+p+eIulSNML+Y6ZbB9Z2pGnFpdIWNel6YmtF1Y75gijvfPwXYcayz90TorjYaSrvOPJUSiwu5cTxf7WjFqFSFoXD1bvK61LTUhMUJwq+7LGPl7PA3f561cbxS/j7spJPrqu1zv5jq+aC9DdtxQ0d5McSDXucNdI30DAKyAGGmKEagYiSqVgeXT1ASM0BUyQrxnfPFPqq7lQmoxurUea7m+GWw/mJqRs0n6nP9jaRhqIrDuKfbN6oI0elzj+rLUNcIWISxGC8cpA9uPxfbhNPxsg8AGACskRoRiNGZvGn6ZlyGl3G5Hq0IsVhtzvSLEhK6QMY8Ihh+l6XPQxonLgmuD7b9Scy6v5Lo7NUuAxBy09Zx/GXAiEMUl0teLtll8mOtgrueKtq6+7Aps4adi+5liuwxsPxfbcW5xmbS9I1dgA4AVEyMyEV7iZ4SQUhlYypAQ857KSfddIWNW8X/aeVaziGNsj7sd0dud67PBduh7/uXoW4THRa3NVo80dvVln8AWxr2uDGzl8cd2GYgFNgDYQsrAMk1XyJhV3DRQXnpdhBhJijlg19U7xuh7/ovU1ZcRwsrLl+thWQ8A+A/qG1i6QsYs4rJlzPHqI0aHHq0bp9hRN0zQ9/wXaRl92RLYAICF+Sr1f9TURamZhxY3QgAAsAFi/bbnc52RRu8sbeu8XPenZtmKdmHdffHHAAAsX71+WZ8atxYZAAAAAAAAAAAAzCrWGounKUwST1k4lJa7DAYAAHOKRWQFNgCATXBProtz7cr1amqeCVpWjK4FgQ0AYJPE5dC3B9s70+g6bO3zNwU2AIBNEo+kOpzrvtQ8kF1gAwBYQdvrBgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACW5V8GlasQjQ+6kwAAAABJRU5ErkJggg==>

[image22]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAYCAYAAADzoH0MAAABGElEQVR4Xu3TsUtCURTH8RPWEAoRRo3hoBBICC4FtknQkGBTIDgaoott0VI0OLm0Zv9Be0gNDg2uQlPQFm6NTQ72PZ738vbiYTY1+IMP8s457753ryoyzzw/E8EW9hEN9KYmhR6aKKOLAU6dmdBs4gVnWPBqJYxQ8IfCsog23pBw6vrkd7EtudnGsUweNB7QwTuxxTT6qdddxLyanyoqbuFQ7FVPnNoGXnHt1ELjL3Dg1HIY4gi7aIh9K5e4wcpkVCQttgX/sLT5iA9kcY48isjgXmzRr+hh1NHHLR7Ehp/RQQtLSGLH66+O7wxED2td7Mek0ZvWnGvNhedP0cWexN6ihuXv7emJi53NFfYCvV9HtzXzf+Sf5xOoZSedFHK5PgAAAABJRU5ErkJggg==>

[image23]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABUAAAAYCAYAAAAVibZIAAABTklEQVR4Xu2UMSiFURiGX8UgFpJS1C1SUgZmG6NFmdgtBptIDBSZGGSRMrHapVuGO9zBrgwmk9Fgwfv+3zm37x7//98Mtv+pZ7jfd8/7nXvO6QIV/8EQbdBv5xudo6P0Kek908lsJbCW9O5oX+hlbIXGhi8GdmC95bRBZugDrSX1jFXYQoWnxFB9x9NFd+liUm+xBFuoAE+NviB/4DQ9oT1JvcUC/aLXrqadHNJT/A7tpkew4EJ0MR9oD1XtGHaWCvW9eboNG1xIDL2H3aB+0hmdcL0Y2k8v6Fj4XMgIfaV12CId/mbopQN1YeuhV0oMbcJ2d0WHQ2+KvsMGjtNz2OCODMACFbxPV1wvDnykeyh5QimaXIe9gFva63oxVJd1g5InlKKz0pl9wm7WEwfqXHW+f0K3ewl7g54YeoAOTygP7UJ/MHnM0sG0WFHRzg8rFkcnGBFugAAAAABJRU5ErkJggg==>