Loan Approval Prediction System
A machine learning project that predicts whether a loan application is likely to be Approved or Rejected based on applicant and loan-related information.

This project was developed as part of the AI for Engineers course. It uses features such as annual income, loan amount, loan term, CIBIL score, number of dependents, education, employment status, and asset values to study loan approval patterns and build a prediction model.
Project Overview
Loan approval decisions depend on several financial and personal factors. This project explores how machine learning can be used to analyse applicant information and predict the recorded loan approval status.

The work is implemented in a Jupyter Notebook, with a cleaned loan dataset provided in the repository.
Features
- Loads and explores the loan application dataset.
- Uses applicant and financial details as input features.
- Performs data preparation for machine learning.
- Builds and evaluates a loan approval prediction model.
- Predicts whether an application is classified as Approved or Rejected.
Dataset
The repository includes the cleaned dataset:
- loan_data_clean spreadsheet.xlsx
The dataset contains applicant and loan details, including:
- Number of dependents
- Education
- Self-employment status
- Annual income
- Loan amount
- Loan term
- CIBIL score
- Residential, commercial, luxury, and bank asset values
- Loan approval status (target)
Technologies Used
- Python
- Jupyter Notebook
- Pandas – data handling and analysis
- NumPy – numerical operations
- Scikit-learn – machine learning
- Matplotlib / Seaborn – data visualisation
Repository Structure
AI-project---Loan-Approval-Prediction-System/
│
├── Final_Project.ipynb
├── loan_data_clean spreadsheet.xlsx
├── HDFC_ai_ppt.pdf
├── HDFC_report.pdf
└── README.md
Getting Started
1. Clone the repository
git clone https://github.com/14singhrandeep1414-art/AI-project---Loan-Approval-Prediction-System.git
2. Open the project folder
cd AI-project---Loan-Approval-Prediction-System
3. Install the required libraries
Make sure Python is installed, then run:
pip install numpy pandas scikit-learn matplotlib seaborn openpyxl jupyter
4. Launch Jupyter Notebook
jupyter notebook
Open Final_Project.ipynb and run the notebook cells in order.
How It Works
1. The notebook loads the loan dataset.
2. The data is explored and prepared for modelling.
3. Applicant and loan-related attributes are used to train a machine learning model.
4. The model is evaluated using the available data.
5. The model predicts the loan application status as Approved or Rejected.
Project Files
File	Description
Final_Project.ipynb	Main notebook containing the project workflow and model implementation
loan_data_clean spreadsheet.xlsx	Cleaned loan application dataset
HDFC_ai_ppt.pdf	Project presentation
HDFC_report.pdf	Project report
Future Improvements
- Compare multiple machine learning algorithms.
- Improve model performance through hyperparameter tuning.
- Add a simple web interface for entering applicant details.
- Provide clearer explanations of the factors influencing predictions.
Disclaimer
This project is intended for educational purposes only. Its predictions should not be used as the sole basis for real-world loan approval or financial decisions.
Author
Randeep Singh

GitHub: 14singhrandeep1414-art
