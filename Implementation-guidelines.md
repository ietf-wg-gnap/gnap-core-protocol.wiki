Where we'll describe everything related to implementations

# JSON schema

Note : this will need some extensive testing 

## Schema for the GNAP request

```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/gnap.req.schema.json",
  "title": "request",
  "type": "object",
  "required": [
        "client",
        "interact"
    ],
    "properties": {
        "access_token": {
            "type": "object",
            "required": [
                "access"
            ],
            "properties": {
                "access": {
                    "type": "array",
                    "items": {
                        "type": [
                           "object",
                           "string"
                        ],
                        "required": [
                            "type"
                        ],
                        "properties": {
                            "type": {
                                "type": "string",
                                "examples": [ "photo-api" ]
                            },
                            "actions": {
                                "type": "array",
                                "items": {
                                    "type": "string",
                                    "examples": [ "read", "write" ]
                                }
                            },
                            "locations": {
                                "type": "array",
                                "items": {
                                    "type": "string",
                                    "examples": [ "https://server.example.net/" ]
                                }
                            },
                            "datatypes": {
                                "type": "array",
                                "items": {
                                    "type": "string",
                                    "examples": [ "images", "metadata" ]
                                }
                            }, 
                            "identifier": {
                                "type": "string"
                            },
                            "privileges": {
                                "type": "array",
                                "items": {
                                    "type": "string",
                                    "examples": [ "admin" ]
                                }
                            }
                        }
                    }
                },
                "label": {
                    "type": "string"
                },
                "flags": {
                    "type": "array",
                    "items": {
                        "type": "string"
                    }
                }
            }
        },
        "subject": {
            "type": "object",
            "properties": {
                "sub_id_formats": {
                    "type": "array",
                    "items": {
                        "type": "string",
                        "enum": [
                            "opaque",
                            "iss_sub",
                            "account",
                            "email",
                            "phone_number",
                            "did"
                        ]
                    }
                },
                "assertion_formats": {
                    "type": "array",
                    "items": {
                        "type": "string",
                        "enum": [
                            "id_token",
                            "saml2"
                        ]
                    }
                },
                "sub_ids": {
                    "type": "array",
                    "$ref": "#/user/sub_ids"
                }
            }
        }, 
        "client": {
            "type": [
                "object",
                "string"
            ],
            "required": [
                "key"
            ],
            "properties": {
                "key": {
                    "type": [
                        "object",
                        "string"
                    ],
                    "required": [
                        "proof"
                    ],
                    "properties": {
                        "proof": {
                            "anyOf": [
                                {
                                "type": "string",
                                "enum": ["httpsig", "mtls", "jwsd", "jws"]
                                }, 
                                {
                                "type": "object",
                                    "properties": {
                                        "method": {
                                            "type": "string",
                                            "enum": ["httpsig", "mtls", "jwsd", "jws"]
                                        },
                                        "if":   { "properties": { "method": { "enum": [ "httpsig" ] } } }, 
                                        "then": { "properties": { "alg": { "type": "string" }, "content-digest-alg": { "type": "string" } , "required": ["alg","content-digest-alg"] } }
                                    }
                                }
                            ]
                        },
                        "jwk": {
                            "type": "object",
                            "required": [
                                "kid",
                                "alg"
                            ],
                            "properties": {
                                "kid": {
                                    "type": "string"
                                },
                                "alg": {
                                    "type": "string",
                                    "not": {"enum":["none"]}
                                }
                            }
                        },
                        "cert": {
                            "type": "string"
                        },
                        "cert#S256": {
                            "type": "string"
                        }
                    }
                },
                "class_id": {
                    "type": "string"
                }, 
                "display": {
                    "type": "object",
                    "properties": {
                        "name": {
                            "type": "string"
                        },
                        "uri": {
                            "type": "string"
                        }
                    },
                    "examples": [{
                        "name": "My Client Display Name",
                        "uri": "https://example.net/client"
                    }]
                }
            }

        },
        "user": {
            "type": [
                "object",
                "string"
            ],
            "properties": {
                "sub_ids": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "required": [
                            "format"
                        ],
                        "properties": {
                            "format": {
                                "type": "string",
                                "$ref": "#/subject/subject_id_formats"
                            },
                            "allOf": [
                                {
                                "if": {   "properties": { "subject_type": { "const": "account" } } },
                                "then": { "properties": { "uri": { "type": "string" } }, "required": [ "uri" ] }
                                },
                                {
                                "if": {  "properties": { "subject_type": { "const": "email" } } },
                                "then": {"properties": { "email": { "type": "string" } }, "required": [ "email" ] } 
                                },
                                {
                                "if": {  "properties": { "subject_type": { "const": "phone-number" } } },
                                "then": {"properties": { "phone_number": { "type": "string" } }, "required": [ "phone_number" ] } 
                                },
                                {
                                "if": {  "properties": { "subject_type": { "const": "iss-sub" } } },
                                "then": {"properties": { "iss": { "type": "string" }, "sub": { "type": "string" } }, "required": ["uri","sub"] }
                                },                            
                                {
                                "if": {  "properties": { "subject_type": { "const": "opaque" } } },
                                "then": {"properties": { "id": { "type": "string" } }, "required": [ "id" ] }
                                },
                                {
                                "if": {  "properties": { "subject_type": { "const": "did" } } },
                                "then": {"properties": { "url": { "type": "string" } }, "required": [ "url" ] }
                                }
                            ]
                        }
                    }
                },
                "assertions": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "required": [
                            "format",
                            "value"
                        ],
                        "properties": {
                            "format": {
                                "type": "string"
                            },
                            "value": {
                                "type": "string"
                            }
                        }
                    },
                    "examples": [
                        [{
                            "format": "id_token",
                            "value": "eyj..."
                        }]
                    ]
                }
            }
        },
        "interact": {
            "type": "object",
            "required": [
                "start"
            ],
            "properties" : {
                "start": {
                    "type": "array",
                    "items": {
                        "type": "string",
                        "enum": [
                            "redirect",
                            "app",
                            "user_code",
                            "user_code_uri"
                        ]
                    }
                },
                "finish": {
                    "type": "object",
                    "required": [
                        "method",
                        "uri",
                        "nonce"
                    ],
                    "properties": {
                        "method": {
                            "type": "string",
                            "enum": [
                                "redirect",
                                "push"
                            ]
                        },
                        "uri": {
                            "type": "string"
                        },
                        "nonce": {
                            "type": "string"
                        }
                    }
                },
                "hints": {
                    "type": "object",
                    "properties": {
                        "ui_locales": {
                            "type": "array",
                            "items": {
                                "type": "string",
                                "pattern": "^[a-z]{2,}-[A-Z]{2,}$"
                            }
                        }
                    },
                    "examples": [{
                        "ui_locales": [
                            "en-US",
                            "fr-CA"
                        ]
                    }]
                }
            }
        }
    }                   
}


```

