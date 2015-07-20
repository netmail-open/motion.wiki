Motion: RESTful JSON interface for message services

###Abstract
Motion defines a method of communication between a source of messages and
services that either provide additional detail about a message or perform
actions on a message.

###Copyright Notice
Copyright (c) 2015 Netmail, Inc.

###1.  Introduction
The goal of Motion is to describe a mechanism by which any source of messages,
(ie an MTA, Archive system, chat server, email client, etc) can learn more about
a message and can act on a message based on what was learned. This is achieved
by use of motion services.

###2.  Conventions and Terminology
 The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119 [RFC2119].

The terms "JSON", "JSON text", "JSON value", "member", "element", "object",
"array", "number", "string", "boolean", "true", "false", and "null" in this
document are to be interpreted as defined in RFC 4627 [RFC4627].


###3.  Overview

###4.  Manifest

A Motion service is defined by a manifest that tells a consumer of the service
how to talk to it, and what exactly the service provides. The manifest must
follow the schema defined in [section 6.1](#6.1).

####4.1 Example Manifest

	{
		"name": "translate",
		"description": "Translates a message from one language to another",
		"requires": [ "subject", "body", "htmlBody" ],
		"requests": [ ],
		"modifies": [ "subject", "body", "htmlBody" ],
		"endpoint": "http://translate.example.com/translate/"
	}

####4.2 requires

A service MUST provide a list of fields that it requires in order to process a
message. Each item in the list should be either the name of a top level field,
or an array of names.

An example of a "requires" list for a service that requires the message body and
a name and email address for each recipient:

	"requires": [
		"body",
		[ "recipient", "name" ],
		[ "recipient", "address" ]
	]

####4.3 requests

A service MAY provide a list of fields that it can use but does not require. The
format is identical to the "requires" list.

####4.4 modifies

A service MUST provide a list of fields that it may modify. The format is
identical to the "requires" list.

Any fields in the "modifies" list MAY be included in a message response. An
example of a "modifies" list for a service that returns a modified message body:

	"modifies": [ "body", "htmlBody" ]

####4.5 endpoint

A service MUST provide a URL, or an array of URLs that can be used to create a
configured instance of a service.

####4.6 accepts

	// TODO Describe syntax for specifying a JSON schema that the service
	//		accepts and how to reference a JSON schema that is not defined by
	//		the specification.


###5.  Configuration

###6.  Message processing

###7.  Schema

####7.1. <a name="6.1">Manifest</a>

####7.2. Message

####7.2.1. Base Message

####7.2.2. rfc822 message

####7.2.3. rfc822 submission



