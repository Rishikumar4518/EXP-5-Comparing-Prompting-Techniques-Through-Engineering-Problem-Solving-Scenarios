

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 


## AI Tools Required

- ChatGPT
- Python
- Google Colab / Jupyter Notebook
- Internet connection

---

# 1. Project Title

**AI-Powered Landslide Early Warning and Monitoring System**

## Problem Statement

Landslides are natural hazards that can cause loss of life, damage to infrastructure and disruption of transportation. Traditional landslide monitoring systems may not provide early warnings in remote and mountainous regions.

The proposed system uses factors such as rainfall, soil moisture, slope, elevation, terrain characteristics and historical landslide information to estimate landslide risk and provide an early warning to people in vulnerable areas.

The engineering problem selected for this experiment is:

**How can an AI/ML model be designed to predict landslide risk using environmental and terrain-related data and generate suitable early warnings?**

---

# 2. Selected Engineering Scenario

A landslide-prone region receives heavy rainfall. The monitoring system collects:

- Rainfall intensity
- Cumulative rainfall
- Soil moisture
- Slope angle
- Elevation
- Temperature
- Historical landslide records

The system must analyse these parameters and classify the area into different risk levels such as:

- Low Risk
- Moderate Risk
- High Risk
- Critical Risk

The AI model should provide accurate predictions and help authorities issue early warnings.

---

# 3. Base / Naïve Prompt

### Naïve Prompt

> "How can AI be used to predict landslides?"

### AI-Generated Output

AI can be used to predict landslides by analysing environmental and geographical data. Machine learning algorithms can learn patterns from historical landslide data and predict whether a landslide is likely to occur.

The system can use rainfall, soil moisture, slope, elevation and other environmental factors. Classification algorithms such as Decision Tree, Random Forest, Support Vector Machine and Neural Networks can be used.

The trained model can classify an area as low, medium or high risk. Real-time sensor data can then be provided to the model to generate warnings.

---

# 4. Prompting Technique 1 – Straightforward Prompt

### Prompt

> "Suggest a machine learning approach for predicting landslide risk using rainfall, soil moisture, slope and elevation data. Explain the suitable algorithm, input features, output classes and basic implementation steps."

### AI-Generated Output

A supervised machine learning approach can be used because historical environmental data can be associated with known landslide or non-landslide events.

**Input features:**
- Rainfall
- Soil moisture
- Slope
- Elevation

**Output:**
- Low risk
- Moderate risk
- High risk
- Critical risk

A Random Forest classifier is a suitable starting algorithm because it can handle multiple input features and nonlinear relationships.

Basic steps include:

1. Collect historical environmental data.
2. Clean missing and incorrect values.
3. Select relevant features.
4. Divide the dataset into training and testing sets.
5. Train the Random Forest model.
6. Evaluate the model using accuracy, precision, recall and F1-score.
7. Use real-time environmental data for prediction.
8. Generate an alert when the predicted risk exceeds a specified threshold.

---

# 5. Prompting Technique 2 – Role-Based Prompting

### Prompt

> "Act as an AI/ML engineer designing an early warning system for landslide-prone mountainous regions. Develop a practical machine learning solution using rainfall, soil moisture, slope and elevation as input features. Recommend an algorithm, explain why it is suitable, describe preprocessing, training, evaluation and deployment, and mention limitations."

### AI-Generated Output

As an AI/ML engineer, I would recommend a supervised learning system using historical environmental observations and corresponding landslide labels.

### Recommended Algorithm

**Random Forest** is a strong initial choice because it can model nonlinear relationships, handle different feature scales reasonably well and provide feature importance.

### Data Processing

The collected data should be:

1. Checked for missing values.
2. Checked for duplicate records.
3. Analysed for outliers.
4. Converted into appropriate numerical formats.
5. Divided into training and testing datasets.

### Model Development

The Random Forest model can be trained using historical records. Hyperparameters such as the number of trees and maximum depth can be tuned using validation data.

### Evaluation

The model should be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- ROC-AUC where appropriate

For an early warning system, recall is particularly important because failing to identify a dangerous event can have serious consequences.

### Deployment

The trained model can receive real-time rainfall and sensor information. The prediction can then be converted into a risk category and displayed on a monitoring dashboard.

### Limitations

Prediction accuracy depends on the quality and geographical coverage of historical data. Extreme events that are not represented in the training data may also be difficult to predict.

---

# 6. Prompting Technique 3 – Few-Shot Prompting

### Prompt

> "Use the following examples to design the landslide risk prediction system.
>
> Example 1: High rainfall + high soil moisture + steep slope → High Risk.
>
> Example 2: Low rainfall + low soil moisture + gentle slope → Low Risk.
>
> Example 3: Moderate rainfall + moderate soil moisture + medium slope → Moderate Risk.
>
> Based on these examples, propose a machine learning solution for landslide prediction. Explain the features, preprocessing, algorithm, risk classification and evaluation."

### AI-Generated Output

The examples indicate that landslide risk is influenced by a combination of environmental and terrain characteristics.

### Features

