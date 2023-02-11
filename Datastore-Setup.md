# Instructions for setting up Google Datastore on your local

## Connect to remote datastore
* Find the service account that your project will use to connect with by running this gcloud command:

     `gcloud app describe`
* Create a json key for that service account in Google Cloud Console
* Set a variable in your terminal to reference the location of the downloaded json key:

     `export GOOGLE_APPLICATION_CREDENTIALS=filepath.json`

## Emulator Setup (this is a local database)

You will need to start your emulator with the following command:

    gcloud beta emulators datastore start --data-dir=. --project test --host-port "localhost:8001"

Use the following code in main.py:

    import os
    if os.getenv('GAE_ENV', '').startswith('standard'):
        # production
        datastore_client = datastore.Client()
    else:
        os.environ["DATASTORE_DATASET"] = "test"
        os.environ["DATASTORE_EMULATOR_HOST"] = "localhost:8001"
        os.environ["DATASTORE_EMULATOR_HOST_PATH"] = "localhost:8001/datastore"
        os.environ["DATASTORE_HOST"] = "http://localhost:8001"
        os.environ["DATASTORE_PROJECT_ID"] = "test"

        datastore_client = datastore.Client(
            project="test"
        )