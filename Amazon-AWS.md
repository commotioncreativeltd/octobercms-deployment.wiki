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