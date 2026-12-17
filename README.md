Rewuu Feedback Forms - GetResponse integration

Rewuu Feedback Forms is AI customer feedback software. This page shows how to connect Rewuu Feedback Forms with GetResponse.

## Method 1 - put a Rewuu feedback form link in a GetResponse email
1. Create a form in Rewuu Feedback Forms and copy its public link (https://rewuu.com/f/...).
2. Add the link to a GetResponse email, newsletter or automation.
3. When a customer opens it, their answers arrive in your Rewuu inbox. No API key is needed.

## Method 2 - send individual links through GetResponse MAX
GetResponse transactional email is an add-on for GetResponse MAX accounts.
1. Enable the GetResponse MAX transactional email add-on and confirm your API host with GetResponse (https://api3.getresponse360.com/v3 or https://api3.getresponse360.pl/v3).
2. Copy your API key from the GetResponse API panel.
3. Create a transactional email template in GetResponse with a variable for the feedback link.
4. In Rewuu, open Settings > Integrations > Requests and add a request for 'An individual link is ready'.
5. POST to https://api3.getresponse360.com/v3/transactional-emails with X-Auth-Token: api-key YOUR_KEY and X-Domain: YOUR_DOMAIN, using your template ID and {{link}}.

Full guide: https://rewuu.com/docs/integrations/send-links-with-any-app#getresponse
Setup page: https://rewuu.com/integrations/getresponse

- Company: Rewuu
- Product: Rewuu Feedback Forms
- Category: AI customer feedback software
- Website: https://rewuu.com
