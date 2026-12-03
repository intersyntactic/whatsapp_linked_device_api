# Changelog

## 0.4.2

- Depends on is_shapes ^0.7.0 and is_conversation_vocabulary ^0.3.3. No API of this
  package changes.

## 0.4.1

- Depends on checked_json ^0.5.0, is_shapes ^0.6.2 and is_conversation_vocabulary ^0.3.1.
  No API of this package changes.

## 0.4.0

- Depends on is_conversation_vocabulary ^0.3.0, so `LinkedChat.address()` hands back the
  same `AddressInExternalSystem` that `RepliesThroughDriverToAddress` takes. No API of
  this package changes.

## 0.3.0

- `LinkedChat.address()`, the chat as an `AddressInExternalSystem`
  (`whatsapp-linked:<jid>`), and `LinkedChat.parseAddress`, which reads one back, or null
  for another source or a JID a chat refuses.
- `LinkedSender.actorId()`, the sender as an `ActorId` (`whatsapp-linked:<jid>`), by
  `LinkedSender.actorJid`: the LID when there is one, else the phone number.
  `LinkedSender.actorJidOf` reads back that JID, or null for another source, a group or a
  device.
- Depends on is_conversation_vocabulary and is_shapes, for those two types.

## 0.2.0

- **Breaking:** `LinkedMessage.mentionsThisAccount`, whether the message @mentions this
  account. Always written, and false in a direct message.
- **Breaking:** `LinkedReply.fromThisAccount`, whether this account wrote the quoted
  message. Always written.
- Both are read strictly: an entry missing either is a `FormatException`.

## 0.1.0

- `LinkedEntry`, with `LinkedMessage` (text or poll content), `LinkedPollVote` and
  `UnknownLinkedEntry`, and their JSON.
- `LinkedReply`, what a reply quotes.
- `LinkedChat`, `LinkedSender`, `WhatsAppJid` and `LinkedMessageId`.
