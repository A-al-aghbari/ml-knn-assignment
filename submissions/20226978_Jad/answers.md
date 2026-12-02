# Answers: k-NN Pump Assignment

**Name:** Jad Shrateh  
**Student number:** 20226978

---

### 1. What does k = 3 mean?

_Your answer:_

The model calculates the distance from the new pump's three scaled sensor readings to the pumps in the training data. It finds the three nearest pumps (k = 3) and assigns the new pump the class that appears most often among those three neighbors (majority vote).

### 2. Why do we scale the features?

_Your answer:_

The sensor features have different units and numerical ranges. KNN uses distances, so a feature with a larger numerical range could dominate the distance calculation even if it is not more important. MinMaxScaler puts the features on a comparable 0-to-1 scale. The scaler is fitted only on the training data and then applied to the test and new-pump data.

### 3. Read your confusion matrix

The confusion matrix (rows = actual classes; columns = predicted classes, ordered Faulty then Normal) is:

| Actual / Predicted | Faulty | Normal |
|---|---:|---:|
| Faulty | 14 | 4 |
| Normal | 0 | 42 |

The model missed **4 faulty pumps** (false negatives) and raised **0 false alarms** (false positives).

In a factory, missing a faulty pump is generally more expensive because it may continue operating, cause further equipment damage, create a safety risk, or lead to unplanned downtime. A false alarm can also have a cost because it may trigger an unnecessary inspection or maintenance action.

### 4. Predictions for the new pumps

| Pump | Prediction |
|---|---|
| NEW1 | Normal |
| NEW2 | Faulty |
| NEW3 | Normal |

_Your answer:_

I am least sure about **NEW3**. Its three nearest training neighbors do not all agree: one is Faulty and two are Normal. The majority vote predicts Normal, but the mixed neighbor labels make this prediction less clear than NEW1 and NEW2, whose three nearest neighbors agree.

### Bonus (optional)

_Your answer:_

Among the tested values (1, 3, 5, 7, 9, 11, 13, 15), **k = 5** gave the highest test accuracy of **95.00%**.

For k = 3:
- With scaling: **93.33%**
- Without scaling: **88.33%**

### Use of AI tools

_Your answer:_

Yes. I used an AI tool to help understand the assignment instructions, work through the KNN implementation, check the notebook execution, and draft explanations of the results. I reviewed the code and outputs for this submission.
