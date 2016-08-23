## Requirements for a coding exercise:

This ad_manager application contains an initial version of code to create ad campaigns. It's a simple web application that allows a user to create ad campaigns which involves building a simple HTTP-based ad server.

A user should be able to create an ad campaign by sending a POST request to the ad server at http://<host>/ad_amanager/ad.  The body of the POST request must be a JSON object containing the following data:

{
 "partner_id": "unique_string_representing_partner',
 "duration": "int_representing_campaign_duration_in_seconds_from_now"
 "ad_content": "string_of_content_to_display_as_ad"
}

Only one active campaign can exist for a given partner.

If an error is encountered, the ad server returns an appropriate response and indicate the problem to the user.

A partner should be able to get their ad data by sending a GET request to the ad server at http://<host>/ad_manager/ad/<partner_id>.  Response can be delivered as a JSON object representing the active ad.

## Instructions to run the application:

Clone the code to your local workspace. Build with maven and deploy in local server, for example Tomcat.
Point the browser to: http://localhost:8080/ad_manager/ad_content.jsp

Initially you can see 0 ads. So, create a new ads by submitting values for partner_id, duration, and ad content. Add as many ads as required. 

**Note**: Please referesh the page to display newly added ads. This issue will be fixed in the next version.

You can also search for an existing ad or delete an ad by using this page.

### Integration Testing

There is an alternate way to test this using a soapUI or any browser app, for example Advanced Rest Client or Postman in Chrome browser. 

Don't forget to add these headers:
`Accept: application/json`
`Content-type: application/json`

(1) Create a new ad
`POST: http://localhost:8080/ad_manager/ad`
`{`
`"partner_id":"ABC",`
`"duration":25,`
`"ad_content":"Try our product!"`
`}`

(2) Retrieve all existing ads
`GET: http://localhost:8080/ad_manager/ad`

(3) Retrieve one ad
`GET: http://localhost:8080/ad_manager/ad/{partner_id}`

(4) Delete an existing ad
`DELETE: http://localhost:8080/ad_manager/ad/{partner_id}`
