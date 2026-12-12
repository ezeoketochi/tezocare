
# Use the official Python image
FROM python:3.12-slim

# Set the working directory inside the container
WORKDIR /app

# Install system dependencies (if needed for database drivers)
RUN apt-get update && apt-get install -y gcc libpq-dev && rm -rf /var/lib/apt/lists/*

# Copy only requirements first to leverage Docker cache
COPY requirements.txt .

# Install dependencies globally inside the container
RUN pip install --no-cache-dir --default-timeout=1000 --retries 5 -r requirements.txt

# Copy the rest of your app code
COPY . .

# Run the FastAPI app using Mangum (for Lambda) or Uvicorn (for standard)
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "80"]