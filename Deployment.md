Google Cloud Deployment

https://cloud.google.com/appengine/docs/standard/python/getting-started/python-standard-env

In the root directory for the app:

1. Add app.yaml
2. Add appengine_config.py
3. Create new folder: lib

**app.yaml**

The `libraries` configuration is optional and only needed for third-party modules that aren't included in the Google Cloud SDK. In this case, the ssl lib is an example.

The script path is in dot notation. For any script, be sure the value is the path to the object needed. 
```
runtime: python27
api_version: 1
threadsafe: true

handlers:
- url: /*
  script: trashtalk.app

libraries:
- name: ssl
  version: latest
```

**appengine_config.py**

This configuration helps us configure the path that the SDK uses to communicate with our requirements. All modules will be installed to the `lib` directory. Once configured, this directory is uploaded to the server by the SDK.
```
from google.appengine.ext import vendor

vendor.add('lib')
```

## Deploy
Once all of the above files and folders are configured, make sure you've installed and configured the [Google SDK](https://cloud.google.com/appengine/docs/standard/python/download).

```
# Google Cloud only uses Python 2.7 by default. Use -p flag if you need to specify which python
virtualenv venv

pip install -t lib -r requirements.txt
source venv/bin/activate

# Skip if you've just setup the SDK, it should be ready. If you need to re-initialize it:
gcloud init

# Run the dev server to test that everything works
dev_appserver.py app.yaml
```

Keep this running as you make changes and develop the app. After debugging/updating the app, you're ready to deploy it:

```
gcloud app deploy
```