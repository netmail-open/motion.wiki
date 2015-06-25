Motion is an open project from [[Netmail|http://netmail.com]] which presents a new, modern means of interacting with an messages.

The goal of Motion is to describe a mechanism by which any source of messages, (ie an MTA, Archive system, chat server, email client, etc) can learn more about a message and can act on a message based on what was learned. This is achieved by use of motion services.

Goals:
+ Built-in and external services
  - Condition services: match message data with criteria
  - Action services: policy engine, delivery, anything (outside scope)
- Accept mail from authenticated sources (augment, not replace SMTP)
- Act as (or replace) submission port
- Reference implementation in NodeJS: condition services, forward to SMTP

This wiki currently serves as a testing grounds for ideas, plans, examples and possibilities.  As tools develop and details gel, it will serve as additional documentation and conceptual background for the project.

If you would like to become involved or have any questions, feel free and encouraged to contact owen.swerkstrom@netmail.com or micah.gorrell@netmail.com about Motion or any of Netmail's open works.