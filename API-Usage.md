The Advanced Software Project API provides a range of endpoints to perform various operations.
Here are the main endpoints and their functionalities:
* job listing Endpoints:
* GET /jobs: Retrieves a list of job listings.
* GET /jobs: ID Retrieves a specific job listing by its ID.
* POST jobs: Creates a new job listing.
* PUT /jobs: ID Updates an existing job listing only by the same user.
* DELETE /jobs: ID Deletes a job listing.
* GET /jobs/search: Searches for job listings based on specific criteria.

* Application Endpoints:
* POST /jobs/apply: job id Submits a job application with the cv .
* GET /job_applications: Retrieves a list of job applications.
* GET /job_applications/:applicationId: Retrieves a specific job application by its ID.
* PUT /job_applications/applicationId: Updates an existing job application.
* DELETE /job_applications/:applicationid: Deletes a job application.
