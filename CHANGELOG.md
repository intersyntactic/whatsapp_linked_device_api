# Changelog

## 0.2.0-dev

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
