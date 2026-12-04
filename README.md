# Student Marks Prediction Using Machine Learning

## Project Overview

A Machine Learning-based web application that predicts a student's expected percentage based on the number of hours they study per day.

## Technologies Used

- Python
- Machine Learning
- NumPy
- Pandas
- Flask
- HTML/CSS
- Joblib

## Features

- User-friendly web interface
- Study hours input
- Marks percentage prediction
- Input validation
- Saves prediction results into a CSV file

## Project Structure

```text
Student-Marks-Prediction/
│
├── app.py
├── desktop.pkl
├── requirements.txt
├── README.md
├── .gitignore
└── templates/
    └── index.html
```

## How to Run the Project

1. Clone this repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Run the Flask application:

```bash
python app.py
```

4. Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## How It Works

1. Enter the number of study hours.
2. Submit the input.
3. The trained Machine Learning model predicts the expected marks percentage.
4. The prediction is displayed on the website.
