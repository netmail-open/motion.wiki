    {
        "type": "object",
        "properties": {
            "name": {
                "type": "string",
                "required": true,
                "description": "Name of the service"
            },
            "description": {
                "type": "string",
                "required": true,
                "description": "Quick description of the service"
            },
            "examines": {
                "type": "array",
                "required": true,
                "description": "List of message properties which the service uses as input",
                "items": {
                    "type": "string"
                }
            },
            "modifies": {
                "type": "array",
                "required": true,
                "description": "List of message properties which the service may change",
                "items": {
                    "type": "string"
                }
            },
            "endpoint": {
                "type": "string",
                "format": "uri",
                "required": true,
                "description": "URI of the service; message data is posted here"
            }
        }
    }
