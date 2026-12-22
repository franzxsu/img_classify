# classiFye

An image classifier you teach yourself: name your classes, for example dogs and cats, upload pictures for each one, and the cloud learns to tell them apart. The uploading is built, the learning is not.

Written by hand in January and February 2025, without AI.

<img src="docs/classifye.png" width="640" alt="The page with two classes, dogs and cats, and a file picker for each">

## What works

- **Classes and uploads:** add as many classes as you like and upload pictures for each. Every class gets its own folder in Amazon S3.
- **Preparing the pictures:** `run_preprocess.py` starts a job on Amazon SageMaker with the script in `preprocess.py`. It resizes every picture to 224 × 224 and makes six turned, shifted and zoomed copies of it.
- **Training and guessing** were never built. `/train` and `/predict` only give a sample answer. It's always a dog, 69.420% sure.

## Run it

You need [Node.js](https://nodejs.org/en/download/) and an AWS account.

1. Download this repo and open a terminal in its folder.
2. Make an S3 bucket and write its name into `routes/routes.js`, where it says `img-classification`. The region there is `ap-southeast-2`, change it if yours is a different one.
3. Log in to AWS on your computer with `aws configure`.
4. Make an empty folder called `uploads`. The pictures wait there on their way to S3.
5. Install and start:
   ```
   npm install
   npm start
   ```
6. Open http://localhost:3000 in your browser.

## Preparing the pictures

This part needs Docker and a SageMaker role. Put your own account number wherever it says `YOUR_AWS_ACCOUNT_ID`.

```
docker build -t sklearn-processing .
docker tag sklearn-processing:latest YOUR_AWS_ACCOUNT_ID.dkr.ecr.ap-southeast-2.amazonaws.com/sklearn-processing:latest
docker push YOUR_AWS_ACCOUNT_ID.dkr.ecr.ap-southeast-2.amazonaws.com/sklearn-processing:latest
python run_preprocess.py
```

`run_preprocess.py` still has the names of my role, my bucket and my Docker image in it, so change those too.

## What is where

| | |
| --- | --- |
| `server.js`, `routes/`, `views/`, `public/` | the website, Node.js and Express |
| `preprocess.py`, `Dockerfile` | what runs in the cloud |
| `run_preprocess.py` | starts it |
