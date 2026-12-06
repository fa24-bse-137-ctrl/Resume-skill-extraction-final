# Resume Skill Extractor: Streamlit deployment folder

This folder is a self-contained deployment bundle. It includes the Streamlit app, the source modules it imports, the trained model files, and sample resumes.

## Upload to GitHub

Create a new GitHub repository and upload the **contents of this folder** to the repository root. `app.py`, `requirements.txt`, `models/`, `src/`, and `sample_resumes/` should appear at the top level. Do not upload the parent ML project folder around this folder.

## Deploy

In Streamlit Community Cloud, create an app and select your repository, branch, and `app.py` as the app file. The dependency file is next to the app. The app uses the included trained model files and does not download a dataset or model at startup.

The interface displays only the predicted professional category, the number of detected skills, and skills in these groups: Sales & Marketing, Technical Development, Programming Languages, Design & Creative, and Soft Skills. Technical Development combines the existing software development, engineering, cloud/IT, data engineering, and data science groups.

Keep `scikit-learn==1.9.1` unchanged because the trained models were saved with that version.
