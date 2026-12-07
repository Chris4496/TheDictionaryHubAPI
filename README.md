# The Dictionary Hub API

FastAPI backend service powering **[The Dictionary Hub](https://dictionary.chriskwok.dev)**, scraping and normalizing word definitions, pronunciations, examples, synonyms, and antonyms from multiple online dictionaries.

- **Frontend Repo:** [Chris4496/TheDictionaryHub](https://github.com/Chris4496/TheDictionaryHub)
- **Live App:** [dictionary.chriskwok.dev](https://dictionary.chriskwok.dev)

## Tech Stack

- Python, FastAPI, Uvicorn
- BeautifulSoup4, Requests
- Docker & Google Cloud Build (`Dockerfile`, `cloudbuild.yaml`)

## Local Development

```bash
git clone https://github.com/Chris4496/TheDictionaryHubAPI.git
cd TheDictionaryHubAPI
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Or run with Docker:

```bash
docker build -t dictionary-hub-api .
docker run -p 8000:80 dictionary-hub-api
```