The system should consider:

- Rainfall intensity
- Cumulative rainfall
- Soil moisture
- Slope
- Elevation
- Historical landslide occurrence

### Processing

Environmental data should be cleaned and converted into a structured dataset. Missing values should be handled and categorical risk labels should be assigned.

### Machine Learning Model

A Random Forest classifier can learn nonlinear relationships between the environmental features and landslide risk.

### Risk Classification

The model can produce:

| Risk Level | Example Condition |
|---|---|
| Low | Low rainfall and stable soil |
| Moderate | Moderate rainfall and increasing soil moisture |
| High | Heavy rainfall and high soil moisture |
| Critical | Extreme rainfall with highly unstable terrain |

### Evaluation

The system can be evaluated using accuracy, precision, recall, F1-score and a confusion matrix.

The examples provide guidance to the model about the expected relationship between environmental conditions and risk categories.

---

# 7. Prompting Technique 4 – Chain-of-Thought / Structured Reasoning Prompt

### Prompt

> "Solve the following engineering problem using a structured reasoning approach. Design an AI-based landslide early warning system using rainfall, soil moisture, slope and elevation. Consider the problem in stages: data collection, preprocessing, feature selection, model selection, training, evaluation, risk classification and deployment. For each stage, state the decision and the reason for it. Give the final system architecture and implementation plan."

### AI-Generated Output

## Stage 1 – Data Collection

Collect historical landslide records together with rainfall, soil moisture, slope and elevation data.

**Reason:** Historical observations are required for supervised learning.

## Stage 2 – Preprocessing

Remove duplicates, handle missing values and detect abnormal measurements.

**Reason:** Poor-quality data can reduce model performance.

## Stage 3 – Feature Selection

Use rainfall, soil moisture, slope and elevation as primary features.

**Reason:** These variables have direct or indirect relationships with slope stability.

## Stage 4 – Model Selection

Start with Random Forest and compare it with Logistic Regression, Support Vector Machine and Gradient Boosting.

**Reason:** Comparing multiple models helps determine which algorithm performs best for the available dataset.

## Stage 5 – Training

Split the dataset into training and testing portions and train the selected models.

## Stage 6 – Evaluation

Use accuracy, precision, recall, F1-score and confusion matrix.

**Reason:** Accuracy alone may not be sufficient when landslide events are relatively rare.

## Stage 7 – Risk Classification

Convert model predictions into Low, Moderate, High and Critical risk levels.

## Stage 8 – Deployment

Connect the trained model to real-time sensor or weather data and display predictions through a dashboard or GIS interface.

### Proposed Architecture

**Sensors / Weather Data → Data Preprocessing → Feature Extraction → ML Model → Risk Classification → Alert System → GIS/Dashboard**

This provides an end-to-end architecture for an AI-powered landslide early warning system.

---

# 8. Prompting Technique 5 – Constraint-Based Prompting

### Prompt

> "Design a landslide prediction system under the following constraints: it must use low-cost sensors, work with limited internet connectivity, provide predictions within seconds, use a lightweight machine learning model, classify risk into four levels, and provide an interpretable reason for each prediction. Explain the model choice, preprocessing, deployment and alert mechanism."

### AI-Generated Output

A lightweight machine learning solution should be selected because the system must provide fast predictions and operate with limited connectivity.

### Recommended Model

A Random Forest with a controlled number of trees or a Gradient Boosting model can be considered. A smaller model can be deployed at the edge if required.

### Inputs

- Rainfall
- Soil moisture
- Slope
- Elevation

### Risk Levels

1. Low
2. Moderate
3. High
4. Critical

### Offline Operation

Recent sensor readings can be stored locally. The prediction model can run on an edge device without requiring continuous internet access.

### Interpretability

Feature importance or a simple explanation layer can identify factors contributing to the risk prediction.

For example:

**High Risk**

Reason:
- Very high rainfall
- High soil moisture
- Steep slope

### Alert System

The system can use local alarms and SMS/network notifications when connectivity is available.

This approach provides fast and practical predictions while reducing dependence on cloud infrastructure.

---

# 9. Comparison and Evaluation Table

| Prompting Technique | Relevance | Accuracy | Depth | Clarity | Practical Usefulness |
|---|---|---|---|---|---|
| Naïve Prompt | Medium | Medium | Low | High | Medium |
| Straightforward Prompt | High | High | Medium | High | High |
| Role-Based Prompt | Very High | High | High | High | Very High |
| Few-Shot Prompt | High | High | Medium | High | High |
| Structured Reasoning Prompt | Very High | High | Very High | High | Very High |
| Constraint-Based Prompt | Very High | High | Very High | Very High | Very High |

---

# 10. Analysis and Observations

The experiment shows that the quality of AI-generated responses depends strongly on the quality and structure of the prompt.

### Observation 1 – Naïve Prompt

The naïve prompt produced a general answer. It identified the possibility of using machine learning but did not provide enough details about the engineering implementation.

### Observation 2 – Straightforward Prompt

Adding specific requirements such as input features, algorithm selection and output classes resulted in a more useful response.

