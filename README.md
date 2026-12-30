# DVP Week 11: CI/CD with Jenkins, GitHub and Maven

A push to GitHub triggers a Jenkins pipeline through a webhook. The pipeline checks out the code, runs `mvn clean package` (including the unit test) and archives the JAR.

Run locally: `mvn clean package && java -jar target/dvp-week11-cicd-1.0.0.jar`
