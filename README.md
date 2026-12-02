# EXP 5 – Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Date : 02-12-2026
## Register Number : 212224110007

## Aim

To compare different prompting techniques and evaluate their effectiveness in solving an engineering problem by analysing the relevance, accuracy, completeness, clarity, feasibility, and usefulness of AI-generated solutions.

## AI Tool Required

- ChatGPT by OpenAI

---

# Experiment Overview

In this experiment, the same engineering problem is presented to ChatGPT using different prompting techniques. The generated responses are examined to understand how prompt structure, context, examples, role instructions, and constraints influence the quality of the proposed solution.

## Project Title

**AI-Based Plant Disease Detection Using Computer Vision**

## Problem Statement

Plant diseases can reduce crop quality and agricultural productivity. Identifying diseases by manually inspecting leaves may require experience and can be time-consuming, particularly when many plants need to be examined. The project proposes a computer-vision-based system that analyses an image of a plant leaf and predicts its likely disease category using a trained image-classification model.

The system should accept a leaf image, prepare it for model inference, classify it into one of the disease or healthy categories represented in its training dataset, and present the prediction with an appropriate confidence indication. The system should also communicate the limitations of image-based predictions and avoid presenting them as a confirmed agricultural diagnosis.

## Selected Engineering Scenario

**Designing an image-based plant leaf disease classification system.**

The engineering challenge is to develop a practical workflow that:

1. Accepts an image of a plant leaf from the user.
2. Checks that the uploaded file is a valid and usable image.
3. Preprocesses the image to match the input requirements of the trained model.
4. Uses a deep-learning image classifier to predict a supported class.
5. Displays the predicted class and confidence score.
6. Handles unclear, unsupported, or low-confidence predictions responsibly.
7. Evaluates model performance using suitable classification metrics.

---

# Step 1 – Base Prompt

A simple prompt is written without assigning a role or specifying a detailed output structure.

### Base Prompt

> Design an AI-based plant disease detection system using computer vision. Explain how it can identify diseases from leaf images.

### AI-Generated Response

An AI-based plant disease detection system can be developed using image processing and deep learning. The user uploads an image of a plant leaf, and the system processes the image before passing it to a trained classification model. A convolutional neural network (CNN) can learn visual patterns from labelled leaf images and predict the corresponding disease category.

The development process includes collecting and labelling leaf images, resizing and normalizing the images, training the model, and testing it with images that were not used during training. The application can display the predicted disease category to the user. Model performance can be evaluated using accuracy, precision, recall, and a confusion matrix.

### Observation

The base prompt produces a relevant overview of the system. However, it does not specify how to handle poor-quality images, class imbalance, low-confidence predictions, data leakage, or the practical requirements of the application.

---

# Step 2 – Apply Different Prompting Techniques

The same plant disease detection problem is rewritten using four different prompting techniques. Each prompt focuses on a different way of guiding the AI system.

## Technique 1 – Query Decomposition

Query decomposition divides a large engineering problem into smaller tasks so that each part can be considered separately.

### Prompt

> Develop a solution for an AI-based plant disease detection system using computer vision. Break the problem into the following tasks:
>
> 1. Identify the functional requirements of the system.
> 2. Explain the dataset collection and preparation process.
> 3. Describe image preprocessing.
> 4. Recommend a suitable deep-learning image-classification approach.
> 5. Explain model training and testing.
> 6. Describe how predictions should be displayed to the user.
> 7. Explain how the system should handle poor-quality images and uncertain predictions.
> 8. List suitable evaluation metrics.
>
> Present a practical, structured solution suitable for a college-level engineering project. Clearly distinguish design recommendations from results that would require actual experiments.

### AI-Generated Response

#### 1. Functional Requirements

The system should allow a user to upload a leaf image, validate the image file, process it, predict a supported class, and display the result. It should also show a message when the image cannot be processed or when the model's confidence is too low.

#### 2. Dataset Collection and Preparation

