Somfy uses an OAuth 2.0 mechanism to handle user session on their API. When you authenticate via the config node, it generates a set of two tokens: 

* an **access token**, very short-lived, designed to be sent out with every outgoing request to Somfy API.
* a **refresh token**, with a longer lifespan, designed to re-generate a new session when the access token expires. 

The error you see means that **both these tokens** expired, thus making impossible for node-red to re-authenticate.

The lifespan of both these tokens is not documented on Somfy's Developer Portal. However, by experience, they should be anywhere near these values:

* **Access Token:** ~1 hour 
* **Refresh Token:** ~7 days

In short, if no requests to the Somfy API is sent for 7 consecutive days, you will need to manually login again.

(If you have any more precise information regarding the lifespan of these tokens, do not hesitate to create a ticket, so I can update the documentation)  