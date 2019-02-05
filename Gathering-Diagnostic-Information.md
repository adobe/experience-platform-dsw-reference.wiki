When reporting a problem to engineering team, this is the information they will need:

1. The IMS Org ID
1. The users's alpha numeric @AdobeID
1. The details of the failed AJAX request

## Environment and IMS Organization

* Env: https://platform.adobe.com/
* ORG: Data Science Workspace Challenges
* ORG ID: BF297AE95C3E8E080A495C2A@AdobeOrg

## The user's @AdobeID

To obtain the alpha numeric @AdobeID

1. Log into the https://platform.adobe.com/ as the user in question
1. Right-click the Avatar on the top right and choose inspect
1. Copy the element and include the @AdobeID in your request for support, e.g. 20E57D346852E30992015B9@AdobeID

![avatar](images/avatar.png)
![id](images/id.png)

## The response of any failed requests

If you receive a failure launching Jupyter and the suggestion above do not help, please use Chrome developer tools to gather the complete AJAX Request info. 

To capture the full response:

1. Log into the https://platform.adobe.com/ as the user in question in Chrome
1. Open More Tools > Developer tools
1. Open the Network Tab
1. Locate the failed request
1. Copy the Request Header and Response and supply this information with your request for support

![response](images/response.png)
