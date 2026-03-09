# AI Experts Assignment (Python)

## How to Run Tests Locally

1. Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the test suite:

```bash
python -m pytest -v
```

## How to Build and Run Tests with Docker

1. Build the Docker image:

```bash
docker build -t ai-experts-assignment-3 .
```

2. Run the tests inside the container:

```bash
docker run --rm ai-experts-assignment-3
```