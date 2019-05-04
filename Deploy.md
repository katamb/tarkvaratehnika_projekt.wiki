## AWS deploy instructions

### Back-end
1) Change Gradle runtime database from H2 to PostgreSQL
2) Uncomment lines according to instructions in application.properties file
3) Comment out SampleData class
4) Uncomment tasks in build.gradle
5) If needed change location settings
6) Run deployBackend task

### Front-end
1) Change API location in apiRequests.js
2) Run "npm run build"
3) Copy it to S3 bucket
4) Make files public