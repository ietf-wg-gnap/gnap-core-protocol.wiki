This wiki is dedicated to the GNAP terminology. It is intended as an overview on the project status. 

Feedback is most welcome but here is not the place for detailed discussions, which are to be handled through the IETF mailing list (for full proposals) or dedicated github issues (for specific terms/definitions). See the related [issue #29](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/29) for more context. 

Ultimately we'll convert the output of that work into the core document (after a PR process). 

# The goal
The editors would expect that we can settle relatively quickly on the terms to be used in the spec, since it provides a conceptual basis. And we also need to get going on the core of the spec. 

# The process
Discussed over the [IETF mailing list](https://mailarchive.ietf.org/arch/msg/txauth/XfeobMcrycw4TEAIOUkX0El1EWo/)

# External sources

## Guidance on terminology

Various resources exist, as an example ISO has the habit of providing terminology, and there are even working groups dedicated to defining what is a good terminology [ISO / TC37](https://www.iso.org/committee/48104/x/catalogue/). In the ISO world, this has become even more important since the new high-level structure (there's always a section that contains common terms and core definitions). A non-official [introduction](http://inmyownterms.com/iso-standards-on-terminology/). 

Usually you have : 
- a term 
- a definition
- (optional) examples : useful to provide illustrative context
- (optional) sources : if reused from elsewhere, possibly with some adaptation to our context (then notes are useful)
- (optional) notes 

Example : [ISO 27001, section 3](https://www.iso.org/obp/ui/#iso:std:iso-iec:27000:ed-5:v1:en)

The ISO rules for drafting definitions are in the ISO/IEC Directives, Part 2 (edition 2018):
_16.5.6    Definitions_
_The definition shall be written in such a form that it can replace the term in its context. It shall not start with an article (“the”, “a”) nor end with a full stop. A definition shall not take the form of, or contain, a requirement. Only one definition per terminological entry is allowed. If a term is used to define more than one concept, a separate terminological entry shall be created for each concept and the domain shall be included in angle brackets before the definition. Circular definitions, which repeat the term being defined, are not allowed._

In the IETF spec, we also tend to use short names (useful for diagrams). This can be an additional constraint, as it can be quite difficult to come with a unique name (ex: RP  usually means "relying party" in our field, so we wouldn't use that acronym in a different way for our work, otherwise people would easily get confused).  

## Existing references

We're listing some resources (related to AuthN and AuthZ) which might help. Please don't reinvent the wheel unless you really have to. 

* privacy regulations, GDPR, CCPA, [Canada](https://www.privateinternetaccess.com/blog/canada-unveils-its-new-privacy-legislation-with-even-bigger-fines-than-the-gdpr/), [Brazil](https://open.spotify.com/episode/1HCxeywA59dIFQdCcmpch0)
* [Canadian PCTF](https://canada-ca.github.io/PCTF-CCP/PCTF.html)
* [IAM index](https://open-measure.atlassian.net/wiki/spaces/DIC/pages/6029607/IAM+Index)
* I'm not aware of any official terminology for OAuth2 or OpenID, but people/orgs have tried to clarify their understanding, see for instance [Akamai](https://learn.akamai.com/en-us/webhelp/enterprise-application-access/enterprise-application-access/GUID-FCF36D73-A8BD-410E-97DF-7D821B240A2C.html#:~:text=The%20OpenID%20provider%20is%20an,event%20to%20the%20relying%20party)

Feel free to suggest additional relevant sources. 

# Decisions

We won't integrate new terms without first having a dedicated issue and consensus. Cf [case of IS](https://mailarchive.ietf.org/arch/msg/txauth/1b74Y0E1RMW42wjwpkhsrRPjRBE/) and see #133

# Latest discussion update

Here we consolidate the latest proposal(s) from the group. We also include the discussion items (individual feedbacks).

## Authorization Server (AS)
* Definition: server that grants privileges to a particular end-user and that provides them to a client in the form of an access token

### Feedbacks / discussion / questions : 
* Suggested "privilege" definition (that we would probably add as an additional sub-entry): "A privilege is the right to perform an operation (or action) on a Resource." See also [other def](https://open-measure.atlassian.net/wiki/spaces/DIC/pages/67568310/Privilege+Dictionary+Entry)
* Note that we don't include claims in the definition (cf OIDC/SSI integration), but since we talk about a "particular end-user" it is assumed somehow  
* Denis suggested we used "rights and attributes" instead of privileges. [FI] However i don't think one can really speak about granting attributes, except indirectly (ABAC). See access token for more on that, where we can be more specific.
* Do we allow cases such as distributing the AS on a mobile? (in this case we're at the limit of what we call a server)

## Client 
* Definition: application that consumes resources from one or several RSs, possibly requiring a negotiation of access privileges with one or several ASs.
* Note: this specification differentiates between a specific instance (the client instance, identified by its public key) and the software running the instance (the client software). For some kinds of client software, there could be many instances of a single piece of client software.
* Example: a client can be a mobile application, a web application, etc.

### Feedbacks / discussion : 
* Replaces previously proposed RC, we wouldn't provide a short name.
* Keep OAuth2 term, but we clarify it
* Further discussion on [Client instance](https://github.com/ietf-wg-gnap/gnap-core-protocol/pull/132 ) 

## Resource Server (RS)
* Definition: server that provides operations on protected resources; such operations require that the client provides valid access tokens issued by an AS

### Feedbacks / discussion : 
* Denis suggests to make explicit that we could have several ASs - "issued by one or more ASs" (also we'd need a convention on how to denote plural, e.g. ASs). Not exactly sure right now of the multiple issuance would work, so needs to be clarified. Also not sure if that's even necessary (do we lack in generality if we keep the singular?)

## Resource Owner (RO)
* Definition: personal or organizational entity that may grant privileges on resources it has authority upon
* Note: the act of granting privileges may be manual (i.e. through an interaction) or automatic (i.e. through predefined rules). 

### Feedbacks / discussion
* As some point we suggested "The RO may decide to remove its consent at any time." Tom provided [useful feedback](https://mailarchive.ietf.org/arch/msg/txauth/n_vDfQGaUO6v56nbXyG5lpDda-M/) on that. Moved to access token where it fits more naturally.

## End-user
* Definition: natural person that operates with the client software
* Note: that natural person may or may not be the same entity as the RO

## Access token
* Definition: digitally signed data that contains specific rights and/or attributes 
* Note 1: the access token can be issued to an end-user (usually requiring his authentication) and subsequently refreshed. The AS usually provides a method for the RO to revoke the privileges at any point in time. 
* Note 2: an access token may act as a capability (i.e. bearer token) or require an additional authentication by binding to a key (i.e. bound token)

### Feedbacks / discussion
* Would require the subdefinitions right: ability for an end-user to perform a given operation (or action) on a resource (or object) under the control of a RS / attribute: property related to an end-user.  
* Note 2 is here in relationship with [PR 129](https://github.com/ietf-wg-gnap/gnap-core-protocol/pull/129)

## Grant 
* Definition (verb): to permit, as a privilege given to an end-user to exercise some rights and/or assert attributes during a specific duration
* Definition (noun): the act of granting

## Key -> will be removed from the terminology (except if majority says otherwise)
* Definition: public cryptographic binding a request to the holder of a private key, used by the protocol entities (AS, RS, client instance, bound token, etc.) to identify themselves. 
* Note: a key can be rotated or revoked by its holder. The protocol supports the update of the key information.

### Feedbacks / discussion
* Denis thinks the term "key" is well understood and doesn't need to be defined. Yet, I tend to believe we'd gain to keep it. First the generic term "key" may be many things : symmetric/asymmetric, public/private, etc. It's also useful to explain its use in the protocol
* same kind of feedback from Tom: "do not belong in the terminology but in a normative section or the introduction". 

## Resource
* Definition: protected API served by a RS and accessed by a client, if and only if a valid access token is provided

## Subject Information
* Definition: claim asserted locally by an AS about a person, organization or device
* Source:  https://tools.ietf.org/html/draft-ietf-secevent-subject-identifiers-06 (unless we plan to use something specific to GNAP)

### Feedbacks / discussion
* Might require a definition for subject (i.e. person, organization or device), but it seems redundant with entity. Either we use subject elsewhere or we change to entity information 
* And for claim: a statement about a subject/entity

# Current spec 

Here we find all the terms and definitions from the current version of the draft (01), as a reference. 

## Roles

### Authorization Server (AS)
Manages the requested delegations for the RO. The AS issues tokens and directly delegated information to the RC. The AS is defined by its grant endpoint, a single URL that accepts a POST request with a JSON payload. The AS could also have other endpoints, including interaction endpoints and user code endpoints, and these are introduced to the RC as needed during the delegation process.

### Resource Client (RC, aka "client")
Requests tokens from the AS and uses tokens at the RS. An instance of the RC software is identified by its key, which can be known to the AS prior to the first request. The AS determines which policies apply to a given RC, including what it can request and on whose behalf.

### Resource Server (RS, aka "API")
Accepts tokens from the RC issued by the AS and serves delegated resources on behalf of the RO. There could be multiple RSs protected by the AS that the RC will call.

### Resource Owner (RO)
Authorizes the request from the RC to the RS, often interactively at the AS.

### Requesting Party (RQ, aka "user")
Operates and interacts with the RC.

## Elements

### Access Token
A credential representing a set of access rights delegated to the RC. The access token is created by the AS, consumed and verified by the RS, and issued to and carried by the RC. The contents and format of the access token are opaque to the RC.

### Grant
The process by which the RC requests and is given delegated access to the RS by the AS through the authority of the RO.

### Cryptographic Key
A cryptographic element binding a request to a holder of the key. Access tokens and RC instances can be associated with specific keys.

### Resource
A protected API served by the RS and accessed by the RC. Access to this resource is delegated by the RO as part of the grant process.

### Subject Information
Information about the RO that is returned directly to the RC from the AS without the RC making a separate call to an RS. Access to this information is delegated by the RO as part of the grant process.