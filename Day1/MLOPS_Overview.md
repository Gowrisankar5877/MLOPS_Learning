In DevOps we are aware of that is related to automating CI and CD for application systems but when it comes to MLOPS it is related to automating CI, CD and CT for machine learning systems.
CI - Continuous Integration
CD - Continuous Deployment/ Delivery
CT - Continuous Training.

In MLOPS,
  CI is no longer only about testing and validating code and components, but also testing and validating data, data schemas, and models.
  CD is no longer about a single software package or a service, but a system (an ML training pipeline) that should automatically deploy another service (model prediction service).
  CT is a new property, unique to ML systems, that's concerned with automatically retraining and serving the models.


Steps included in developing in a ML Model:
  1. Dataset Collection
  2. Data Extraction: Extracting relevant data from various data sources for the ML Task.
  3. Data Analysis: Perform EDA ( Exploratory Data Analysis ) to know more information about the data.
  4. Data Preparation: This includes data cleaning and splitting of data in to training, Validation and testing. Feature engineering can be done in this step to enrich the model.
  5. Model Training: Training the model on training data.
  6. Model Evaluation: Testing the model on test dataset.
  7. Model validation: The model is confirmed to be adequate for deployment—that its predictive performance is better than a certain baseline.
  8. Model serving: The validated model is deployed to a target environment to serve predictions. This deployment can be one of the following:
          i)    Microservices with a REST API to serve online predictions.
          ii)   An embedded model to an edge or mobile device.
          iii)  Part of a batch prediction system.
  9. Model monitoring: The model predictive performance is monitored to potentially invoke a new iteration in the ML process.

The below image is rough sketch what ML Project consists where everything done manually
<img width="1056" height="392" alt="image" src="https://github.com/user-attachments/assets/e169a9dd-b14d-4b81-a7c8-1c4c180be53a" />


The below diagram explains how the above process has been automated 
<img width="1056" height="670" alt="image" src="https://github.com/user-attachments/assets/3d2f84c5-5a0b-4202-a53b-064629684b5d" />.


This gives basic understanding of MLOPS.



