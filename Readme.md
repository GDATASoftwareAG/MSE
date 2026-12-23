# Malware Sample Exchange (MSE)

The **Malware Sample Exchange (MSE)** provides a modern alternative to [Virex](https://github.com/NextSecurity/virex), to exchange malware samples between AV industry partners. It is easy to set up and supports cloud-native workflows.

See the blog post for a longer introduction: [A modern Sample Exchange System](https://www.gdatasoftware.com/blog/2020/10/36410-a-modern-sample-exchange-system)

Our idea is to provide a standardized exchange system which meets the following criteria:

- The ability to choose only the malware samples you need. 
- The ability for partners to filter before the download.
  - SHA256 
  - Categories which can include, but is not limited to, the target platform or specific detections.
- Easy to consume API and built on current web standards ([OpenAPI](https://www.openapis.org/))
- Easy to set up in a few minutes, so that every exchange partner is able to host it with little added effort.
- Specific sample sets per partner

## HTTP API

The **Malware Sample Exchange** service is [OpenAPI](https://www.openapis.org/) compatible and exposes an API description that can be used to automatically generate a client for a programming language.

HTTP API Web UI: `http://{}/swagger/index.html`

HTTP API Json description: `http://{}/swagger/v1/swagger.json`

Exposed End-Points:

|Route|Parameter|Example|Basic Auth|Description|
|-----|---------|-------|--------------|-----------|
|/swagger/index.html|-|-|No|Shows the OpenAPI web interface|
|/swagger/v1/swagger.json|-|-|No|OpenAPI json description|
|/v1/list|start (required), end (optional)| /v1/list?start=2020-09-23 |Yes (user:password) |Fetch list with available samples
|/v1/download|token (required)| /v1/download?token=eyJ0eX... |No |Download a sample with a token from the list

## Usage

For example, by executing:

```bash
# Get all samples for the user "testuser" in the time range 2020-09-23 until now
curl -u "testuser:somenicepassword" -X GET -k -i 'http://localhost:8080/v1/list?start=2020-09-23'
```

you will receive
a list of [JWT](https://jwt.io/) tokens, which generally have the format ```aaaa.bbbbbbbb.cccc``` of three base64 encoded sections that are separated
by dots. The first section are header information, declaring the structure as JWT and the used hash algorithm. The second part is the
actual payload that contains expiration date of the token, SHA256, file size and the platform. The third part is a signature that guarantees that the JWT is valid.
If after checking that the sample is not already part of your collection and you have interest in the reported platform,
you can download it with: 

```bash
# Download a specific sample
curl -X GET -k "http://localhost:8080/v1/download?token=$PUT_TOKEN_HERE"
```

No authentication is needed for the download, as the [JWT](https://jwt.io/) is signed and as such authenticates the request.

The list-endpoints returns a list of Json data structure which contains a JTW for each sample. How a JWT is decoded is shown below.

```bash
# Decode a JWT from the list-endpoint
TOKEN="eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJleHAiOjE2MTk1MTc4NzMsInNoYTI1NiI6IjA1YzIyNDU1Zjc3YjVmOTIxY2I1ZWIyM2FkZDBkYjkwNzc3NjljMGNhY2I4NDBjNDYwZjQxZDlhODM1NzkyOWYiLCJmaWxlc2l6ZSI6MTIzNDUsInBsYXRmb3JtIjoiUERGIiwicGFydG5lciI6InRlc3R1c2VyIn0.pACN0JaMnSoA0Dnk1lXk77BU9krCawnRkXAVTDTDKahXT9HKleAfuK8ngZ62SauOj-pGXkO2m3ijH2x3PNRl1A"
# Split the token in its three parts at '.'
ARRAY=(`echo $TOKEN | tr '.' ' '`)

# Decode header
echo "HEADER:"
echo ${ARRAY[1]} | base64 -d
# Output:
# {"typ":"JWT","alg":"HS512"}

# Decode the payload
echo "PAYLOAD:"
echo ${ARRAY[2]} | base64 -d
# Output:
# {"exp":1619517873,"sha256":"05c22455f77b5f921cb5eb23add0db9077769c0cacb840c460f41d9a8357929f","filesize":12345,"platform":"PDF","partner":"testuser"}


# Decode signatrue (not printable)
echo "Signature:"
echo ${ARRAY[3]} | base64 -d
# Output:
# ��Ж��*�9��U��T�J�k      ёpL4�)�WO�ʕ���'���I��
```

## Upgrade notes (breaking changes)

Version 0.9.0 contains security fixes. They change the behavior of the MSE compared to 0.8.x. Check the following points
before you update an existing installation:

1. **`Token:Secret` is required.** There is no default value anymore. The MSE refuses to start, if the secret is empty, a
   well-known example value or shorter than 64 bytes. Set a random secret, e.g. via the environment variable
   `Token__Secret` (generate one with `openssl rand -base64 64`). Rotating the secret invalidates already issued
   download tokens. Partners have to fetch the list again. Logins are not affected, they use Basic Auth.
2. **The Docker image does not contain a partner configuration anymore.** The `shareconfig.yml` with the example user
   `testuser` is no longer shipped. Provide your own partners: mount your `shareconfig.yml` and set `Config__FilePath`, or
   set `Config__Url`. Without one of them, the MSE does not start and prints an error. The example file
   [shareconfig.example.yml](./src/MalwareSampleExchange.Console/shareconfig.example.yml) is only used for local
   development.
3. **The Docker image does not run as root anymore**, but as user `app` with UID `1654`. If you upload samples to the
   backend `File`, the storage volume must be writable for this user (see [Configuration](#configuration)).
4. **Stricter validation.** The `sha256` of all endpoints must be a valid SHA256 (64 hex characters). Uploads
   (`PUT /v1/sample`) are only stored, if the content matches the given `sha256`. Sample metadata
   (`POST /v1/export-sample`) is only accepted for a `SampleSet` that is configured for at least one partner. Invalid
   metadata, which has been stored before, is skipped in the list. Remove it from the MongoDB, e.g. find it with
   `db.Sample.find({ Sha256: { $not: /^[0-9a-fA-F]{64}$/ } })`.
5. **Invalid or forged download tokens** are answered with 400 or 401 instead of 500.
6. **The example Kubernetes deployment changed.** The Mongodb is no longer exposed via NodePort 32001 and runs with
   authentication. The secret `mse-secrets` needs the additional keys `MONGO_INITDB_ROOT_PASSWORD` and
   `MongoDb__ConnectionString` (see [Kubernetes Deployment](#kubernetes-deployment)). If you derived your deployment from the
   old example, make sure that your Mongodb requires authentication and is not reachable from untrusted networks. Enabling
   authentication on an existing Mongodb data directory does not create users automatically. Create the user for the MSE
   with `mongosh` first. The MSE container runs as UID `1654` with a read-only root filesystem, no capabilities and
   `allowPrivilegeEscalation: false`. Only the sample storage and `/tmp` (an `emptyDir` for buffered uploads) are writable.

### MongoDB and Kubernetes changes

1. **MongoDB 4.4 or newer is required**, because of the update of the MongoDB driver.
2. **The example Kubernetes deployment did not persist the database.** The volume of the MongoDB container was mounted
   at the wrong path, so the metadata was lost when the pod was recreated. It is now stored on its own volume
   (`/mnt/sampleexportmongodb` on the node). If you use the old example or derived your deployment from it, **back up the
   database before you apply the new one**, because applying it recreates the pod with an empty database:

   ```bash
   # Before the update
   kubectl exec deployment/mse -c mongodb -- sh -c \
     'mongodump -u mse -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --db Sample --archive' > mse.archive
   # After the update, when the new pod is ready
   kubectl exec -i deployment/mse -c mongodb -- sh -c \
     'mongorestore -u mse -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --archive' < mse.archive
   ```

## Setup

There are several methods to setup MSE in production or for testing.

### Kubernetes Deployment

An example deployment for Kubernetes if given in [k8s-deployment.yaml](./k8s-deployment.yaml).

For ease of use, it uses a NodePort to expose the REST service to the network. If you already have K8S cluster with an ingress/load-balancer, use it instead of the NodePort.

The Mongodb runs in the same pod as the MSE with authentication enabled. It is **not** exposed to the network, because an
exposed Mongodb gives everyone access to the sample meta data. Use `kubectl port-forward` to reach it from your machine.
Never expose a Mongodb without authentication, especially not via a NodePort or LoadBalancer.


- Samples are stored here: `/mnt/sampleexportstorage`
  - The folder has to be created before the deployment
- The database is stored here: `/mnt/sampleexportmongodb`
- REST API will be reachable under: `http://{your k8s host}:32000`
- Mongodb for meta-data is only reachable inside the pod and via `kubectl port-forward deployment/mse 27017:27017`

You can find the latest image on Docker Hub: [Sample-Exchange Docker Image](https://hub.docker.com/r/gdatacyberdefense/sampleexchange/tags?page=1&ordering=last_updated)

The MSE needs a secret to sign the download tokens and the credentials of the Mongodb. Create them before the deployment. The example deployment also contains
a ConfigMap with the example partner `testuser`, which is only meant for local testing. Replace it with your own partners
before you use real data.

```bash
# Create the secret for signing the tokens and the Mongodb password
# (hex encoded, so that it can be used in the connection string without escaping)
SECRET=$(openssl rand -base64 64 | tr -d '[:space:]')
MONGO_PASSWORD=$(openssl rand -hex 24)
kubectl create secret generic mse-secrets \
  --from-literal=Token__Secret="$SECRET" \
  --from-literal=MONGO_INITDB_ROOT_PASSWORD="$MONGO_PASSWORD" \
  --from-literal=MongoDb__ConnectionString="mongodb://mse:${MONGO_PASSWORD}@localhost:27017/?authSource=admin"

# Deploy to k8s
kubectl apply -f k8s-deployment.yaml

# Fill with example data (the Mongodb is reached via port-forward)
kubectl port-forward deployment/mse 27017:27017 &
python3 ./src/FillMongoWithTestData/main.py -s "/mnt/sampleexportstorage" \
  -m "mongodb://mse:${MONGO_PASSWORD}@localhost:27017/?authSource=admin"

# Fetch list with samples (set date to current)
curl -u "testuser:somenicepassword" -X GET -k -i 'http://localhost:32000/v1/list?start=2020-09-23'

# Remove all k8s resources (does not remove /mnt/sampleexportstorage and /mnt/sampleexportmongodb)
kubectl apply/delete -f k8s-deployment.yaml
```


### Local test setup

The exchange API is in need of a Mongodb for storing sample meta data. You can start a database with the following command:
`docker run -d -it --rm -p 127.0.0.1:27017:27017 mongo`.
Bind the port to `127.0.0.1` as shown. Without it, Docker publishes the unauthenticated database on all network interfaces of
your machine. If you need authentication, add `-e MONGO_INITDB_ROOT_USERNAME=<user> -e MONGO_INITDB_ROOT_PASSWORD=<password>`
and set `MongoDb__ConnectionString="mongodb://<user>:<password>@localhost:27017/?authSource=admin"` for the MSE.

Make sure that the folder `/mnt/sampleexportstorage/` exists and execute the Python script located in this repository by typing
`python3 ./src/FillMongoWithTestData/main.py -s "/mnt/sampleexportstorage/" -m "mongodb://localhost:27017"`.

This scripts creates three benign test samples on the share and adds meta data to the Mongodb.
Now you can start up Exchange API by changing to directory `./src/MalwareSampleExchange.Console/` and typing:

```bash
export Token__Secret="$(openssl rand -base64 64 | tr -d '[:space:]')"
export ASPNETCORE_ENVIRONMENT=Development
dotnet run
```

The environment `Development` loads the [appsettings.Development.json](./src/MalwareSampleExchange.Console/appsettings.Development.json),
which uses the example partner `testuser` (password `somenicepassword`) from
[shareconfig.example.yml](./src/MalwareSampleExchange.Console/shareconfig.example.yml). This partner is only available in
this local setup. If you start the MSE in your IDE, set the same environment variables in the run configuration.

## Configuration

To configure the MSE itself, the [appsettings.json](./src/MalwareSampleExchange.Console/appsettings.json) is used.
```json
{
  "Token": {
    "Secret": "", // Required. The global secret used to "sign" the JWTs. Only you must know it. At least 64 bytes of random data, there is no default.
    "Expiration": "1.00:00:00" // The expiration timespan with format "d.hh:mm:ss". If the time expired, the token is invalid and cannot be used anymore. 
  },
  "Upload": {
    "AllowPartnerToUpload": "" // allow a single partner to be able to upload
  },
  "Config": {
    "Url": "https://url", // the url is used to download partners config as json, if not provided fallback to file
    "FilePath": "shareconfig.yml" // The file used to configure users and sample-sets.
  },
  "MongoDb": {
    "ConnectionString": "mongodb://localhost:27017", // Connection string to the MongoDB. Use credentials, if the MongoDB is not only reachable locally, and set it via MongoDb__ConnectionString instead of the file.
    "DatabaseName": "Sample", // Database name in the MongoDB.
    "CollectionName": "Sample" // Collection name in the MongoDB database.
  },
  "Storage": {
    "Backend": "File", // Allows to store sample on file system or in S3, possible values: File, S3, and Url. 
    "Path": "/mnt/sampleexportstorage" // Path to the actual samples, only required for backend File.
  }
}
```
The MSE refuses to start, if `Token:Secret` is empty, a well-known example value or shorter than 64 bytes. Generate one e.g. with `openssl rand -base64 64`.

All settings can be overwritten by **environment variables**. This is useful, if you want to run the Docker image directly of in Kubernetes, where editing the `appsettings.json` is not feasible.
For example `Token__Secret="<random value>"`. The delimiter for sub-sections is the **double underscore** `__` in env. vars.

The `Storage` must have a specific folder structure. All files have to be named after their **SHA256**. The folder structure consists of the first hex byte of the SHA256, which contains the second hex byte of the SHA256 as a sub-folder. In the sub-folder the sample itself is stored.

```
# Example of the expected sample structure
/mnt/sampleexportstorage
  - /00
    - /00
      - /00002455f77b5f921cb5eb23add0db9077769c0cacb840c460f41d9a8357929f
      - ..
    - /01
    - ..
    - /FF
  - /01
  - ..
  - /FF
```

The Docker image does not run as root, but as the user `app` with the UID `1654`. A mounted storage for the backend `File` is
read by this user. If samples are uploaded (`PUT /v1/sample`), the storage volume must be **writable for UID 1654**, e.g. with
`chown -R 1654:1654 /mnt/sampleexportstorage` or, in Kubernetes, with `securityContext.fsGroup: 1654`. Otherwise the upload
fails with a 500. If you set another user (`docker run --user`, `runAsUser`), the volume must be writable for that user instead.

Sample metadata (`POST /v1/export-sample`) is only accepted for a valid SHA256 and for a `SampleSet` that is configured for at
least one partner in the `shareconfig.yml`. Add the sample set to a partner before samples are imported into it.

On upload, the content is verified against the given `sha256`. A sample is only stored, if its SHA256 matches, otherwise the
upload is rejected with a 400.

The Docker image does **not** contain a partner configuration. Mount your own `shareconfig.yml` and set `Config__FilePath`
(e.g. `Config__FilePath=/config/shareconfig.yml`), or provide the configuration via `Config__Url`. Otherwise the MSE does
not start.

For the configuration of users and their corresponding data sets, a `shareconfig.yml` is used (see [shareconfig.example.yml](./src/MalwareSampleExchange.Console/shareconfig.example.yml)). The MongoDB does not know about any users, it only contains samples which belong to a set.

```yaml
# Example sharedconfig.yaml with two exchange partners
Partners:
- Name: partner1 # Name of the exchange partner
  Password: 466fef588adae318d7f50541982785daaf61d51b5c47101c1c751fbd717dd9e8 # Password Hash
  Salt: 79b48cd1d1ed8fa129c58c5c2d0633b3f9d46087feb8b0165a5ed560356db894 # Password Salt
  Enabled: Yes # Is the exchange with the partner enabled?
  Sampleset: Classic # Which set it shared with the partner?
  IncludeFamilyName: Yes # Allows to include a family into the token

- Name: partner2
  Password: c5363549da9f03d8da44db70ec12ca5dce8078d4cb5fda1d7ecadd4372031539
  Salt: 8ec1690da1bf1baad62a20c0db8e4ad26205ec577b741ccc8b1e2e834670a5e4
  Enabled: No
  Sampleset: Extended
  IncludeFamilyName: no
```

The [main.py](./src/FillMongoWithTestData/main.py) is an example script, which show how the MongoDB is filled with samples to share. It does two things. First it moved the sample itself to the sample folder, as described above. Second, it inserts the needed meta-data for the sample into the MongoDB. This is all that is needed to be able to share the sample with a partner.

```python
#!/usr/bin/python3

import hashlib
import pymongo # sudo pip install pymongo
import datetime
import os
import sys, getopt

def put_string_into_db(sha256, platform, file_size, sample_set, mongo_collection, family_name):
    current_iso_datetime = datetime.datetime.utcnow()
    entry = {
                "_id": f"{sha256}:test",                  # Unique ID 
                "Sha256": sha256,                         # SHA256 of the sample
                "Platform": platform,                     # Free to set and not a not a fixed set. E.g. "EXE_PE32", "Mobile", "PDF" ...
                "Imported": current_iso_datetime,         # Date-time, when the sample was added
                "FileSize": file_size,                    # File size in bytes
                "DoNotUseBefore": current_iso_datetime,   # Do not share before this date-time
                "SampleSet": sample_set,                  # Which set the samples belongs to
                "FamilyName": family_name                 # Custom FamilyName
            }
    mongo_collection.insert_one(entry)


def hash_string_and_save_to_file_in_folder(hash_target, folder):
    sha256_of_string = hashlib.sha256(hash_target.encode('utf-8')).hexdigest()
    file_path = f"{folder}/" + f"{sha256_of_string[0:2]}/" + f"{sha256_of_string[2:4]}/" + sha256_of_string
    os.makedirs(os.path.dirname(file_path), exist_ok=True)
    file = open(file_path, 'w+')
    file.write(hash_target)
    file.close()
    return sha256_of_string


def main(argv):
    destination_folder = ''
    mongo_url = ''
    help = 'main.py -s <storage folder> -m <mongodb url>'

    try:
        opts, args = getopt.getopt(argv, "hs:m:", ["storage=", "mongodb="])
    except getopt.GetoptError:
        print (help)
        sys.exit(2)

    for opt, arg in opts:
      if opt == '-h':
         print (help)
         sys.exit()
      elif opt in ("-s", "--storage"):
         destination_folder = arg
      elif opt in ("-m", "--mongodb"):
         mongo_url = arg

    string_1 = '"Your focus determines your reality." – Qui-Gon Jinn'
    string_2 = '"Do. Or do not. There is no try." – Yoda'
    string_3 = '"In my experience there is no such thing as luck." – Obi-Wan Kenobi'

    mongo_client = pymongo.MongoClient(mongo_url)
    mongo_db = mongo_client["Sample"]
    mongo_collection = mongo_db["Sample"]

    sha256_1 = hash_string_and_save_to_file_in_folder(string_1, destination_folder)
    sha256_2 = hash_string_and_save_to_file_in_folder(string_2, destination_folder)
    sha256_3 = hash_string_and_save_to_file_in_folder(string_3, destination_folder)
    put_string_into_db(sha256_1, "PDF", 12345, "test", mongo_collection, "family2")
    put_string_into_db(sha256_2, "PE32", 67890, "test", mongo_collection, "family1")
    put_string_into_db(sha256_3, "AND", 112233, "test", mongo_collection, "family1")

if __name__ == '__main__':
    main(sys.argv[1:])
```

## Build and Release

A GitHub action builds on every push and pull request. A new Docker image will be pushed to the Docker Hub.

 To release a new version, push a tagged version like this:

```bash
git tag -a 1.0.0 -m "Release version 1.0.0"
git push origin 1.0.0
```

Replace with the corresponding version.
