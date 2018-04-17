1. Retrieve the blob content: **GET /blobs/{id}/content**
1. Run the **transform** method
1. If the transformation fails call **POST /blobs/{id}** with **op=transformationFailed** and exit
1. If the transformation succeeds call the **validate** method
1. Call **POST /blobs/{id}** with **op=transformationDone**. Set **validate.messages** to the **failedRecords** property for those records which had **failed** set to true in the validation result
1. Publish the generated records in to the import queue unless environment variable **ABORT_ON_INVALID_RECORDS** is set and at least one record did not pass the validation