This project is an end-to-end system designed to analyze student lifestyle and skill data to provide performance insights and personalized career guidance. It combines machine learning, full-stack development, and AI-based analysis to simulate a real-world intelligent decision-support system.
Key Features:
Predicts student performance using lifestyle and behavioral inputs
Identifies at-risk students based on model predictions
AI-powered career guidance with dynamic skill assessment
Interactive dashboard for tracking performance and progress
Multi-session tracking with historical comparison
Machine Learning Module:
Built using Linear Regression to generate a wellness score (0–100) based on 14 lifestyle factors
Implemented Random Forest Classifier to categorize students into:
Poor (<50)
Average (50–74)
Good (75+)
Model trained and validated on datasets of 1,000 and 5,000 records
Includes preprocessing pipeline (imputation, encoding, scaling)
Career Guidance Module:
Dynamic quiz generation using OpenAI API based on selected career roles
Evaluates users across 5 dimensions:
Technical Knowledge
Problem Solving
Domain Awareness
Learning Aptitude
Career Clarity
Implements multi-agent pipeline for:
Skill analysis
Career alignment scoring
Personalized recommendations
Supports adaptive difficulty across multiple sessions
