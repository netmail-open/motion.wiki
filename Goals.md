The goal of Motion is to describe a mechanism to examine messages, and to perform actions based on the things that were learned.

There are many ways currently to act on an email in transit. Many MTAs provide a mechanism of performing checks during the mail flow. Unfortunately however these tend to be limited to the MTA. The goal of motion is to make these checks and actions reusable at any point in the life cycle of an email, or any other form of message.

For example, imagine you have just written a service for your MTA that looks for offensive words and censors them. This is useful, but it only covers one case. The goal of motion is that your service could be used for any of the following (and many other cases):
- Identify offensive messages in an archive
- Censor mail in an archive
- Allow a user to check their message for offensive content before sending
- Censor chat messages
- Monitor company social media accounts for offensive content.

Motion does this by breaking the service down into two components. Services that examine messages and services that act on messages. By separating these a generic examination service may be used regardless of the source of the message before applying an action that may or may not be related to the examination service.

A service to examine a message and report any offensive words can be used for all of the examples above, but may not be able to implement all of the desired actions. The logic that determines what services should examine a message and what actions to take based on the results is outside of the scope of Motion.