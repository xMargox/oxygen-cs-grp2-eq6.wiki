---
<div style="text-align: justify">

## Dockerization of the Oxygen application

1. **Container OS** : There's no OS related to the build. 

2. **Python Version** : We worked with the latest version of Python : Python 3.11.

```Dockerfile
FROM python:3.11

# Create app directory
WORKDIR /app

# Copy source code
COPY Pipfile Pipfile.lock /app/

COPY src /app

# Install app dependencies
RUN pip install pipenv
RUN pipenv install --system --deploy --ignore-pipfile

CMD ["python", "main.py"]
```

---
</div>