A labelled plant-leaf image dataset is required. Each image should have a corresponding plant or disease label. The dataset should represent the classes that the final application is expected to recognize. Duplicate images and incorrect labels should be checked before training. The number of images in each class should also be examined to identify class imbalance.

#### 3. Image Preprocessing

Images should be converted to a consistent colour format, resized to the input dimensions expected by the selected model, and normalized using the preprocessing method required by that model. Training images may be augmented using reasonable transformations, such as small rotations, flips, and zoom variations, where these transformations do not change the disease label.

#### 4. Model Selection

A convolutional neural network can be trained for multi-class image classification. Transfer learning with a pre-trained architecture such as MobileNetV2 or EfficientNet can be considered when the project has limited training resources. The final choice should be based on validation performance, model size, inference time, and available hardware.

#### 5. Training and Testing

The labelled dataset should be divided into training, validation, and test sets. The test set must remain separate until final evaluation. Where possible, images from the same plant, capture session, or source should not be spread across different splits, as this can make evaluation appear better than real-world performance.

#### 6. User Interface

The application should provide an image-upload option and display the predicted class after inference. It may also display a confidence score and a short note explaining that the result is an automated prediction rather than a confirmed diagnosis.

#### 7. Uncertain Predictions

The application should reject invalid files and show a clear message for images that are too blurred, poorly lit, or do not contain a usable leaf image. A confidence threshold can be selected using validation data. If the prediction does not meet the chosen threshold, the application should display an uncertain-result message instead of presenting a disease label as certain.

#### 8. Evaluation Metrics

Accuracy, precision, recall, F1-score, and a confusion matrix can be used to evaluate classification performance. Per-class metrics are important because overall accuracy may hide poor performance on less-represented disease classes. Inference time and model size can also be measured for application suitability.

### Observation

Query decomposition generates a more complete development plan than the base prompt. It makes the workflow easier to follow and brings attention to dataset quality, evaluation, and uncertain predictions.

---

## Technique 2 – Role-Based Prompting

Role-based prompting assigns a professional role to the AI model to guide the perspective and technical depth of its response.

### Prompt

> Act as a computer-vision engineer advising a third-year engineering project team. Design an AI-based plant leaf disease classification system.
>
> Explain the system architecture, dataset requirements, image preprocessing pipeline, model selection, training and evaluation process, application workflow, and limitations. Recommend practical options for a student project with limited computing resources. Include safeguards for invalid images and low-confidence predictions. Do not invent experimental accuracy values or claim that the model has been implemented.

### AI-Generated Response

A practical design is to use a client application for image upload and result display, together with a model-inference component that performs preprocessing and classification.

#### Proposed Architecture

1. **Input layer:** The user selects a plant-leaf image.
2. **Validation layer:** The application checks the file type, file size, and whether the image can be decoded.
3. **Preprocessing layer:** The image is converted to the required colour format, resized, and normalized according to the model's training pipeline.
4. **Inference layer:** A trained CNN classifier predicts a class from the classes supported by the dataset.
5. **Post-processing layer:** The predicted class and confidence are checked against a validation-selected threshold.
6. **Output layer:** The application displays the prediction or an uncertainty message.

#### Dataset Requirements

The dataset should contain correctly labelled images for each supported class. Images should include reasonable variation in lighting, background, leaf orientation, and disease appearance. The team should inspect class distribution and remove corrupt or duplicate files. If a public dataset is used, its source and permitted use should be documented.

#### Model Recommendation

Transfer learning is a suitable starting point for a student project. A lightweight pre-trained model such as MobileNetV2 can reduce training time and make deployment easier. The classification head can be adapted to the number of classes in the selected dataset. The model should be compared with at least one alternative only if time and computing resources permit.

#### Training and Evaluation

Train the model using the training set, monitor performance on the validation set, and evaluate the final model once on a separate test set. Use accuracy together with precision, recall, F1-score, and a confusion matrix. Review class-wise errors instead of relying only on one overall score.

