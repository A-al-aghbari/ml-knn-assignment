1. What does k = 3 mean?
In your own words: how does the model decide whether a new pump is Normal or Faulty?

Your answer: the k=3 is reffered to check the nearest 3 pumps and check them and classify if they are normal or faulty from there classifications

2. Why do we scale the features?
What could go wrong if we used the raw values (mm/s, °C, A) without scaling?

Your answer: we scale so we dont face any problems regarding to the difference between scales because we could have a large value that could affect the near pumps and change the needed values without knowing that is why we have to scale all the values

3. Read your confusion matrix
How many faulty pumps did the model miss (predicted Normal, really Faulty)?
How many false alarms did it raise (predicted Faulty, really Normal)?
In a factory, which of these two mistakes is more expensive, and why?
Your answer:faulty pumps 4 and false alarms 0

5. Predictions for the new pumps
Pump	Prediction

     vibration    temp    current
NEW1	2.1	        54.0	   10.2
NEW2	6.3	        70.5	   13.1
NEW3	4.0	        61.0	   11.4

Which pump are you least sure about, and why? (Hint: look at its sensor values.)

Your answer: new2 because its own sensors values are too high
