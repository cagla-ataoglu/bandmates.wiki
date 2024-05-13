# Continuous integration
For every service, we have a GitHub Actions workflow that deploys the latest Docker container to an AWS EC2 instance in individual Beanstalks. This deployment is triggered automatically when the source code of a microservice is updated in the main branch.

# Code coverage
The tests of all microservices are run when a pull request gets merged to the main branch. Afterwards, we look into the test coverage of every microservice code (excluding routers).

# Quality check
In order to use Sonarqube's free version, we run it on one of our local machines. The running instance is then triggered via GitHub Actions to evaluate our code when a pull request gets merged to the main branch.