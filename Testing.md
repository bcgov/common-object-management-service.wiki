In the future, regression may possibly be automated, but in the meantime, here's a list of test cases to run through.


## Synchronization

- [Sync a particular bucket](#sync-a-particular-bucket)
	- [🟢 Test case: create COMS bucket for S3 bucket with existing objects](#-test-case-create-coms-bucket-for-s3-bucket-with-existing-objects)
	- [🟢 Test case: directly uploading files via S3](#-test-case-directly-uploading-files-via-s3)
	- [🟢 Test case: reusing existing `coms-id` tags](#-test-case-reusing-existing-coms-id-tags)
	- [🟢 Test case: reusing existing `coms-id` tags in a soft-deleted file (versioned bucket)](#-test-case-reusing-existing-coms-id-tags-in-a-soft-deleted-file-versioned-bucket)
	- [🟢 Test case: syncing objects with 10 tags](#-test-case-syncing-objects-with-10-tags)
- [Sync the default bucket](#sync-the-default-bucket)
	- [🟢 Test case: upload some files to the default bucket](#-test-case-upload-some-files-to-the-default-bucket)
- [Sync a particular object (unversioned S3 buckets)](#sync-a-particular-object-unversioned-s3-buckets)
	- [🟢 Test case: update existing object](#-test-case-update-existing-object)
	- [🟢 Test case: sync object with no new changes](#-test-case-sync-object-with-no-new-changes)
	- [🟢 Test case: deleting an object](#-test-case-deleting-an-object)
- [Sync a particular object (versioned S3 buckets)](#sync-a-particular-object-versioned-s3-buckets)
	- [🟢 Test case: update existing object](#-test-case-update-existing-object)
	- [🟢 Test case: sync object with no new changes](#-test-case-sync-object-with-no-new-changes)
	- [🟢 Test case: soft-deleting objects directly via S3](#-test-case-soft-deleting-objects-directly-via-s3)
	- [🟢 Test case: hard-deleting objects directly via S3](#-test-case-hard-deleting-objects-directly-via-s3)
	- [🟢 Test case: undoing a soft deletion directly via S3](#-test-case-undoing-a-soft-deletion-directly-via-s3)


*Note:* the tests should be run on all of the following types of S3 buckets:
* Buckets with versioning enabled
* Buckets with versioning disabled
* NRM object storage service (Dell ECS, but mostly S3-compliant)
	* Both versioned and unversioned buckets

### Sync a particular bucket

Sync a particular bucket so that COMS tracks all of the files in the corresponding S3 bucket.

#### 📝 Preconditions

* An existing S3 bucket is available

#### 🟢 Test case: create COMS bucket for S3 bucket with existing objects

1. Upload some files directly to an S3 bucket
2. Create a COMS bucket (i.e. `PUT /bucket`)  for said S3 bucket and save the `bucketId`
3. `GET /bucket/:bucketId/sync`
4. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `{number of files uploaded via S3}`
	* Continue to call the endpoint every few seconds until returns `0`
##### Pass criteria
* `{number of files in COMS bucket} === {number of files in S3}`
* `{names of files in COMS bucket} === {names of files in S3}`
* Files marked as soft-deleted in S3 are tracked and marked as such by COMS

#### 🟢 Test case: directly uploading files via S3

1. Create a COMS bucket (i.e. `PUT /bucket`) and save the `bucketId`
2. Upload some files directly via S3
3. `GET /bucket/:bucketId/sync`
4. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `{number of files uploaded via S3}`
	* Continue to call the endpoint every few seconds until returns `0`
##### Pass criteria
* `{number of files in COMS bucket} === {number of files in S3}`
* `{names of files in COMS bucket} === {names of files in S3}`


#### 🟢 Test case: reusing existing `coms-id` tags

1. Create a COMS bucket (i.e. `PUT /bucket`) and save the `bucketId`
2. Upload file via COMS API (i.e. `PUT /object`)
3. Delete the table entry for the corresponding object in the COMS database (i.e. `DELETE FROM object WHERE id={objectId}`)
4. `GET /bucket/:bucketId/sync`
5. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `{number of files uploaded via S3}`
	* Continue to call the endpoint every few seconds until returns `0`

##### Pass criteria
* The `coms-id` S3 tag is unchanged before/after deleting the object from the COMS `object` table
* `objectId` should equal the `coms-id` S3 tag


#### 🟢 Test case: reusing existing `coms-id` tags in a soft-deleted file (versioned bucket)

1. Create a COMS bucket (i.e. `PUT /bucket`) and save the `bucketId`
2. Upload file via COMS API (i.e. `PUT /object`)
3. Delete the table entry for the corresponding object in the COMS database (i.e. `DELETE FROM object WHERE id={objectId}`)
4. Soft-delete the object via S3
5. `GET /bucket/:bucketId/sync`
6. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `{number of files uploaded via S3}`
	* Continue to call the endpoint every few seconds until returns `0`

##### Pass criteria
* The `coms-id` S3 tag is unchanged before/after deleting the object from the COMS `object` table
* `objectId` should equal the `coms-id` S3 tag


#### 🟢 Test case: syncing objects with 10 tags

1. Upload a file directly via S3.
2. Add 10 S3 tags to the file uploaded.
3. Create a COMS bucket (i.e. `PUT /bucket`)  for said S3 bucket and save the `bucketId`
4. `GET /bucket/:bucketId/sync`

##### Pass criteria
* File is not added to COMS
* `GET /bucket/:bucketId/sync` returns `1`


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
* `{number of files in default COMS bucket} === {number of files in S3}`
* `{names of files in default COMS bucket} === {names of files in S3}`

### Sync a particular object (unversioned S3 buckets)

Sync a particular object so that COMS tracks all of the changes in the corresponding S3 object.

#### 📝 Preconditions

* There is a COMS bucket that links to an existing **unversioned** S3 bucket

#### 🟢 Test case: update existing object

1. Upload file via COMS API (i.e. `PUT /object`)
2. Overwrite just-uploaded file directly via S3
3. `GET /object/:objectId/sync`
4. Call `GET /sync/status` every few seconds
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
##### Pass criteria
* `{contents of file retrieved via COMS} === {contents of file uploaded via S3}`

#### 🟢 Test case: sync object with no new changes

1. Upload file via COMS API (i.e. `PUT /object`)
2. `GET /object/:objectId/sync`
3. Call `GET /sync/status` every few seconds
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
4. `GET /object/:objectId/`

##### Pass criteria
* `GET /sync/status` returns `0`
* `{contents of file retrieved via COMS} === {contents of file uploaded via S3}`


#### 🟢 Test case: deleting an object

1. Upload file via COMS API (i.e. `PUT /object`)
2. Delete file directly via S3
3. `GET /object/:objectId/sync`
4. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
5. `GET /object/:objectId/`

##### Pass criteria
* `GET /object/:objectId/` returns HTTP 404


### Sync a particular object (versioned S3 buckets)

Sync a particular object so that COMS tracks all of the changes in the corresponding S3 object.

#### 📝 Preconditions

* There is a COMS bucket that links to an existing **versioned** S3 bucket

#### 🟢 Test case: update existing object

1. Upload file via COMS API (i.e. `PUT /object`)
2. Overwrite just-uploaded file with a newer version directly via S3
3. `GET /object/:objectId/sync`
4. Call `GET /sync/status` every few seconds
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
5. `GET /object/:objectId/`
##### Pass criteria
* `{contents of file retrieved via COMS} === {contents of file uploaded via S3}`
* `{latest version ID of file on COMS} === {latest version ID of file on S3}`

#### 🟢 Test case: sync object with no new changes

1. Upload file via COMS API (i.e. `PUT /object`)
2. `GET /object/:objectId/sync`
3. Call `GET /sync/status` every few seconds
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
4. `GET /object/:objectId/`

##### Pass criteria
* `GET /sync/status` returns `0`
* `{contents of file retrieved via COMS} === {contents of file uploaded via S3}`
* `{latest version ID of file on COMS} === {latest version ID of file on S3}`

#### 🟢 Test case: soft-deleting objects directly via S3

1. Upload file via COMS API (i.e. `PUT /object`)
2. Soft-delete object directly via S3
3. `GET /object/:objectId/sync`
4. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
5. `GET /object/:objectId/`
6. `GET /object/:objectId/version`

##### Pass criteria
* `{contents of file retrieved via COMS} === {contents of file uploaded via S3}`
* `{latest S3 version ID of file on COMS} === {latest version ID of file on S3}`
	* The latest version of the COMS object is a delete marker; i.e. `isLatest === true && deleteMarker === true`


#### 🟢 Test case: hard-deleting objects directly via S3

1. Upload file via COMS API (i.e. `PUT /object`)
2. Delete latest version of object directly via S3
3. `GET /object/:objectId/sync`
4. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
5. `GET /object/:objectId/`

##### Pass criteria
* `GET /object/:objectId/` returns HTTP 404



#### 🟢 Test case: undoing a soft deletion directly via S3

1. Upload file via COMS API (i.e. `PUT /object`)
2. Soft-delete object via COMS API
3. Restore deleted object directly via S3 (i.e. by deleting the latest version, which should be a "delete marker" version)
4. `GET /object/:objectId/sync`
5. Call `GET /sync/status` every few seconds, until it returns `0`
	* On the first call, assert that it returns `1`
	* Continue to call the endpoint every few seconds until returns `0`
6. `GET /object/:objectId/`
7. `GET /object/:objectId/version`

##### Pass criteria
* `{content of file retrieved via COMS} === {contents of file version restored in S3}`
* `{latest version ID of file on COMS} === {latest version ID of file on S3}`
	*  The latest version of the COMS object is not a delete marker; i.e. `isLatest === true && deleteMarker === false