#### Practical Limitations

A model trained on controlled-background images may not perform equally well on photographs captured in farms. Similar symptoms can occur in different diseases, and image quality can affect predictions. The system should therefore limit its claims to the classes represented in the training data and advise users to seek expert confirmation for important crop-management decisions.

### Observation

The role-based prompt produces a response with a stronger engineering perspective. It connects model selection, application architecture, resource limitations, and deployment concerns.

---

## Technique 3 – Few-Shot Prompting

Few-shot prompting provides examples of the expected input and output format before asking the AI to solve the actual problem.

### Prompt

> You are helping design a plant leaf image-classification system. Follow the response pattern shown in these examples.
>
> **Example 1**
>
> Input: The uploaded leaf image is clear and belongs to a class supported by the trained model.
>
> Expected system response: Preprocess the image using the model's required input format, run inference, and display the predicted class with its confidence score. Explain that the output is an automated prediction.
>
> **Example 2**
>
> Input: The uploaded image is blurred and the leaf is not clearly visible.
>
> Expected system response: Do not provide a confident disease classification. Ask the user to upload a clearer image with the leaf visible and adequate lighting.
>
> **Example 3**
>
> Input: The model returns a low-confidence prediction.
>
> Expected system response: Display an uncertain-result message rather than treating the top predicted class as confirmed. The confidence threshold should have been selected using validation data.
>
> **Now solve this task:** Propose the complete workflow for an AI-based plant disease detection system using computer vision. Include dataset preparation, preprocessing, model training, evaluation, and application deployment. Follow the same practical and cautious response pattern. Do not invent measured results.

### AI-Generated Response

The proposed system should follow a controlled workflow from image upload to prediction display.

#### 1. Image Input

The user uploads a photograph of a plant leaf. The application validates the file and checks whether the image can be opened. If the image is invalid or the leaf is not sufficiently visible, the application requests another image.

#### 2. Dataset Preparation

Collect labelled images for the plant and disease classes that the system is intended to recognize. Check labels, remove unusable files, inspect class balance, and divide the dataset into training, validation, and test sets. Keep related images together when splitting the data to reduce data leakage.

#### 3. Preprocessing

Apply the same resizing, colour conversion, and normalization steps during training and inference. Use data augmentation on training images to improve robustness to reasonable image variations.

#### 4. Model Training

Train a CNN classifier or fine-tune a pre-trained model such as MobileNetV2. Configure the output layer for the dataset's class count. Monitor validation performance and use appropriate measures to reduce overfitting.

#### 5. Prediction and Output

For a valid image, run model inference and obtain class scores. Display the highest-scoring supported class and its confidence only when the prediction meets a threshold selected using validation data. Otherwise, display an uncertain-result message.

#### 6. Model Evaluation

Evaluate the final model on unseen test images using accuracy, precision, recall, F1-score, and a confusion matrix. Report per-class performance and test the application with images that reflect the intended usage conditions.

#### 7. Deployment

Integrate the trained model with a simple interface. The interface should explain supported classes, provide clear upload instructions, and state that the prediction is not a substitute for expert diagnosis.

### Observation

Few-shot prompting guides the response toward consistent handling of normal, poor-quality, and uncertain inputs. It is especially useful when the desired system behaviour needs to be communicated through examples.

---

## Technique 4 – Constraint-Based Prompting

Constraint-based prompting specifies conditions that the proposed solution must satisfy. This reduces ambiguity and makes the answer easier to evaluate against engineering requirements.

### Prompt

