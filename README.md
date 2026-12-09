# Sign-Language-Alphabet-Recognizer
FUNDAMENTALS OF ARTIFICIAL INTELLIGENCE

Group Members:

    Rey Vincent B. Ilosorio
	
	Matt Simon S. Mercado
	
	Sebastian B. Santamaria

# American Sign Language (ASL) Alphabet Recognizer

A real-time computer vision and machine learning application that translates **American Sign Language (ASL)** fingerspelling gestures (A–Z) into readable text using a standard camera.

---

## Introduction

Communication is a fundamental human need, yet individuals who are deaf or hard of hearing often face significant barriers when interacting with people who do not know **American Sign Language (ASL)**. 

The **ASL Alphabet Recognizer** bridges this communication gap by analyzing uploaded screenshots and static images of hand signs and accurately classifying them into the corresponding letters of the ASL manual alphabet. By converting visual handshapes directly into readable text, this project serves as an accessible, automated translation tool that fosters smoother, more inclusive communication and learning.

---

## Key Uses & Applications

* **Image-Based Sign Translation:** Allows users to upload screenshots or photos of ASL hand gestures—from online videos, study materials, or messaging apps—and instantly identify the corresponding letter.
* **ASL Learning & Self-Study Aid:** Helps students, educators, and beginners verify their handshape accuracy by taking a quick screenshot or photo of their sign and checking the model's prediction.
* **Digital Content Accessibility:** Assists in decoding static fingerspelled graphics, educational flashcards, and social media screenshots where captions or text translations are missing.
* **Dataset & Model Benchmarking:** Provides a clean, reliable baseline for testing image classification and computer vision architectures on static ASL alphabet datasets.

---

## Core Advantages

* **No Live Camera Setup Required:** Works directly with existing screenshots and image files, eliminating webcam hardware dependencies, framing hassles, and real-time lighting issues.
* **Fast & Convenient Classification:** Processes uploaded images in seconds to deliver clear, accurate letter predictions without needing continuous video streaming.
* **Low Resource & Hardware Overhead:** Because it evaluates single static frames rather than continuous live video feeds, it requires significantly less processing power and runs smoothly on virtually any standard laptop or device.
* **Scalable Vision Pipeline:** Mastering static image classification across ASL alphabet handshapes builds a strong computer vision foundation that can be extended to batch image processing, mobile photo uploads, or live video feeds in future iterations.

---

## Ethics and AI Audit

### 1. Ethical Considerations

The ASL Alphabet Recognizer was developed as an educational project to demonstrate how artificial intelligence and machine learning can be used to recognize static ASL alphabet handshapes. Ethical considerations are important because the system processes images of people's hands and produces predictions that users may rely on.

**Privacy and Data Protection**

Users should only upload images that they have permission to use. Images may contain identifiable details, so users should avoid uploading photographs of other people without their consent. Users should also be informed about how image data is handled by the application.

**Fairness and Representation**

Recognition performance may differ depending on hand shapes, skin tones, lighting conditions, image backgrounds, camera quality, and signing styles. The training dataset may not represent every user equally. Testing with more diverse images can help identify limitations and improve fairness.

**Transparency and Accuracy**

The application provides a predicted alphabet letter, but predictions are not guaranteed to be correct. Users should understand that the system is an educational image-recognition tool and not a certified sign language interpreter. ASL includes grammar, movement, facial expressions, and context, which cannot be fully represented by recognizing isolated alphabet handshapes.

**Accessibility and Respect**

The project is intended to support ASL learning and accessibility. It should be treated as a learning aid rather than a replacement for Deaf people, ASL teachers, or qualified interpreters.

### 2. AI Assistance Disclosure

ChatGPT and Claude AI were used as development assistants during the creation of this project. They helped with coding assistance, troubleshooting errors, explaining programming concepts, and improving the project documentation.

AI-generated suggestions were reviewed and adapted during development. However, the project developers remain responsible for understanding the implementation, checking the code, validating the model's results, and ensuring that the final system works as intended.

### 3. AI Audit

| Audit Area | Review and Considerations |
|---|---|
| Purpose | Recognizes uploaded images of ASL alphabet handshapes for educational purposes. |
| Data | Uses an ASL alphabet image dataset for model training and evaluation. |
| Privacy | Users should only upload images they have permission to use. |
| Fairness and Bias | Performance may vary depending on hand appearance, lighting, image quality, and dataset representation. |
| Reliability | Incorrect predictions may occur, especially with unfamiliar images or poor image quality. |
| Transparency | The system displays predicted letters, which should be treated as model predictions rather than guaranteed results. |
| Human Oversight | Developers must review AI-generated code and validate the model's performance. |
| AI Tool Usage | ChatGPT and Claude AI assisted with coding, debugging, explanations, and documentation. |

### 4. Limitations and Risks

- The system recognizes individual alphabet handshapes and does not translate complete ASL sentences or conversations.
- Recognition is limited to the classes represented in the training dataset.
- Static image recognition cannot fully identify signs that require movement.
- Predictions may be affected by lighting, hand positioning, background, and image quality.
- The model may produce incorrect results when presented with unfamiliar images.
- A confidence score does not guarantee that a prediction is correct.

### 5. Ethical Recommendations

1. Use images only with the permission of the people shown.
2. Inform users about how their uploaded images are processed and stored.
3. Test the model using different hand appearances and environmental conditions.
4. Regularly evaluate the model to identify inaccurate predictions and possible biases.
5. Clearly explain the limitations of the application to users.
6. Review and test code generated with ChatGPT and Claude AI.
7. Follow academic integrity guidelines when acknowledging AI assistance.
8. Avoid using the application as a replacement for professional sign language interpretation.

### 6. Conclusion

The ASL Alphabet Recognizer demonstrates how artificial intelligence and machine learning can support educational tools and sign language recognition. ChatGPT and Claude AI assisted in the development process, but human review and testing remain important. By considering privacy, fairness, transparency, accessibility, and model limitations, the project promotes responsible AI development and provides opportunities for future improvements.

---
