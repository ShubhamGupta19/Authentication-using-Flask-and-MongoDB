# Flask sign-in and word counter

![Python](https://img.shields.io/badge/Python-25476A?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-263238?logo=flask&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-126245?logo=mongodb&logoColor=white) ![bcrypt](https://img.shields.io/badge/bcrypt-633D93)

[Example](#try-the-example) · [Architecture](#how-a-request-moves-through-the-app) · [Setup](#local-setup) · [Trade-offs](#trade-offs)

## Project overview

Register an account, sign in, and upload a UTF-8 text file to see its word count. This Flask demo stores account records in MongoDB and uploaded files on the local filesystem.

## Results and demonstration

### Try the example

Register a local test account, sign in, and upload a UTF-8 TXT file. The example below gives an expected word count you can compare with the result.

### Try a small example

1. Register at `/registration/` with a demo account and sign in at `/login`.
2. Save the following text as `example.txt` using UTF-8. Upload it from `/index`.

   ```text
   Hello,   Flask!
   One more line.
   ```

3. Expect **5 words**. Python's `str.split()` treats runs of spaces and newlines as separators and keeps punctuation attached to words.

## System architecture

#### How a request moves through the app

```mermaid
flowchart TD
    A[Registration form] --> B[Check email and username]
    B --> C[Hash password with bcrypt]
    C --> D[(MongoDB accounts)]
    D --> E[Verify login with bcrypt]
    E --> F[Set session username]
    F --> G[Save uploaded text file]
    G --> H[Split text on whitespace]
    H --> I[Render count and file name]
```

## Technology stack

### Tech stack flow

![Flask to bcrypt to MongoDB to Flask · Python](docs/tech-stack-flow.svg)

## Getting started

### Local setup

Use Windows for the existing backslash-based upload paths. In PowerShell, from the repository root, prepare an isolated environment and the parent upload directory.

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install Flask "pymongo[srv]>=3.12,<4" certifi bcrypt
New-Item -ItemType Directory -Force static\uploads
```

Start a local MongoDB server with access to `readwords.readfilecount`. Set the following variables in the same PowerShell session. The generated session key lasts for that session. For a remote database, supply your own MongoDB URI through a secret manager.

```powershell
$env:FLASK_SECRET_KEY = .\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_hex(32))"
$env:MONGO_URI = "mongodb://127.0.0.1:27017"
```

```powershell
.\.venv\Scripts\python.exe app.py
```

Visit [localhost:5000](http://localhost:5000/). Registration calls the legacy `Collection.insert()` method, which requires PyMongo 3.x.

## Testing

### Validation

Use a disposable UTF-8 text file with a known word count to validate the upload flow. Keep the walkthrough to one local session because the result state is shared.

## Limitations and future enhancements

### Scope

- The extension filter accepts DOC and DOCX files, but the reader decodes plain UTF-8. Use TXT files for meaningful counts.
- The result and download handlers share process-level state. Run the walkthrough with one local user and disposable files.

[Application routes](app.py) · [Templates](templates/) · [Dependency list](requirements.txt)

### Trade-offs

Use disposable files and a single local session. The result and download routes share application state.
