Motion: RESTful JSON interface for message services

###Abstract
Motion describes a standard set of interactions for services which will scan and/or process messages.

###Copyright Notice
Copyright (c) 2015 Netmail, Inc.

###1.  Introduction
The goal of Motion is to describe a mechanism by which any source of messages, (ie an MTA, Archive system, chat server, email client, etc) can learn more about a message and can act on a message based on what was learned. This is achieved by use of motion services.

###2.  Conventions and Terminology
 The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 [RFC2119].

The terms "JSON", "JSON text", "JSON value", "member", "element", "object", "array", "number", "string", "boolean", "true", "false", and "null" in this document are to be interpreted as defined in RFC 4627 [RFC4627]. 