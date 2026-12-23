META PIXEL & CONVERSIONS API PRACTICE SANDBOX
==============================================

1. ADD GOOGLE TAG MANAGER
   - Open index.html and thank-you.html in any text editor.
   - Paste your GTM <head> and <body> snippets at the marked comments in both files.

2. HOST IT FREE IN 10 SECONDS
   - Go to https://app.netlify.com/drop
   - Drag the entire meta-pixel-sandbox folder onto the page.
   - Netlify gives you a live HTTPS URL right away.

3. WIRE UP TAGS IN GTM
   - Add the "Facebook Pixel" template from the GTM Community Template Gallery.
   - Create a PageView tag -> Trigger: All Pages.
   - Create Data Layer Variables in GTM for:
       * event_id
       * value
       * currency
   - Create event tags for:
       * AddToCart -> Custom Event trigger: add_to_cart (pass value, currency, event_id)
       * Lead      -> Custom Event trigger: lead_submitted (pass event_id)
       * Purchase  -> Custom Event trigger: purchase_completed (pass value, currency, event_id)
   - Publish your GTM container.

4. TEST BROWSER PIXEL
   - Open Meta Events Manager -> Test Events, enter your Netlify URL, and click through the page.
   - Confirm green checkmarks in both Meta Pixel Helper and Test Events.

5. TEST CONVERSIONS API (CAPI) + DEDUPLICATION IN POSTMAN
   POST https://graph.facebook.com/v21.0/<YOUR_PIXEL_ID>/events?access_token=<YOUR_CAPI_TOKEN>
   Content-Type: application/json

   {
     "data": [
       {
         "event_name": "Purchase",
         "event_time": 1766430000,
         "event_id": "<PASTE_EVENT_ID_FROM_THANK_YOU_PAGE>",
         "action_source": "website",
         "event_source_url": "<YOUR_NETLIFY_URL>/thank-you.html",
         "user_data": {
           "em": ["973dfe463ec85785f5f95af5ba3906eedb2d931c24e69824a89ea65dba4e813b"]
         },
         "custom_data": {
           "currency": "USD",
           "value": 79.00
         }
       }
     ],
     "test_event_code": "<YOUR_TEST_EVENT_CODE>"
   }

   (Note: event_time should be the current Unix timestamp in seconds; the "em" value above is the SHA-256 hash of "test@example.com".)
