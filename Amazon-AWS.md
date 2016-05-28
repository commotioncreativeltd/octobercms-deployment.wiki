## Initial setup

There are a few preparation steps I take to setup the Amazon account and what you need for other services like Forge.

1. sign up for a new Amazon account with user details
2. log into the management console
3. go to _Services > Security & Identity > IAM_
4. click _Users > Create New Users_
5. Enter _forge_ and _website_ as the usernames and make sure _Generate an access key for each user_ is also checked
6. click _Create Users_
7. on the following screen, click _Show User Security Credentials_ to view the newly created user details
8. make a note of these details. Be sure to keep them safe as this is the **ONLY** time you will get to seed **BOTH** details.
9. Now click _Close_ twice
10. You should now see a list of all users. We now need to attach policies to both of these new users
11. Click on __forge__ and be sure to be on the _Permissions_ tab. Click the _attach_ button and add:
11a. _AmazonEC2FullAccess_
11b. _AmazonVPCFullAccess_
12. Once selected click _Attach Policy_
13. Go back to _Users_ and do the same for _website_ user, however, add the following policy instead:
13.a _AmazonS3FullAccess_

***

## Setup S3 Bucket

1. go to the __AWS Management Console > Services > Storage and Content Delivery > S3__
2. click __Create Bucket__ and enter a bucket name making sure the region is __Ireland__
3. Once created you should see in the right hand sidebar __Permissions__ - under this section click __Add bucket policy__. Enter the below policy replacing __BUCKETNAME__ with the name used in step 2.
```
{
    "Version": "2008-10-17",
    "Id": "Policy1397632521960",
    "Statement": [
        {
            "Sid": "Stmt1397633323327",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::BUCKETNAME/*"
        }
    ]
}
```
4. click into the bucket on the left hand side and create two folders named __media__ and __uploads__

## Associate an Elastic IP

I like to associate an Elastic IP to the newly created server instance. This way I can, as and when needed, spin up a new EC2 instance, configure it, deploy the website and then associate the IP to the new instance. This way there's no need to change client DNS records.

1. within the AWS Management Console go to _Services > Compute > EC2_
2. in the sidebar will be _Elastic IPs_
3. click _Allocate New Address_ and confirm

A small note on Elastic IPs: Amazon charge for Elastic IPs **NOT** being used so be sure to associate the IP (our next step) to our new EC2 instance soon as possible and don't leave it sitting there unassociated!

4. now you see your new Elastic IP in the list _right-click > Associate Address_
5. click into the _instance_ field and it will auto populate a dropdown with your new EC2 Instance - click on it to select
6. then click _Associate_
7. setup your development domain DNS record to this IP