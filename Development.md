## Scripts

* **`npm run release`**

  Creates a new release via [Standard Version](https://github.com/conventional-changelog/standard-version).

* **`npm run release:beta`**

  Creates a new beta release via [Standard Version](https://github.com/conventional-changelog/standard-version).

* **`npm run test`**

  Runs the Jest tests.


## Environment Variables

* **`HW_HOST`**

  The host to send HelloWorks API calls to.

  Default: `https://api.helloworks.com`
  
* **`HW_API_KEY_ID`**

  A HelloWorks API key ID to use when running tests.
  
* **`HW_API_KEY_SECRET`**

  A HelloWorks API key secret to use when running tests.
  
* **`HW_TEST_EMAIL_ADDRESS`**

  An email address to use for testing. Ideally this should be a real email address (one that won't bounce).
  
* **`HW_TEST_COMPLETED_INSTANCE_ID`**

  A completed HelloWorks workflow instance ID to use when running tests.
  
* **`HW_TEST_WORKFLOW_ID`**

  A HelloWorks workflow ID to use when running tests.
  