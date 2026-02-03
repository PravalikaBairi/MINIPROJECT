# MINIPROJECT
This repository contains a mini project on Air Quality Prediction using machine learning techniques. The goal is to analyze environmental and meteorological data to forecast the Air Quality Index (AQI) and provide insights into pollution trends
===============================
AIR QUALITY PREDICTION USING MACHINE LEARNING
===============================

 PROJECT OVERVIEW
--------------------
This project presents a web-based air quality prediction system that forecasts pollution levels using historical and environmental data. By applying machine learning models such as SVM, Decision Tree, Random Forest, and Linear Regression, the system predicts the Air Quality Index (AQI) and displays it via an interactive user interface.


FEATURES
------------
-  Secure User and Admin Authentication
-  AQI Prediction using ML models: SVM, Decision Tree, Random Forest, Linear Regression
-  Visualization: pair plots, maps, trends
-  Location-based prediction
-  Dataset viewer and management (Admin)
-  Real-time AQI predictions with stored results

 PROJECT STRUCTURE
---------------------
Air_quality/
│
├── templates/
│   └── users/
│       ├── AdminLogin.html
│       ├── base.html
│       ├── index.html
│       ├── lr.html                     # Linear Regression result page
│       ├── rf.html                     # Random Forest result page
│       ├── svm.html                    # SVM result page
│       ├── pair_plots.html            # Data visualizations (pair plots)
│       ├── prediction_form.html       # Form for user input
│       ├── result.html                # Model prediction result view
│       ├── userbase.html
│       ├── UserHomePage.html
│       ├── viewdataset.html           # Dataset preview
│       ├── UserLogin.html
│       ├── UserRegistrations.html
│
├── users/
│   ├── algorithms/                    # ML models and prediction logic
│   │   ├── _init_.py
│   │   └── (other model scripts: rf_model.py, svm_model.py, etc.)
│   ├── _pycache_/
│   ├── _init_.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py                       # Django forms for user inputs
│   ├── models.py                      # Django models (User, AQI data etc.)
│   ├── tests.py
│   ├── UserRegisterActions.py        # Registration logic
│   └── UserRegisterActions_function.py
│
├── Air_quality/                       # Main Django project config folder
│   ├── _init_.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py                        # URL routing
│   └── wsgi.py
│
├── db.sqlite3                         # Default SQLite database
├── manage.py                          # Django management script
├── requirements.txt                   # Python dependencies
└── README.txt                         # Project documentation

 TECHNOLOGYS USED
-------------------

| Area         | Tech Stack                     |
|--------------|--------------------------------|
| Frontend     | HTML, CSS, JavaScript          |
| Backend      | Python, Django                 |
| ML Models    | scikit-learn (SVM, RF, LR)     |
| Database     | SQLite                         |
| Visualization| matplotlib, seaborn            |

INSTALLATION
----------------
# Setup Instructions

```bash
# Step 1: Clone the project
git clone <your_repo_url>
cd Air_quality

# Step 2: Set up virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Step 3: Install dependencies
pip install -r requirements.txt

# Step 4: Run migrations
python manage.py makemigrations
python manage.py migrate

# Step 5: Start the server
python manage.py runserver
Open your browser and go to http://127.0.0.1:8000

 MACHINE LEARNING MODELS
---------------------------
- Support Vector Machine (SVM)
- Decision Tree (DT)
- Random Forest (RF)
- Linear Regression (LR)
- Evaluation Metrics:
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

 FUTURE WORK
---------------
- Integrate GNNs for spatial data modeling.

-Add REST API for mobile app access.

-Add advanced analytics dashboard.

-Real-time IoT sensor data support.

CREDITS
----------------
Developed by: [B.Pravalika,V.Uday Prakash,B.Ganesh]
Institution: [Nalla Narsimha Reddy Group of institutions]
Guide/Supervisor: [Dr.A.Prashanthi]

LICENSE
-----------
This project is open-source for educational and personal research purposes only.
Do not use commercially without permission.

CONTACT
----------
For issues or contributions, please contact: [pravalikabairy05@gmail.com]
