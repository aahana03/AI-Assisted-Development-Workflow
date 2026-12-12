
## Bearing Fault Detection System: AI-Assisted Engineering Workflow

AI tools were used throughout this project, from initial ideation and system architecture to code development, research analysis, signal processing and interactive visualisation.

## Contents

1. [Interactive Dashboard](#1-Interactive-Bearing-Fault-Visualisation-Dashboard)
2. [Experimental Results and Model Evaluation](#2-Experimental-Results-and-Model-Evaluation)
3. AI-Assisted Development
   1. [Project Ideation and System Architecture](#1-Project-Ideation-and-System-Architecture)
   2. [Code Development and System Implementation](#2-Code-Development-and-System-Implementation)
   3. [Research Analysis and Signal Processing](#3-Research-Analysis-and-Signal-Processing)
   4. [Machine Learning Model Evaluation](#4-Machine-Learning-Model-Evaluation)
   5. [Dashboard Development and Visualisation](#5-Dashboard-Development-and-Visualisation)
   6. [My Involvement and Engineering Assessment](#6-My-Involvement-and-Engineering-Assessment)


---

### Explore the Project

#### 1. Interactive Bearing Fault Visualisation Dashboard

[**Launch Live Dashboard →**](https://github.com/aahana03/AI-Assisted-Development-Workflow/blob/312d8ee6a2b93baf584f1fa300161de16294c679/Bearing%20fault%20severity%20explorer.html)

An interactive application developed with Claude to explore representative changes in bearing vibration signals across different fault-severity levels.

![Bearing Fault Dashboard](Bearing%20fault%20severity%20dashboard.jpg)


#### 2. Experimental Results and Model Evaluation

The results of the project can be found in the following link.

[Click here for project results→](https://github.com/aahana03/bearing-fault-detection-vibration-ml/blob/1a94f3e0ca5098a2bb347ba8f72d692cf79b17df/3.%20Experimental_Analysis.md)

---

### AI Assisted Development

#### 1. Project Ideation and System Architecture

Used Claude to develop the initial workflow and architecture of the end-to-end bearing fault detection system, particularly the data acquisition, transmission, storage and machine-learning pipeline.

#### 2. Code Development and System Implementation

Google Colab was used as the primary environment for Arduino and Python-based implementation and code development.

- **Data Acquisition and Transmission:** Used Google Colab for code generation and refinement for vibration data collection, ESP32-based data transmission and data storage.
- **Iterative Development:** Provided prompts describing the required functionality, tested generated code and refined the implementation through successive iterations.
- **Data Analysis and Visualisation:** Used Python in Google Colab to generate RMS variation plots, heatmaps and confusion matrices for analysing experimental results. Claude was used to generate Arduino code for data acquisition and storage.

#### 3. Research Analysis and Signal Processing

- Used SciSpace and Claude to analyse relevant research papers, extract important concepts and understand their potential application to the project.
- Explored a multi-frequency narrowband filtering approach for noise reduction based on relevant technical literature.
- Used Claude to understand the underlying concepts and interpret the research methodology.
- Adapted the approach to the project's vibration signals and implemented the filtering procedure using Python in Google Colab.

#### 4. Machine Learning Model Evaluation

- Implemented and compared multiple classification algorithms, including K-Nearest Neighbours (KNN) and Support Vector Classifier (SVC).
- Evaluated model predictions using confusion matrices and comparisons between actual and predicted labels.
- Identified a class-wise prediction issue with tuned SVC: despite showing higher overall accuracy, it incorrectly classified healthy samples as faulty in the imbalanced experimental dataset.
- Analysed the prediction results rather than relying solely on overall accuracy, and selected KNN as the more suitable model based on its classification behaviour.

#### 5. Dashboard Development and Visualisation

**Application:** Bearing Fault Visualisation Dashboard

The dashboard was developed with Claude to support the visual presentation of the project.

It allows users to modify bearing fault-severity levels in real time and observe representative changes in vibration amplitude through time-domain and frequency-domain visualisations for healthy and faulty bearing conditions.

The application was created to make the relationship between fault severity and vibration behaviour easier to explore and communicate during the project presentation.

> **Note:** The severity-dependent signals displayed in the dashboard are representative simulations, not actual experimental measurements.

#### 6. My Involvement and Engineering Assessment

AI tools were used as development and learning aids, while the project requirements, implementation decisions and interpretation of results were guided by the engineering objectives.

My involvement included:

- Building the test rig for experimental data acquisition.
- Directing AI-assisted development through iterative prompting and testing.
- Adapting existing machine-learning knowledge to the project's requirements.
- Studying and applying concepts from technical literature.
- Evaluating model performance using prediction results and confusion matrices rather than relying only on accuracy.
- Interpreting signal-processing outputs and visualisations in the context of bearing fault detection.

**Tools and Platforms:** ChatGPT | Claude | SciSpace | Google Colab
