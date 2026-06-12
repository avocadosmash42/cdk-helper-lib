# The cdk-helper-lib

A lib to help make life easier with all things AWS and GitHub Actions.

Trying to remember and implement best-practices learnt from workplaces.

Includes/in time:
* A cdk-github role to allow diffs and deploys in GitHub Actions;
* Permissions Boundary IAM Policy to limit scope of actions for the above;
* Adding the necessary Trust Relationship and policies to the bootstrap roles prefixed with 'cdk-hnb659fds-' (for better GitHub Action ops);