## Schema for the GNAP response

```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/gnap.res.schema.json",
  "title": "response",
  "type": "object",
  "properties": {
    "access_token": {
        "type",
        "required": [
            "access"
        ],
        "properties": {
            "access": {
                "type": "array"
                "items": {
                    "type": [
                        "object",
                        "string"
                    ],
                    "required": [
                        "type"
                    ],
                    "properties": {
                        "type": {
                            "type": "string",
                            "examples": [ "photo-api" ]
                        },
                        "actions": {
                            "type": "array",
                            "items": {
                                "type": "string",
                                "examples": [ "read", "write" ]
                            }
                        },
                        "locations": {
                            "type": "array",
                            "items": {
                                "type": "string",
                                "examples": [ "https://server.example.net/" ]
                            }
                        },
                        "datatypes": {
                            "type": "array",
                            "items": {
                                "type": "string",
                                "examples": [ "images", "metadata" ]
                            }
                        },
                        "identifier": {
                            "type": "string"
                        },
                        "privileges": {
                            "type": "array",
                            "items": {
                                "type": "string",
                                "examples": [ "admin" ]
                            }
                        }
                    }
                }
            }
        }
    },
    "continue": {
        "type": "object",
        "required": [
            "uri",
            "access_token"
        ],
        "properties": {
            "uri": {
                "type": "string"
            },
            "wait": {
                "type": "integer",
                "minimum": 0
            },
            "access_token": {
                "type": "object",
                "$ref": "#/access_token"
            }
        },
    },
    "interact": {
        "type": "object",
        "properties" : {
            "redirect": {
                "type": "string"
            },
            "app": {
                "type": "string"
            },
            "user_code": {
                "type": "string"
            },
            "user_code_uri": {
                "type": "string"
            },
            "finish": {
                "type": "string"
            },
            "expires_in": {
                "type": "integer",
                "minimum": 0
            }
        }
    },
    "subject": {
        "type": "object",
        "properties": {
            "sub_ids": {
                "type": "array",
                "items": {
                    "type": "object",
                    "required": [
                        "format"
                    ],
                    "properties": {
                        "format": {
                            "type": "string",
                            "enum": [
                                "opaque",
                                "iss_sub",
                                "account",
                                "email",
                                "phone_number",
                                "did"
                            ]
                        },
                        "allOf": [
                            {
                            "if": {   "properties": { "subject_type": { "const": "account" } } },
                            "then": { "properties": { "uri": { "type": "string" } }, "required": [ "uri" ] }
                            },
                            {
                            "if": {  "properties": { "subject_type": { "const": "email" } } },
                            "then": {"properties": { "email": { "type": "string" } }, "required": [ "email" ] }
                            },
                            {
                            "if": {  "properties": { "subject_type": { "const": "phone-number" } } },
                            "then": {"properties": { "phone_number": { "type": "string" } }, "required": [ "phone_number" ] }
                            },
                            {
                            "if": {  "properties": { "subject_type": { "const": "iss-sub" } } },
                            "then": {"properties": { "iss": { "type": "string" }, "sub": { "type": "string" } }, "required": ["uri","sub"] }
                            },
                            {
                            "if": {  "properties": { "subject_type": { "const": "opaque" } } },
                            "then": {"properties": { "id": { "type": "string" } }, "required": [ "id" ] }
                            },
                            {
                            "if": {  "properties": { "subject_type": { "const": "did" } } },
                            "then": {"properties": { "url": { "type": "string" } }, "required": [ "url" ] }
                            }
                        ]
                    }
                }
            },
            "assertions": {
                "type": "array",
                "items": {
                    "type": "object",
                    "required": [
                        "format",
                        "value"
                    ],
                    "properties": {
                        "format": {
                            "type": "string"
                        },
                        "value": {
                            "type": "string"
                        }
                    }
                },
            },
            "updated_at": {
                "type": "string"
            }
        }
    },
    "instance_id": {
        "type": "string"
    },
    "error": {
        "type": [
            "object",
            "string"
        ]
    }
  }
}
```