> Design an AI-based plant leaf disease classification system subject to the following constraints:
>
> - The system must accept common image formats such as JPEG and PNG.
> - Invalid or unreadable files must be rejected with a clear message.
> - The model must predict only among the classes represented in its labelled training dataset.
> - Training and inference must use consistent image preprocessing.
> - The dataset must be divided into training, validation, and test sets, with the test set kept separate from model tuning.
> - The evaluation must include accuracy, precision, recall, F1-score, and a confusion matrix.
> - Class-wise performance must be reviewed; overall accuracy alone is not sufficient.
> - A low-confidence prediction must be reported as uncertain rather than as a confirmed disease.
> - The solution must be practical for a college project with limited computing resources.
> - Do not claim that the system has been implemented or provide fabricated performance values.
>
> Present the architecture, processing workflow, model approach, evaluation plan, and limitations using clear headings.

### AI-Generated Response

#### 1. System Architecture

The system can be organized into five components: image upload, input validation, image preprocessing, model inference, and result display. These components can be implemented in a lightweight web or desktop application.

#### 2. Input Validation

The application should allow JPEG and PNG images and reject unsupported formats, unreadable files, and files that exceed a configured size limit. It should also provide guidance when an image is too unclear for useful classification.

#### 3. Dataset and Model

Use a labelled dataset whose classes match the intended predictions. Inspect labels and class distribution before training. A transfer-learning model such as MobileNetV2 is a practical candidate for limited hardware. The final architecture should be selected after comparing validation results and deployment requirements.

#### 4. Preprocessing Consistency

The same image dimensions, colour-channel order, and normalization method must be used during training and inference. Any augmentation should be applied only to training data and should preserve the class label.

#### 5. Data Splitting and Evaluation

Create separate training, validation, and test sets. Use the validation set for model selection and threshold tuning; reserve the test set for final evaluation. Report accuracy, precision, recall, F1-score, and a confusion matrix. Also examine per-class metrics to identify classes that the model frequently confuses.

#### 6. Prediction Rules

The model should return scores for the supported classes. The application may display the top prediction when its confidence meets a threshold selected on validation data. If the score is below that threshold, the application should state that it cannot make a reliable prediction from the image. The confidence score should not be described as a guarantee that the prediction is correct.

#### 7. Resource-Aware Implementation

Begin with a lightweight pre-trained model and a manageable dataset. Use a GPU if available, but keep the training configuration small enough to run within the team's resources. Measure inference time and model size before choosing a deployment option.

#### 8. Limitations

Performance may decrease on images that differ from the training dataset, including field photographs with complex backgrounds or unfamiliar lighting. The system can only recognize classes represented in training and cannot establish a definitive diagnosis from an image alone.

### Observation

The constraint-based prompt produces a focused and testable design. Its explicit requirements encourage the response to address data separation, evaluation, input validation, uncertainty, and realistic project limitations.

---

# Step 3 – Comparison of Prompting Techniques

The following table is a qualitative assessment of the responses generated in this experiment. The ratings describe the content and structure of these responses; they are not measured model-performance scores.

| Prompting Technique | Relevance | Accuracy of Technical Guidance | Completeness | Clarity | Feasibility |
|---|---|---|---|---|---|
| Base Prompt | Good | Good | Moderate | Good | Good |
| Query Decomposition | Very Good | Very Good | Very Good | Very Good | Very Good |
| Role-Based Prompting | Very Good | Very Good | Very Good | Very Good | Very Good |
| Few-Shot Prompting | Very Good | Good | Good | Very Good | Very Good |
| Constraint-Based Prompting | Excellent | Very Good | Excellent | Very Good | Excellent |

## Naïve Prompt vs Improved Prompts

| Evaluation Factor | Base / Naïve Prompt | Improved Prompts |
|---|---|---|
| Problem context | Brief | Project-specific |
| Task organization | General | Divided into clear tasks or sections |
| Technical requirements | Mostly unspecified | Explicitly described |
| Input validation | Not mentioned | Included in relevant techniques |
| Uncertain predictions | Not specified | Addressed explicitly |
| Evaluation plan | Briefly mentioned | Metrics and test-set separation specified |
| Technical depth | Moderate | Higher and more focused |
| Practical usefulness | General starting point | More actionable engineering guidance |

---

# Step 4 – Analysis and Observations

