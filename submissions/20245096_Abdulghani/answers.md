Name: Abdulghani Bahloul
Student number: 20245096

1. What does k = 3 mean?
In your own words: how does the model decide whether a new pump is Normal or Faulty?

Your answer: When k = 3, the model finds the three nearest pumps in the training dataset based on their vibration, temperature and current values. It then uses majority voting to classify the new pump. If at least two of the three nearest pumps are Faulty, the new pump is classified as Faulty. Otherwise, it is classified as Normal.

2. Why do we scale the features?
What could go wrong if we used the raw values (mm/s, °C, A) without scaling?

Your answer: We scale the features because the sensor measurements have different units and numerical ranges. Without scaling, temperature could have a greater influence on the distance calculation than vibration or current simply because its numerical range is larger. Min-Max scaling brings the training features into a range between 0 and 1, preventing features from dominating the calculation solely because of their numerical scale.

3. Read your confusion matrix
How many faulty pumps did the model miss (predicted Normal, really Faulty)?
How many false alarms did it raise (predicted Faulty, really Normal)?
In a factory, which of these two mistakes is more expensive, and why?
Your answer: 
 Faulty pumps missed: 4
 False alarms raised: 0
In a factory, missing a faulty pump is generally more expensive because the pump may continue operating until it fails completely. This could cause equipment damage, unexpected production downtime, higher repair costs and potential safety hazards. A false alarm may result in an unnecessary inspection, which is generally less costly than an unexpected equipment failure.

4. Predictions for the new pumps
Pump	Prediction
NEW1	Normal
NEW2	Faulty
NEW3	Normal
Which pump are you least sure about, and why? (Hint: look at its sensor values.)

Your answer: I am least sure about NEW3 because its vibration of 4.0 mm/s, temperature of 61.0°C and current of 11.4 A are between the measurements of NEW1 and NEW2. This makes its condition less obvious. Additionally, two of its three nearest neighbours are Normal, while one is Faulty, making its prediction less certain than the other two pumps.


Bonus (optional)
Which k gave the highest test accuracy?
Accuracy for k = 3 with scaling: __93.33%__ and without scaling: __88.33%__
Your answer: 
 Best-performing k: 5
 Highest test accuracy: 95.00%
 Accuracy for k = 3 with scaling: 93.33%
 Accuracy for k = 3 without scaling: 88.33%

Use of AI tools
Did you use an AI tool? If yes, what for?

Your answer: Yes, I used ChatGPT to help understand the KNN algorithm, explain feature scaling, assist with Python implementation, verify numerical results
