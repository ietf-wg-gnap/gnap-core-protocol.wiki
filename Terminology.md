This wiki is dedicated to the GNAP terminology. Ultimately we'll convert the output of that work into the core document.

See the related [issue #29](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/29) for more context and discussion, as well as the mailing list.  

# Roles

## Authorization Server (AS)
Manages the requested delegations for the RO. The AS issues tokens and directly delegated information to the RC. The AS is defined by its grant endpoint, a single URL that accepts a POST request with a JSON payload. The AS could also have other endpoints, including interaction endpoints and user code endpoints, and these are introduced to the RC as needed during the delegation process.

## Resource Client (RC, aka "client")
Requests tokens from the AS and uses tokens at the RS. An instance of the RC software is identified by its key, which can be known to the AS prior to the first request. The AS determines which policies apply to a given RC, including what it can request and on whose behalf.

## Resource Server (RS, aka "API")
Accepts tokens from the RC issued by the AS and serves delegated resources on behalf of the RO. There could be multiple RSs protected by the AS that the RC will call.

## Resource Owner (RO)
Authorizes the request from the RC to the RS, often interactively at the AS.

## Requesting Party (RQ, aka "user")
Operates and interacts with the RC.

# Elements

## Access Token
A credential representing a set of access rights delegated to the RC. The access token is created by the AS, consumed and verified by the RS, and issued to and carried by the RC. The contents and format of the access token are opaque to the RC.

## Grant
The process by which the RC requests and is given delegated access to the RS by the AS through the authority of the RO.

## Cryptographic Key
A cryptographic element binding a request to a holder of the key. Access tokens and RC instances can be associated with specific keys.

## Resource
A protected API served by the RS and accessed by the RC. Access to this resource is delegated by the RO as part of the grant process.

## Subject Information
Information about the RO that is returned directly to the RC from the AS without the RC making a separate call to an RS. Access to this information is delegated by the RO as part of the grant process.