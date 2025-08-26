# The Security Risk of Face Morphing in ID Manipulation: An Open Survey

This repository contains the code and methodology used for the research paper, **"The Security Risk of Face Morphing in ID Manipulation: An Open Survey"** by Urs Buschauer, Gleb Rostanin, and Florian Kneip from Saarland University, Germany. The project investigates the vulnerability of identity documents to face morphing attacks.

---

## 📄 Overview

Face morphing presents a significant security risk by creating a single facial image from two or more photos. This morphed image can be used on an ID document, allowing multiple people to use the same ID for verification, as the image contains features of each individual.

This project's approach involved:

* **Data Acquisition:** Using the Generated Photos databank, 20 similar-looking face pairs (40 total photos) were selected to create morphed images.
* **Methodology:** A survey was conducted to test how successful participants were at identifying morphed images.
* **Risk Estimation:** The results were categorized into four risk levels based on the acceptance rate of the morphed photos.

---

## 🛠️ Methodology

### Data Generation

* **Face Pairs:** 20 pairs of similar-looking faces were chosen from the Generated Photos databank.
* **Morphing:**
    * **Machine Learning:** 15 of the pairs were morphed using a customized Git repository with **StyleGAN2**.
    * **Manual:** 5 pairs were morphed manually using **Adobe Photoshop** for comparison.
    * **Validation Photos:** An additional eight non-morphed faces were used for validation, with two of them flipped on the y-axis to test participant attentiveness.

### Survey Structure

The survey was designed to mimic an ID control situation. Participants were shown an ID photo next to a person's picture and asked, "Do these pictures show the same person?".

* The survey had two sections, with each participant answering only one.
* One section featured a "person 1" photo compared to a morphed photo, and the other featured a "person 2" photo compared to a morphed photo.
* Each section included five validation questions to ensure the participant was paying attention and could correctly identify a match.

### Validation Criterion

A participant's answers were discarded if they incorrectly answered three or more of the five validation questions or if they failed both of the two identical matched pairs. Of the 55 total participants, 8 were removed based on this criterion.

---

## 📊 Results and Risk Analysis

The study measured the **acceptance rate (ar)**, defined as the percentage of participants who believed the ID photo matched the person. The results were categorized into the following risk levels:

* **No Risk:** `ar < 25`
* **Low Risk:** `ar: 25-50`
* **Moderate Risk:** `ar: 50-75`
* **High Risk:** `ar > 75`

The research concluded that face morphing poses a **high security risk** and that extended research is required to address this issue. While new laws aim to improve the situation, the vulnerability remains.

---

## 📁 Repository Contents

* `code/`: Contains the StyleGAN2 code used for machine learning morphing.
* `data/`: Includes the original face pairs and the generated morphed images.
* `survey/`: Contains the structure and questions from the Google Forms survey.
* `results/`: Data and charts from the survey results, including the graph from page 13 of the presentation.

---

## 📝 References

* Jeff Heaton (2021) SyleGAN2 Morph Between Two REAL Image.
* Generated Photos (2021).
* Google (2021) Google Forms.
* Tero Karras et al. (2020) Analyzing and Improving the Image Quality of StyleGAN.
