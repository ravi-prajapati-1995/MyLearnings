# Steps for AI Project: 
### Preprocess, EDA, Feature Selection
1. Preprocess: Remove the extra columns and missing value
    * Exploratory Data analysis(EDA): In this step we do analysis of data by visualization from which we can
    * Feature Selection: We will select the columns which are related to our problem
2. Extract Input and output cols
    * Here we will separate our dependent and independent columns in our student problem independent columns are iq and cgpa,
    dependent column is placement which is dependent on the iq and cgpa column
3. Scale the values
    * Here we will shrink our data from -1 to 1 range so that we can minimize the distance between two independent columns
    * fit(): Analyzes the data to calculate the mathematical state (like finding the min/max or the mean/standard deviation). It stores these as internal instance variables.
    * transform(): Applies the mathematical formula to the data using those stored variables and returns a new dataset.
4. Train test split
    * In this we will split the our test data, like we have 100 record we will train our model on 90 record and then test
    it on 10 records
5. Train the model
    * In this step we will select the model which we want to use and then train the modal on the training data
6. Evaluate the model/ Model selection
    * Then we check the accuracy of out model how it is performing
7. Deploy the model