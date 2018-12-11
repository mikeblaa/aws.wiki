https://aws.amazon.com/getting-started/projects/setup-jenkins-build-server/

# What you'll accomplish:

**Launch a virtual application server to host your Jenkins installation** using Amazon EC2. In this single-node setup, both the Jenkins server and agent run on the same Amazon EC2 instance. The instance type you provision will match your expected load. You will also be able to resize the instance if your expected load changes.

**Deploy Jenkins** on Amazon EC2. You will download and deploy the latest version of Jenkins.

**Configure Jenkins with build servers**. You will configure Jenkins so that it spins up additional Amazon EC2 instances as build servers, based on resource consumption.

# Notes

First attempt failed using Amazon Linux AMI 2018.03.0 (HVM), SSD Volume Type - ami-0cd3dfa4e37921605. This failed because Jenkins wanted Java 1.8 but the AMI only provided Java 1.7.

Restarted using Amazon Linux 2 AMI (HVM), SSD Volume Type - ami-02e680c4540db351e. Jenkins service start failed because Java was not present at all but sudo yum install java seemed to work.