![Illustration of an animal call drawn as a waveform and a spectrogram](assets/banner.svg)

# Bioacoustics-Based Cattle Monitoring Platform

Bioacoustics is a field of research that analyzes the vocalizations of animals to predict potential diseases and support informed decisions about their wellness.

This project uses bioacoustics to learn the vocalization patterns of cows and hens for early-stage detection of respiratory diseases such as Bovine Respiratory Disease (BRD) and Avian Influenza.

**Contents:** [Aim](#aim) · [How it works](#how-it-works) · [Audio processing](#audio-processing) · [Models](#models) · [App](#companion-app) · [Demo](#demo-video) · [Tech stack](#tech-stack) · [References](#related-work-and-references)

## Aim

- **For farmers:** regular monitoring data, and a warning when disease is detected from the vocalizations of their cattle.
- **For researchers:** a platform that brings bioacoustics research closer to users, and a data ingestion platform that supports research with more data.

## How It Works

A low-cost computer mounted to the cattle analyzes their vocalizations at regular intervals. It notifies the user of any anomaly and how severe it is.

### System Overview

![System overview: Raspberry Pi devices with microphones send SMS alerts to the farmer and records to Firebase, which syncs with the farmer's app](assets/system-overview.svg)

- **Field device:** a computer such as a Raspberry Pi, mounted to the cattle, records vocalizations with specialized microphones and runs inference in the field.
- **Connectivity:** the 4G/LTE-enabled Raspberry Pi sends SMS alerts to the user and updates the cloud database at regular intervals, maintaining a history for further pattern analysis.
- **Companion app:** farmers register their cattle with a device ID and phone number, then see a detailed history of behaviour along with recordings from abnormal situations.
- **Cloud:** Firebase provides Auth, Cloud Messaging for push notifications, Storage for recordings of anomalies, and Firestore for fast writes.
- **Optional backend:** can take over inference and the SMS service if the field device is underpowered.

### Workflow

![Workflow: the cattle vocalizes, the device records it, inference runs, and distress leads to an SMS, an upload and an optional push notification, while a normal result is recorded in Firestore](assets/workflow.svg)

## Audio Processing

![Audio pipeline: audio file, noise reduction, mel spectrogram, log-mel, normalization, VGG16](assets/audio-pipeline.svg)

1. **Digitize.** Audio from the microphone is converted into a series of samples: numerical values representing the amplitude of the sound wave at different points in time.
2. **Reduce noise.** A noise model created from background noise filters the recordings before they reach the deep learning model.
3. **Convert to a mel spectrogram.** A spectrogram is a visual representation of audio. The mel variant uses the mel scale for the frequency axis instead of a linear scale, because human ears perceive differences in frequency on the mel scale.
4. **Convert to log-mel.** The intensity values in the mel-frequency bands are transformed to a logarithmic scale. This makes the spectrogram more meaningful to analyze and closer to how humans perceive loudness.
5. **Normalize and classify.** The normalized log-mel spectrograms are fed into a VGG16 model with transfer learning, a VGG-based CNN that separates the different classes of vocalization.

## Models

There are currently two models, one for cows and one for hens.

| Model | Accuracy | Detects |
| --- | --- | --- |
| **Cow** | 96% | Distress and normal states (HFC/LFC) |
| **Chicken** | 97% | Healthy, unhealthy and distress states |

![Cow log-mel spectrograms: high-frequency calls and low-frequency calls](assets/spectrograms-cow.png)

![Chicken log-mel spectrograms: healthy, unhealthy and distress](assets/spectrograms-chicken.png)

## Companion App

The app is written in Flutter and connects to Firebase through the FlutterFire packages. It supports localization; Telugu is shown as a proof of concept in the screenshots below.

**Sign-in, alert number and herd status**

![App screens: sign-in, account selection, phone number for alerts, and a home list with a status icon per animal](https://github.com/srikharshashi/cattle-monioring-bioacoustics/assets/37980605/0b5a8309-ec39-4a5e-bfba-1735e12a55b0)

**Adding cattle in Telugu and English, detection history and recording playback**

![App screens: add cattle form in Telugu and English, history of detections, and audio playback](https://github.com/srikharshashi/cattle-monioring-bioacoustics/assets/37980605/7fdbe8b7-6ef9-4198-ac28-d96ec7069157)

## Demo Video

<div align="center">
  <a href="https://www.youtube.com/watch?v=lBWsUVvXhiE"><img src="https://img.youtube.com/vi/lBWsUVvXhiE/0.jpg" alt="Watch the demo video on YouTube"></a>
</div>

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | Flutter |
| Backend services | Flask |
| Database and authentication | Cloud Firestore, Firebase Auth |
| Storage | Firebase Storage |
| Deep learning and audio processing | TensorFlow, Keras, Librosa, SciPy |

## Authors

- [Srikhar Shashi D](https://github.com/shashi007-hub): Team Leader and Flutter Developer
- [Pranav Batchu](https://github.com/batchu-29): Deep Learning and Audio Processing

## Datasets

- [BovineTalk: cattle sounds database (raw data)](https://gitlab.com/is-annazam/bovinetalk/-/tree/main/Cattle%20sounds%20database%20(raw%20data)?ref_type=heads)
- [Mendeley Data: zp4nf2dxbh](https://data.mendeley.com/datasets/zp4nf2dxbh/1)
- [Kaggle: 15-second split chicken distress audio](https://www.kaggle.com/datasets/pcaackdataset/15-sec-splitted-chicken-distress-audio)

## Related Work and References

1. Jung, D.-H.; Kim, N.Y.; Moon, S.H.; Jhin, C.; Kim, H.-J.; Yang, J.-S.; Kim, H.S.; Lee, T.S.; Lee, J.Y.; Park, S.H. *Deep Learning-Based Cattle Vocal Classification Model and Real-Time Livestock Monitoring System with Noise Filtering.* Animals 2021, 11, 357. [doi:10.3390/ani11020357](https://doi.org/10.3390/ani11020357) · [ResearchGate](https://www.researchgate.net/publication/348963235_Deep_Learning-Based_Cattle_Vocal_Classification_Model_and_Real-Time_Livestock_Monitoring_System_with_Noise_Filtering)
2. Stowell, D. *Computational bioacoustics with deep learning: a review and roadmap.* PeerJ 2022, 10:e13152. doi:10.7717/peerj.13152. PMID 35341043. [PMC8944344](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8944344/)
3. Gavojdian, D.; Lazebnik, T.; Mincu, M.; Oren, A.; Nicolae, I.; Zamansky, A. *BovineTalk: Machine Learning for Vocalization Analysis of Dairy Cattle under Negative Affective States.* [arXiv:2307.13994](https://arxiv.org/abs/2307.13994)
4. Defalque, G.A.; et al. *Ingestive Behaviour Activities Based on Bioacoustic Signals in Grazing Cattle.* IJAEIS 2020, 11(4), 69–83. [doi:10.4018/IJAEIS.2020100105](http://doi.org/10.4018/IJAEIS.2020100105) · [ResearchGate](https://www.researchgate.net/publication/345093465_Ingestive_Behaviour_Activities_Based_on_Bioacoustic_Signals_in_Grazing_Cattle)