1. The base prompt produced a relevant high-level explanation, but left several engineering decisions unspecified.
2. Query decomposition improved completeness by separating the problem into dataset, preprocessing, model, interface, and evaluation tasks.
3. Role-based prompting encouraged a computer-vision engineering perspective and included resource and deployment considerations.
4. Few-shot prompting demonstrated how examples can guide the expected behaviour for clear, poor-quality, and uncertain image inputs.
5. Constraint-based prompting produced a response that could be checked against explicit requirements, making it useful for defining a project design.
6. The quality of an AI-generated response depends not only on the prompting technique but also on the accuracy and completeness of the information supplied.
7. A detailed prompt does not guarantee that every technical recommendation is correct. The proposed design still needs to be checked through implementation and testing.

## Does ChatGPT Always Give Better Results With Improved Prompts?

Not necessarily. A short prompt may be sufficient for a simple question or a request for a brief overview. Improved prompts are more useful when the engineering task has multiple requirements, constraints, or expected output sections. In this experiment, the improved prompts provided more structured and detailed design guidance than the base prompt.

---

# Step 5 – Final Selected Prompting Technique

Based on the qualitative comparison, **Constraint-Based Prompting** is selected as the final technique for this engineering scenario.

It is selected because the plant disease detection system has several requirements that must be considered together, including valid image input, consistent preprocessing, separate dataset splits, suitable evaluation metrics, low-confidence handling, and practical resource limits. Stating these requirements explicitly makes the proposed solution easier to review and validate.

---

# Step 6 – Refined / Final Prompt

> Act as an experienced computer-vision engineer guiding a third-year engineering project team. Design a practical AI-based plant leaf disease classification system using deep learning.
>
> **Problem:** The system must accept a plant-leaf image and predict a disease or healthy category represented in its labelled training dataset.
>
> **Requirements and constraints:**
>
> 1. Accept JPEG and PNG images and reject invalid or unreadable files with a clear message.
> 2. Describe the dataset requirements, label verification, class distribution checks, and data-cleaning process.
> 3. Explain a preprocessing pipeline that uses consistent image dimensions, colour format, and normalization during training and inference.
> 4. Recommend a model suitable for limited computing resources, considering transfer learning with a lightweight CNN such as MobileNetV2.
> 5. Explain training, validation, and test-set separation. Keep the test set separate from model selection and threshold tuning.
> 6. Include accuracy, precision, recall, F1-score, and a confusion matrix in the evaluation plan, with per-class analysis.
> 7. Explain how the application should handle poor-quality images and low-confidence predictions. Do not present uncertain predictions as confirmed diagnoses.
> 8. Describe the application workflow from image upload to result display.
> 9. Discuss practical limitations, including differences between controlled dataset images and real field images.
> 10. Keep the solution suitable for a college-level project and do not invent accuracy values or claim that implementation or testing has already been completed.
>
> Present the answer under these headings: System Requirements, Proposed Architecture, Dataset Preparation, Image Preprocessing, Model Selection, Training and Evaluation, Application Workflow, Error Handling, Limitations, and Engineering Validation.

### AI-Generated Response to the Refined Prompt

#### System Requirements

The application requires a labelled image dataset, a trained classification model, an image-preprocessing module, an inference component, and a user interface. It should accept supported image files, validate them, and display either a prediction or an uncertainty message.

#### Proposed Architecture

The workflow consists of image upload, file validation, preprocessing, model inference, prediction checking, and result display. The classifier should output scores for the classes included in the training dataset.

#### Dataset Preparation

Select a dataset containing the plant and disease categories the project intends to recognize. Verify labels, inspect class counts, remove corrupt or duplicate images, and document the dataset source. Divide the data into training, validation, and test sets. Keep images from the same plant or capture session in one split where this information is available, reducing the risk of data leakage.

#### Image Preprocessing

Decode the uploaded image, convert it to the expected colour format, resize it to the model's input dimensions, and apply the model-specific normalization. Apply augmentation only to training images and use transformations that do not change the disease class.

