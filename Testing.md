In the future, regression may possibly be automated, but in the meantime, here's a list of test cases to run through.


## Synchronization

### Sync a particular bucket

Sync a particular bucket so that COMS tracks all of the files in the corresponding S3 bucket.

#### 📝 Preconditions

* There is a COMS bucket that links to an existing S3 bucket

#### 🟢 Test case: upload some files to a particular bucket

1. Create a COMS bucket (i.e. `PUT /bucket`) and save the `bucketId`
	* Test both versioned and non-versioned buckets (in a separate test, of course)
2. Upload some files directly via S3
3. `GET /bucket/:bucketId/sync`
4. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `{number of files uploaded via S3}`
	* Continue to call the endpoint every few seconds until returns `0`
##### Pass criteria
* `{number of files in S3}` `=== {number of files in COMS bucket}`
* `{names of files in S3} === {names of files in COMS bucket}`


### Sync the default bucket

Sync the default bucket so that COMS tracks all of the files in the corresponding S3 bucket.

#### 📝 Preconditions

* COMS has been configured with a default S3 bucket

#### 🟢 Test case: upload some files to the default bucket

1. Upload some files directly via S3
2. `GET /sync`
3. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `{number of files uploaded via S3}`
	* Continue to call the endpoint every few seconds until returns `0`
##### Pass criteria
* `{number of files in S3} === {number of files in default COMS bucket}`
* `{names of files in S3} === {names of files in default COMS bucket}`

### Sync a particular object

Sync a particular object so that COMS tracks all of the changes in the corresponding S3 object.

#### 📝 Preconditions

* COMS has been configured with a default S3 bucket

#### 🟢 Test case: sync new version of existing object to COMS

1. Create a COMS bucket (i.e. `PUT /bucket`) and save the `bucketId`
2. Upload file via COMS API (i.e. `PUT /object`)
3. Overwrite just-uploaded file with a newer version directly via S3
4. `GET /object/:objectId/sync`
5. Call `GET /sync/status` every few seconds
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
##### Pass criteria
* `{content of file uploaded via S3} === {content of file retrieved via COMS}`
* `{latest version ID of file on S3} === {latest version ID of file on COMS}`


