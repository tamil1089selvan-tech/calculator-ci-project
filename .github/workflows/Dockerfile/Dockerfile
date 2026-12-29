#step 1: use python base image
FROM python:3.12-slim

#step 2: set working directory
WORKDIR /app

#step 3: copy file to working directory
COPY . .

#step 4: install dependencies
RUN  python -m pip install --no-cache-dir -r requirement.txt

#step 5: run calculator application
CMD ["python", "calculator.py"]