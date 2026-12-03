# smart_result_analysis
**1. Project Title and Description**
**Project Title:** Smart Result Analysis System Using Machine Learning

**Project Description:**

The Smart Result Analysis System using Machine Learning is a web-based application developed to analyse student academic performance and predict examination results using machine learning algorithms.

The system allows Admin and Faculty users to upload student result data in CSV or Excel format. It automatically processes the uploaded data, analyses student marks, and generates performance reports.

It uses machine learning algorithms to predict whether a student will Pass or Fail and estimate future examination scores. It also identifies students who may be at risk of failing and helps faculty members provide additional academic support.

The system provides interactive dashboards, subject-wise analysis, class-wise analysis, student-wise performance reports, and downloadable results.

**2. Objectives**
The main objectives of this project are:
1. To develop a web-based application for analysing student academic results.
2. To upload and manage student data using CSV and Excel files.
3. To apply machine learning algorithms to predict student Pass/Fail results.
4. To predict students' final examination scores using regression algorithms.
5. To generate interactive dashboards and graphical reports.
6. To analyse student performance subject-wise, class-wise, and student-wise.
7. To identify students who are likely to fail and provide early warnings.
8. To reduce manual result calculations and save faculty time.
9. To provide a secure and user-friendly system for Admin and Faculty.

**3. Technologies Used**
Technology	Purpose
Python	Main programming language
Flask	Web application development
Pandas	Data handling and analysis
NumPy	Numerical calculations
Scikit-learn	Machine learning algorithms
Joblib	Saving trained ML models
Matplotlib	Data visualization
Seaborn	Statistical visualization
Plotly.js	Interactive charts
HTML5	Web page structure
CSS3	Web page styling
Bootstrap 5	Responsive user interface
Flask-Login	User authentication
OpenPyXL	Excel file processing

Machine Learning Algorithms
Classification algorithms:
- Logistic Regression
- Decision Tree
- Random Forest
Regression algorithms:
- Linear Regression
- Ridge Regression

**4. Software Requirements**
Component	Requirement
Operating System	Windows 10/11 or Ubuntu 22.04
Programming Language	Python 3.10 or above
Web Framework	Flask 3.x
Code Editor	Visual Studio Code / PyCharm
Browser	Google Chrome / Microsoft Edge
ML Libraries	Scikit-learn, Pandas, NumPy
Visualization	Matplotlib, Seaborn, Plotly
Frontend	HTML5, CSS3, Bootstrap
Internet	Required for initial package installation

**Hardware Requirements**
Component	Minimum Requirement
Processor	Intel Core i3 / AMD Ryzen 3
RAM	4 GB (8 GB recommended)
Storage	20 GB free space
Display	1024 × 768 resolution or higher

**5. Installation and Execution Instructions**
Follow these steps to run the project on your Windows computer.
**Step 1: Install Python**
- Download Python 3.10 or above.
- Install Python.
- Select Add Python to PATH during installation.
- Verify the installation using Command Prompt:
python --version


**Step 2: Extract the Project**
- Extract the downloaded smart_result_analysis.zip file.
- Open the extracted smart_result_analysis folder.
- Open the folder in Visual Studio Code.
**Step 3: Open the Terminal**
In VS Code, select Terminal → New Terminal.
**Step 4: Create a Virtual Environment (Recommended)**
python -m venv venv


Activate it on Windows:
venv\Scripts\activate


**Step 5: Install Required Libraries**
Run the following command:
pip install -r requirements.txt


This installs Flask, Pandas, NumPy, Scikit-learn and other required libraries.
**Step 6: Run the Application**
Execute:
python app.py
Wait until the Flask application starts successfully.
**Step 7: Open the Application**
Open Google Chrome and enter:
Local application URL
http://127.0.0.1:5000
**Step 8: Login to the Application**
The ZIP file contains these demo login credentials:
UserRole	Username	Password
Admin	     admin	    admin123
Faculty	  faculty	   faculty123

**Step 9: Upload Student Dataset**
1. Login to the application.
2. Open the Upload section.
3. Select a student result CSV or Excel file.
4. Click Upload.
5. The system validates and processes the dataset.
6. Open the dashboard to view student performance.


**6. Dataset Details**
The project includes a sample student performance dataset named:
**Dataset attributes**
Attribute          	Description
student_id	        Unique student identification
student_name	      Student name
gender	            Gender category
class	              Student class or section
subject	            Subject name
internal_marks	    Internal examination marks (0–30)
assignment_marks	  Assignment marks (0–10)
attendance	        Attendance percentage (0–100)
previous_score	    Previous examination score
final_score	        Final examination score
result	            Pass or Fail


**Dataset preprocessing:**
- Missing values are handled.
- Invalid numerical values are converted and cleaned.
- Numerical values are standardized.
- Categorical values are encoded.
- The dataset is divided into 80% training data and 20% testing data for model evaluation.
