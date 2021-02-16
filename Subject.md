# subject identifier discussion

###### tags: `sub_id`, `gnap`

> This note is for discussion only 
>
## :memo: Backlog for subject identifier

### List of issues 

- [ ] [sub_ids and different contexts](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/178)
- [ ] [subject identifiers as portable identifiers](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/171)
- [ ] [scope of subject identifiers](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/75)
- [ ] [user information request items](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/43)
- [ ] [use of identifiers as communication channels](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/42)
- [ ] [assertion format names](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/41)
- [ ] [AS Validation of RC-presented assertions](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/49)
- [ ] [user identification items](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/50)
- [ ] [bad use of subject identifier](https://github.com/ietf-wg-gnap/gnap-core-protocol/issues/16)


There's also a PR [sub_id json object](https://github.com/ietf-wg-gnap/gnap-core-protocol/pull/177)

### Where is it used in the spec?
Currently the sub_id requirements are detailed in request [2.2](https://www.ietf.org/archive/id/draft-ietf-gnap-core-protocol-03.html#section-2.2) / [2.4](https://www.ietf.org/archive/id/draft-ietf-gnap-core-protocol-03.html#section-2.4) and response [3.4](https://www.ietf.org/archive/id/draft-ietf-gnap-core-protocol-03.html#section-3.4)

```
"subject": {
   "sub_ids": [ "iss_sub", "email" ],
   "assertions": [ "id_token", "saml2" ]
}
```


### Related standards (ongoing)
- [Secevent](https://tools.ietf.org/html/draft-ietf-secevent-subject-identifiers-06)
- [OpenID Connect Portable Identities](https://mattrglobal.github.io/oidc-portable-identities/)

## Rationale

### Why it's useful
- generic way of refering to a user known from the AS (including UMA2 like scenarii)
- consistent terminology 
- independant/interoperable layer (OIDC or others)
- could enable message based interactions (but unclear right now)

### Questions
- how do we ensure uniqueness (AS level)? 
- opaque? (like a UUID or equivalent)
- which attributes? 
- do we need to manage assertions about someone else (like: I'm the doctor for this patient)? or limited to same user?

### Non goals
- not trying to replace OpenID or other identity systems


## Dismissed alternatives (to be confirmed by WG)

### Global identifier
Kind of the idea behind https://idnum.global (as an example)
But: 
- even if such a system existed, doesn't seem enforceable for all cases (can't stop someone from using something else, see discussions on portability)
- end-user correlation is a potential issue for privacy

### Email
- should not be used 
- don't take email as an example