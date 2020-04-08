Here are the api calls and steps requested to add a user 

Step1. Get a kerberos ticket and token for nifi admin user

#kinit <nifi admin user>
#token=`curl -k -X POST --negotiate -u : https://<nifi-host>:<port>/nifi-api/access/kerberos`

Step2.Create a json files as below
*Please change "identity":"username" to "identity":"your user"
#cat nifiUser.json
{"revision":{"version":0},"permissions":{"canRead":true,"canWrite":true},"bulletins":[],"component":{"identity":"username","configurable":true,"userGroups":[],"accessPolicies":[{"revision":{"version":0},"permissions":{"canRead":true,"canWrite":true},"component":{"resource":"/flow","action":"read","configurable":true}}]}}"

Step3.Use below curl call to get add the user

#curl -vk --header "Authorization: Bearer $token" --negotiate -X POST https://<nifi-host>:<port>/nifi-api/tenants/users/ -H 'Content-Type: application/json' -d @/tmp/nifiUser.json