### Observation 3 – Role-Based Prompt

Assigning the AI the role of an AI/ML engineer encouraged a more professional and project-oriented response. It included preprocessing, evaluation and deployment considerations.

### Observation 4 – Few-Shot Prompt

Providing examples helped communicate the expected relationship between environmental conditions and landslide risk.

### Observation 5 – Structured Reasoning

Breaking the problem into stages produced a deeper and more systematic solution. It covered the complete machine learning pipeline from data collection to deployment.

### Observation 6 – Constraint-Based Prompt

Adding real-world constraints produced a more practical solution. The AI considered limited connectivity, computational requirements, interpretability and response time.

---

# 11. Naïve Prompt vs Improved Prompts

| Factor | Naïve Prompt | Improved Prompts |
|---|---|---|
| Problem description | General | Specific |
| Context | Limited | Detailed |
| Expected output | Unclear | Clearly defined |
| Technical depth | Low | High |
| Practical considerations | Limited | Included |
| AI role | Not specified | Can be specified |
| Constraints | Not provided | Clearly defined |
| Solution structure | Basic | Systematic |
| Usefulness | Moderate | High |

---

# 12. Does ChatGPT Consistently Provide Better Results with Basic/Improved Prompts?

Yes, in this experiment, the improved prompts generally produced better results than the naïve prompt.

The improved prompts provided additional context, constraints, expected outputs and technical requirements. Therefore, ChatGPT was able to generate responses that were more relevant, detailed and useful for engineering problem-solving.

However, a longer prompt does not automatically guarantee a better answer. If unnecessary or confusing information is included, the response may become less focused. Therefore, prompts should be clear, relevant and well structured.

---

# 13. Cases Where Naïve Prompts May Work Equally Well

Naïve prompts can be sufficient for simple questions where only a short general explanation is required.

For example:

> "What is machine learning?"

A simple prompt can provide an adequate answer because the question does not require project-specific context or constraints.

However, complex engineering problems generally benefit from more structured prompts.

---

# 14. Final Selected Prompting Technique

**Selected Technique: Constraint-Based Structured Prompting**

This technique was selected because the engineering problem is a real-world safety-critical application. The system has practical constraints such as:

- Limited connectivity
- Fast prediction requirements
- Low-cost sensors
- Edge deployment
- Risk classification
- Explainable predictions

Combining structured instructions with real-world constraints produced the most practical response.

---

# 15. Refined / Final Prompt

> "Act as an experienced AI/ML engineer designing an AI-powered landslide early warning and monitoring system for landslide-prone regions.
>
> The system must predict landslide risk using rainfall intensity, cumulative rainfall, soil moisture, slope, elevation and historical landslide data.
>
> Design a complete machine learning solution covering:
>
> 1. Data collection and dataset structure
> 2. Data preprocessing
> 3. Feature selection and engineering
> 4. Suitable machine learning algorithms and justification
> 5. Training and validation strategy
> 6. Evaluation using accuracy, precision, recall, F1-score and confusion matrix
> 7. Classification into Low, Moderate, High and Critical risk
> 8. Real-time prediction
> 9. Offline/limited-connectivity operation
> 10. Alert generation and GIS/dashboard integration
>
> The system should use low-cost sensors, provide predictions within seconds and be suitable for deployment in remote areas.
>
> Clearly explain the complete system architecture, workflow, implementation steps, limitations and methods for improving reliability. Give practical recommendations suitable for a student AI/ML engineering project."

---

# 16. Engineering Validation

The AI-generated solution should not be directly implemented without engineering validation.

The proposed system can be validated using historical environmental data and known landslide events.

Validation should include:

- Testing the model on unseen data.
- Comparing multiple machine learning algorithms.
- Checking precision and recall.
- Analysing the confusion matrix.
- Testing the model with different rainfall conditions.
- Checking false alarms and missed landslide events.
- Testing the response time.
- Testing operation with intermittent internet connectivity.
- Comparing predicted risk with actual field conditions.

For a safety-related system, the AI prediction should be treated as a decision-support tool rather than the sole basis for emergency decisions. Real-world deployment should include domain-expert validation and reliable sensor measurements.

---

# 17. Conclusion

The experiment successfully demonstrated that prompting techniques significantly influence the quality of AI-generated solutions for engineering problems.

The naïve prompt produced a general response, while improved prompts provided more detailed, relevant and practical solutions. Role-based, few-shot, structured and constraint-based prompting techniques improved the depth and usefulness of the responses.

Among the techniques tested, **constraint-based structured prompting** produced the most suitable response for the selected engineering problem because it incorporated technical requirements as well as real-world deployment constraints.

Therefore, effective prompt engineering can help students obtain more accurate, structured and useful AI assistance while solving complex engineering problems.

---

# RESULT

The selected engineering problem was successfully evaluated using different prompting techniques. The comparison showed that improved and structured prompts generally produced better results in terms of **quality, accuracy, depth, clarity and practical usefulness**. The final refined prompt was successfully developed for the AI-powered landslide early warning and monitoring system.
