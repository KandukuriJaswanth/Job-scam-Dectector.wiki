Welcome to the Job-scam-Dectector wiki!

# **Introduction**
Fake job postings are a growing concern in the digital age, leading to financial and emotional distress for job seekers. This project utilizes Machine Learning (ML) and Flask to detect fraudulent job postings. The front-end is developed using HTML (sai.html), while the back-end is powered by Flask (app.py). The application is deployed on AWS SageMaker, utilizing S3, IAM roles, and VPC for cloud-based inference and data storage.

# **Project Workflow**
1. Code Development in VS Code
The application is structured into two main components:

Front-End (sai.html)

A simple HTML page where users input job details.
The form is connected to Flask, which sends the data to the ML model for predictions.
Back-End (app.py - Flask)

A Python Flask server that receives job posting details from the front-end.
It loads the pre-trained ML model and returns whether the job is real or fake.
2. Deploying Code on AWS SageMaker
AWS SageMaker is used to deploy and serve the machine learning model. The steps involved are:

Creating a SageMaker Notebook Instance

Open AWS SageMaker → Create a Jupyter Notebook instance
Upload the trained model and necessary scripts
Deploying the ML Model as an Endpoint

Convert the model into a SageMaker inference endpoint
Ensure it accepts input from the Flask API
3. Connecting with S3 Bucket
Amazon S3 is used for storing datasets and model artifacts.

Creating an S3 Bucket

Navigate to AWS S3 → Create a new bucket
Upload datasets, trained model, and logs
Granting SageMaker Access

Configured IAM roles and policies to allow SageMaker access to S3
4. Configuring IAM Role & VPC
To securely run SageMaker in a controlled environment, IAM roles and VPC configurations are necessary.

IAM Role Creation

Created an IAM role with permissions for:
SageMaker (to deploy models)
S3 (to access stored files)
EC2 (for hosting services)
VPC Configuration

Ensured SageMaker is connected to a secure Virtual Private Cloud (VPC)
Allowed necessary inbound and outbound rules for accessing the model
5. Running the Flask Application
After setting up AWS services, the Flask application (app.py) is executed.

Starting the Flask Server

# **Launched the Flask app using:**
sh
Copy
Edit
python app.py
Connected sai.html to Flask for sending job details
Sending Data to SageMaker

Flask sends the user-input job details to SageMaker endpoint
The ML model processes the data and returns predictions
6. Testing & Validation
The system was tested using real and fake job postings to evaluate its accuracy.

Input: Job description, company name, and other details
Output: Classification as Real or Fake job
Challenges Faced

# **Several challenges were encountered during development and deployment:**

Handling Large Datasets: Uploading and processing job data in AWS required optimization.
IAM Role Permissions: Managing secure access between S3, SageMaker, and EC2 was complex.
SageMaker Model Deployment: Ensuring real-time inference while keeping costs minimal.
Conclusion
The Fake Job Detection System successfully detects fraudulent job postings using a Flask-based front-end and a machine learning model deployed on AWS SageMaker. By leveraging S3, IAM, and VPC, the application achieves scalability, security, and real-time inference.

Future Enhancements:
Improving model accuracy with larger datasets
Adding user authentication for security
Deploying as a full-scale web application
