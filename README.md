# DERMA MITRA / ANDROID PROTOTYPE

<p align="center"><strong>EXPLORING ACCESSIBLE, MOBILE-FIRST SKIN HEALTH INFORMATION</strong></p>
<p align="center"><code>ANDROID</code> · <code>KOTLIN</code> · <code>MOBILE ML EXPERIMENT</code></p>

Derma Mitra is an Android project exploring how on-device image classification and a guided mobile experience could support access to skin-health information. The repository describes a prototype that combines image capture, a TensorFlow Lite model, multilingual screens, and specialist discovery concepts.

> **Important health notice:** This is an experimental software project, not a medical device or diagnostic service. Model outputs can be wrong and must not be used to diagnose, treat, or rule out a condition. Users should consult a qualified healthcare professional for medical concerns. The repository does not establish clinical validation, regulatory approval, or HIPAA/GDPR compliance.

## What the prototype explores

- Image-based classification across seven skin-lesion categories, as described by the project.
- A multilingual interface concept covering Hindi, English, Urdu, and Gujarati.
- Guided image capture and a result/recommendation flow.
- A specialist-discovery concept for connecting users with dermatology care.
- Android-first interaction design for constrained or low-connectivity contexts.

## Technology

| Layer | Project technologies |
|---|---|
| Mobile app | Kotlin, Android |
| On-device model | TensorFlow Lite / MobileNetV2 (as documented in the project) |
| Data and networking | Room / Retrofit (listed in the original project documentation; verify configuration before extending) |
| UI | Android Material components |

## Screenshots

<p align="center">
  <img src="https://github.com/01neelesh/Derma-Mitra/blob/main/screenshot/splashscreen.png?raw=true" alt="Splash screen" width="180"/>
  <img src="https://github.com/01neelesh/Derma-Mitra/blob/main/screenshot/homepage.png?raw=true" alt="Home screen" width="180"/>
  <img src="https://github.com/01neelesh/Derma-Mitra/blob/main/screenshot/analysisPage.png?raw=true" alt="Analysis flow" width="180"/>
  <img src="https://github.com/01neelesh/Derma-Mitra/blob/main/screenshot/result%20page.png?raw=true" alt="Result screen" width="180"/>
</p>

## Run locally

1. Install Android Studio and the Android SDK required by the project.
2. Clone the repository:

   ```bash
   git clone https://github.com/01neelesh/Derma-Mitra.git
   cd Derma-Mitra
   ```

3. Open the project in Android Studio.
4. Allow Gradle sync to complete.
5. Run on an emulator or compatible Android device.

The exact build requirements are determined by the Gradle configuration in this repository.

## Responsible-use boundaries

- Predictions are not diagnoses.
- Do not use this prototype to make treatment decisions.
- Do not upload identifiable or sensitive patient images to public services.
- No clinical performance, privacy certification, or regulatory approval is claimed here.

## Ideas to investigate next

- Document model provenance, dataset permissions, and evaluation methodology.
- Add clear uncertainty messaging and a safe fallback when the model cannot classify.
- Test accessibility, language quality, and device compatibility.
- Review data storage, consent, and privacy handling before any real-world pilot.

---

Built as an exploration of mobile technology for a real-world problem.