Original project : [https://github.com/Nike-Inc/gimme-aws-creds](https://github.com/Nike-Inc/gimme-aws-creds)

### On going expirimental dev branches:
- **u2f **: add support for u2f factor
- **hubspoke **: ass support for hub&spoke scheme.
       only support OKTA-to-OKTA hub&spoke scheme.
       only IdP initiated flow supported
       app_url must be valued to the application url that point to the hub endpoint
       app_relay_state must be valued with the AWS app url link in the hub
- **EA **: is a merged branch that contains all current dev features in a "stable" state

### General notes
PRs will be requested to original project when devs are considered ready.
Feel free to test and submit issues !

### Install instruction notes
If you want to test u2f:
- you may need to install manually pyu2f packages [https://github.com/google/pyu2f](https://github.com/google/pyu2f)
- if you are on win10 original pyu2f lib may not work properly. Install the **w10_issue** branch of the following fork instead [https://github.com/mdu42/pyu2f](https://github.com/mdu42/pyu2f) and use the branch w10_issue.
