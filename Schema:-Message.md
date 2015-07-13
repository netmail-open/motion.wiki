Base message schema:

    {
        "$schema": "http://json-schema.org/draft-04/schema#",
        "type": "object",
        "properties": {
        },
        "required": [
            "to",
            "from",
            "body"
        ]
    }

"#/email/message" schema (Based on JMAP, see http://jmap.io/spec.html#messages):

    {
        "$schema": "http://json-schema.org/draft-04/schema#",
        "type": "object",
        "properties": {
            "id": {
                "type": "string"
            },
            "threadId": {
                "type": "string"
            },
            "mailboxIds": {
                "type": [ "string", "array" ],
                "items": {
                    "type": "string"
                }
            },
            "inReplyToMessageId": {
                "type": [ "string", "null" ]
            },
            "isUnread": {
                "type": "boolean"
            },
            "isFlagged": {
                "type": "boolean"
            },
            "isAnswered": {
                "type": "boolean"
            },
            "isDraft": {
                "type": "boolean"
            },
            "hasAttachment": {
                "type": "boolean"
            },
            "rawUrl": {
                "type": "string",
                "format": "uri"
            },
            "headers": {
                "type": "object",
                "patternProperties": {
                    ".*": {
                        "type": "string"
                    }
                }
            },
            "from": {
                "$ref": "#/email/emailer"
            },
            "to": {
                "type": [ "array", "null" ],
                "items": {
                    "$ref": "#/email/emailer"
                }
            },
            "cc": {
                "type": [ "array", "null" ],
                "items": {
                    "$ref": "#/email/emailer"
                }
            },
            "bcc": {
                "type": [ "array", "null" ],
                "items": {
                    "$ref": "#/email/emailer"
                }
            },
            "replyTo": {
                "$ref": "#/email/emailer"
            },
            "subject": {
                "type": "string"
            },
            "date": {
                "type": "string",
                "format": "date-time"
            },
            "size": {
                "type": "integer"
            },
            "preview": {
                "type": "string"
            },
            "textBody": {
                "type": [ "string", "null" ]
            },
            "htmlBody": {
                "type": [ "string", "null" ]
            },
            "attachments": {
                "type": [ "object", "null" ],
                "properties": {
                    "id": {
                        "type": "string"
                    },
                    "url": {
                        "type": "string",
                        "format": "uri"
                    },
                    "type": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "size": {
                        "type": "integer"
                    },
                    "isInline": {
                        "type": "boolean"
                    },
                    "width": {
                        "type": "integer"
                    },
                    "height": {
                        "type": "integer"
                    }
                }
            },
            "attachedMessages": {
                "type": "object",
                "patternProperties": {
                    "$ref": "#/email/message"
                }
            }
        }
    }

referenced "#/email/emailer" schema:

    {
        "$schema": "http://json-schema.org/draft-04/schema#",
        "type": [ "object", "null" ],
        "properties": {
            "name": {
                "type": "string"
            },
            "email": {
                "type": "string",
                "format": "email"
            }
        }
    }