#### Model Selection

A CNN is suitable for image classification. Transfer learning with MobileNetV2 is a practical initial option because it is relatively lightweight. Replace or adapt its classification head to match the number of dataset classes. Confirm the final model choice using validation performance, inference time, and available hardware.

#### Training and Evaluation

Train the model using the training set and use the validation set for model selection and tuning. Evaluate the selected model on the held-out test set. Report accuracy, precision, recall, F1-score, and a confusion matrix, including per-class results. Do not report an accuracy value until the model has actually been tested.

#### Application Workflow

The user uploads a leaf image. The application validates and preprocesses it, passes it to the model, and obtains class scores. It then displays the predicted supported class and a confidence indication, subject to the uncertainty rule.

#### Error Handling

Reject unsupported or unreadable files. Provide instructions for unclear images. Select a confidence threshold using validation data; when the prediction falls below the threshold, display an uncertain-result message and request a better image or expert review.

#### Limitations

The model can predict only the classes represented in its training data. Differences in lighting, background, camera quality, plant variety, and disease appearance may affect performance. A model evaluated on a controlled dataset may not generalize to field conditions. Its output should be treated as decision support, not a confirmed diagnosis.

#### Engineering Validation

The design can be checked against the stated requirements using file-validation tests, preprocessing consistency checks, dataset-split inspection, held-out test evaluation, class-wise metric review, low-confidence test cases, and inference-time measurement. These checks must be performed during implementation; the design alone does not establish that the system has passed them.

---

# Step 7 – Engineering Validation

The refined solution is reviewed against the engineering requirements. Since this experiment compares AI-generated design responses, the validation below is a **design-level review**, not a claim that a working application or trained model has been tested.

| Validation Criteria | Expected Verification | Design Review |
|---|---|---|
| Image format handling | Test valid JPEG/PNG and unsupported files | Addressed in the proposed design |
| Image preprocessing | Confirm training and inference use the same pipeline | Addressed in the proposed design |
| Dataset quality | Inspect labels, duplicates, and class distribution | Addressed in the proposed design |
| Data separation | Check that test data is not used for tuning | Addressed in the proposed design |
| Disease classification | Evaluate predictions on held-out labelled images | Evaluation method specified; experimental result pending |
| Performance evaluation | Calculate accuracy, precision, recall, F1-score, and confusion matrix | Metrics specified; measurements pending |
| Low-confidence handling | Test uncertain cases against a validation-selected threshold | Addressed in the proposed design |
| Real-world suitability | Test with representative field images | Further testing required |
| Resource suitability | Measure model size and inference time on target hardware | Measurement required during implementation |

---

# Key Findings

- Clear prompts provide more relevant and structured responses than very broad prompts for multi-part engineering problems.
- Query decomposition improves organization and helps identify missing stages in a solution.
- Role-based prompting helps focus the response on a particular engineering perspective.
- Few-shot prompting is useful for demonstrating expected system behaviour through examples.
- Constraint-based prompting makes requirements explicit and supports systematic design review.
- AI-generated engineering suggestions require human review and practical testing before implementation.

# Conclusion

The experiment demonstrated how different prompting techniques influence ChatGPT's responses to the engineering problem of designing an AI-based plant disease detection system using computer vision. The base prompt generated a general solution, while query decomposition, role-based prompting, few-shot prompting, and constraint-based prompting produced responses with different levels of structure and technical focus. Constraint-based prompting was selected as the final technique because it made the system requirements and validation criteria explicit. The comparison also showed that AI-generated designs must be verified through implementation and testing before they can be considered technically validated.

# Result

The prompt comparison experiment was completed successfully. Different prompting techniques were applied to the same plant disease detection problem, and their responses were compared based on relevance, technical accuracy, completeness, clarity, and feasibility. Constraint-based prompting provided the most structured design response for the selected engineering scenario.
