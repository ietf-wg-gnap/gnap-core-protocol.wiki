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
server that grants delegated privileges to a particular instance of client software in the form of an access token and other information (such as subject information).

## Client
application operated by an end-user that consumes resources from one or several RSs, possibly requiring access privileges from one or several ASs. Example: a client can be a mobile application, a web application, etc. Note: this specification differentiates between a specific instance (the client instance, identified by its unique key) and the software running the instance (the client software). For some kinds of client software, there could be many instances of that software, each instance with a different key.

## Resource Server (RS)
server that provides operations on protected resources, where operations require a valid access token issued by an AS.

## Resource Owner (RO)
subject entity that may grant or deny operations on resources it has authority upon. Note: the act of granting or denying an operation may be manual (i.e. through an interaction with a physical person) or automatic (i.e. through predefined organizational rules).

## End-user
natural person that operates the client instance. Note: that natural person may or may not be the same entity as the RO. When it is explicit that the end-user and the RO are the same entity, the generic term user may be used.

## Attribute
characteristics related to a subject.

## Access Token
a data artifact representing a set of rights and/or attributes. Note: an access token can be first issued to an client instance (requiring authorization by the RO) and subsequently rotated.

## Grant
(verb): to permit an instance of client software to exercise some set of delegated rights to access a protected resource and/or to receive some attributes at a specific time and during a specific duration. (noun): the act of granting.

## Privilege
right or attribute associated with a subject. Note: the RO defines and maintains the rights and attributes associated to the protected resource, and might temporarily delegate some set of those privileges to an end-user. This process is refered to as privilege delegation.

## Protected Resource
protected API (Application Programming Interface) served by a RS and that can be accessed by a client, if and only if a valid access token is provided. Note: to avoid complex sentences, the specification document may simply refer to resource instead of protected resource.

## Right
ability given to a subject to perform a given operation on a resource under the control of a RS.

## Subject
person, organization or device.

## Subject Information
statement asserted locally by an AS about a subject.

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