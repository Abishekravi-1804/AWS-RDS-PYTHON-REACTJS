# AWS RDS -Python-reactjs

1. GIT repo initiation 


echo "# AWS-RDS-PYTHON-REACTJS" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Abishekravi-1804/AWS-RDS-PYTHON-REACTJS.git
git push -u origin main

2nd step creating backend

mkdir auth-backend
cd auth-backend

python -m venv venv          # or: python3 -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

pip install fastapi uvicorn "psycopg2-binary" sqlalchemy
