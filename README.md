# COSC 329 - Learning Analytics Project

## Assignment
Predict "at-risk" students after an early assessment using the Open University Learning Analytics Dataset (OULAD). Explore the dataset to identify courses, students, and their course-level data (engagement with course material, interaction in discussion forums, and assessment data). 
Massage the data into feature vectors that would be appropriate for classification models. Be careful how you engineer these features because that will impact your performance in the end, so document and discuss tradeoffs you make in this step. 
Classify your data using random forest, XGBoost, logistic regression, support vector machines, and naive Bayes. When you train the machine learning model, you will notice that most students pass and the model will therefore most likely predict a pass for all students. So use a synthetic minority over-sampling technique (SMOTE) as a precaution. The evaluation metrics include precision, recall, F1, and ROC-AUC score for all your classification algorithms.

Transform the data into features (document choices and tradeoffs), simulate the midterm "cut-off" to predict final course grade, use 10-fold cross-validation and different splits to train and test your data for each classification algorithm (remember to use SMOTE for sample selection during training but not testing), use binary classification for students at risk of failing or dropping out, repeat this 10-fold cross validation across 25 independent trials with different random shuffles, report on average and standard deviations on 4 metrics above, include explanations and meaningful interpretation that reflects the type of data used and how the algorithms work.

## Files
### Report Files
- **Report.qmd:** The raw file for rendering the report. This may be useful for updating charts with new data.
- **models25.csv:** A manually created csv based on the outputs of the iterative methods in *Implementation.qmd*
- **images/** is a directory that contains five infographics (png format), one for each model type. The coloring of these infographics is carried into the color coding of the graphs.
- **references.bib** contains the citations used in the report, and **chicago_author_date_17th_edition.csl** defines the citation style.

### Implementation Files
- **Implementation.qmd:** This r workbook contains the code to run data manipulation, single iterations of each model for parameter testing, and multiple (25) iterations of testing for four of the models (SVM Excluded, see below). Code blocks are labeled for easy use. 
- **assessments.csv**, **courses.csv**, **studentAssessment.csv**, **studentInfo.csv**, **studentRegestration.csv**, **vle.csv:** These are the raw OULAD dataset files from Kaggle. [There is one file missing that will need to be downloaded here](https://www.kaggle.com/datasets/anlgrbz/student-demographics-online-education-dataoulad): **studentVle.csv**. The file is too large to host on github.
- **CourseAssessmentsMerge.csv** is a helper for the data manipulation process, it contains the midterm cutoffs.

## Project Status
- Due to computer constraints SVM does not have any data. The implementation is done, however it took an excessive amount of time to fit and before each of the three attempts could fit my computer was forced to shut down for various reasons including blue screen. Because I could never fit an initial model for parameter testing, I did not implement a multiple iteration version.
- Similarly, Random Forest has fewer data point from the multiple testing iterations than desired or intended (7/25). 
- The data manipulation process in **Implementation.qmd** could/should be cleaned.
