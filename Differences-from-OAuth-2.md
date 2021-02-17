GNAP's protocol design differs from OAuth 2's in several fundamental ways:

1. Cryptography-based security. 
	- OAuth 2 uses shared bearer secrets, including the client_secret and access token, and advanced authentication and sender constraint have been built on after the fact in inconsistent ways. 
	- In GNAP, all communication between the client instance and AS is bound to a key held by the client instance.
	- GNAP uses the same cryptographic mechanisms for both authenticating the client (to the AS) and binding the access token (to the RS and the AS). 
	- GNAP allows extensions to define new cryptographic protection mechanisms, as new methods are expected to become available over time.
	- GNAP does not have a notion of “public clients” because key information can always be sent and used dynamically.

2. Interaction flexibility.
	- OAuth 2 generally assumes the user has access to the a web browser. The type of interaction available is fixed by the grant type, and the most common interactive grant types start in the browser.
	- GNAP allows a client instance to list different ways that it can start and finish an interaction, and these can be mixed together as needed for different use cases. 
	- GNAP interactions can use a browser, but don’t have to. Methods can use inter-application messaging protocols, out-of-band data transfer, or anything else.
	- GNAP allows extensions to define new ways to start and finish an interaction, as new methods and platforms are expected to become available over time.
	- OAuth 2 assumes that the user using the client software is the same user that will interact with the AS to approve access.
	- GNAP is designed to allow these users to be two different people, but still works in the optimized case of them being the same party.

3. Intent registration and inline negotiation.
	- OAuth 2 uses different “grant types” that start at different endpoints for different purposes. Many of these require discovery of several interrelated parameters.
	- GNAP requests all start with the same type of request to the same endpoint at the AS. Next steps are negotiated between the client instance and AS based on software capabilities, policies surrounding requested access, and the overall context of the ongoing request.
	- GNAP defines a continuation API that allows the client instance and AS to request and send additional information from each other over multiple steps. This continuation API uses the same access token protection that other GNAP-protected APIs use.
	- GNAP allows discovery to optimize the requests but it isn’t required thanks to the negotiation capabilities.

4. Client instances.
	- OAuth 2 requires all clients to be registered at the AS and to use a client_id known to the AS as part of the protocol. This client_id is generally assumed to be assigned by a trusted authority during a registration process, and OAuth places a lot of trust on the client_id as a result. Dynamic registration allows different classes of clients to get a client_id at runtime, even if they only ever use it for one request. 
	- GNAP allows the client instance to present an unknown key to the AS and use that key to protect the ongoing request. 
	- GNAP’s client instance identifier mechanism allows for pre-registered clients and dynamically registered clients to exist as an optimized case without requiring the identifier as part of the protocol at all times.

5. Expanded delegation.
	- OAuth 2 defines the “scope” parameter for controlling access to APIs. This parameter has been coopted to mean a number of different things in different protocols, including flags for turning special behavior on and off, including the return of data apart from the access token. The “resource” parameter and RAR extensions expand on the “scope” concept in similar but different ways. 
	- GNAP defines a rich structure for requesting access, with string representations as an optimization for these rich objects.
	- GNAP defines methods for requesting directly-returned user information, separate from API access. This information includes identifiers for the current user and structured assertions.
