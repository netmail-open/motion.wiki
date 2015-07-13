Base message schema:

    {
        "$schema": "http://json-schema.org/draft-04/schema#",
        "type": "object",
        "properties": {
        }
    }

Email message schema (Based on JMAP, see http://jmap.io/spec.html#messages):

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
            },
            "from": {
            },
            "to": {
            },
            "cc": {
            },
            "bcc": {
            },
            "replyTo": {
            },
            "subject": {
            },
            "date": {
            },
            "size": {
            },
            "preview": {
            },
            "textBody": {
            },
            "htmlBody": {
            },
            "attachments": {
            },
            "attachedMessages": {
            }
        }
    }