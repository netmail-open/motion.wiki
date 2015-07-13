    {
        "$schema": "http://json-schema.org/draft-04/schema#",
        "type": "object",
        "properties": {
            "name": {
                "type": "string",
                "description": "Name of the service"
            },
            "description": {
                "type": "string",
                "description": "Quick description of the service"
            },
            "requests": {
                "type": "array",
                "description": "Message properties the service uses as input",
                "items": {
                    "type": "string"
                }
            },
            "requires": {
                "type": "array",
                "description": "Message properties the service NEEDS as input",
                "items": {
                    "type": "string"
                }
            },
            "modifies": {
                "type": "array",
                "description": "Message properties the service may modify",
                "items": {
                    "type": "string"
                }
            },
            "endpoint": {
                "type": "string",
                "format": "uri",
                "description": "URI of the service; message data is POSTed here"
            }
        },
        "required": [
            "name",
            "description",
            "examines",
            "modifies",
            "endpoint"
        ]
    }
