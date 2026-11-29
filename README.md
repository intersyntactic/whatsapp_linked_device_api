# is_whatsapp_linked_device_api

What a WhatsApp linked device reports. The linked device
([whatsapp_linked_device](https://github.com/intersyntactic/whatsapp_linked_device))
writes one entry per event it receives, and its relay records each one; whatsapp_module
reads them back.

## Entries

`LinkedEntry.fromJson` reads one entry, and every case has a `toJson`. A reader switches on
all three cases:

- `LinkedMessage`: a message a person sees. Its `content` is a `LinkedText`, a `LinkedPoll`,
  or an `UnknownLinkedContent`.
  A reply carries `replyTo`: the quoted message's id, its author (a `LinkedSender`),
  `fromThisAccount` (whether this account wrote the quoted message), and the quoted text
  when the reply includes it.
  `mentionsThisAccount` says whether the message @mentions this account, by its LID or its
  phone number; it is always false in a direct message. With `replyTo.fromThisAccount`, it
  tells a reader whether a group message is addressed to this account, without the reader
  knowing the account's ids.
- `LinkedPollVote` (kind `poll-vote`): a vote, already decrypted into the names of the
  selected options. `poll` is the id of the `LinkedPoll` message voted in. A later vote from
  the same voter replaces an earlier one, and an empty `selected` takes the vote back. A
  vote itself holds the SHA-256 of each option's name, so naming options loses nothing. A
  vote in a poll this device never received (one sent before it was linked) can't be
  decrypted, so it is never an entry.
- `UnknownLinkedEntry`: a kind this version doesn't know, kept whole. The same goes for
  `UnknownLinkedContent`. A newer writer can add a kind without breaking an older reader,
  and passing one on loses nothing.

A known kind is read strictly: a field missing, extra, of the wrong type or malformed is a
`FormatException`.

Every known entry carries:

- `chat`: a `LinkedChat`, which is the other person's LID for a direct message, or the group.
  A person can arrive under their phone number in one stanza and their LID in the next, so a
  direct message's chat is always the LID: one person is one chat. The writer resolves a
  phone number to its LID before it writes, and `LinkedChat` refuses a phone number.
- `id`: the message's id within that chat, the stanza's `id`.
- `sender`: a `LinkedSender` with the person's LID, their phone number, or both when the
  stanza gave both. At least one is always there.
- `sentAt`: when the sender's device sent it, from the stanza's `t`, in UTC.
- `fromThisAccount`: whether the account's own phone or one of its other linked devices sent
  it.

## What the writer promises

- **Dedupe on `key`, which is chat plus message id.** Delivery is at least once, so the same
  event can be reported again, always under the same key.
- **At most one `LinkedMessage` per stanza.** A stanza with two content parts is trouble the
  writer reports, never two entries. A stanza with only protocol parts (sender keys, bare
  context info) is never an entry.
- **No encryption details.** How a message was encrypted is the device's business, not the
  reader's.

## Addresses

`WhatsAppJid` is an address with no device: `…@s.whatsapp.net` (a phone number), `…@lid` or
`…@g.us`. Only `parse` makes one, and it refuses a device (`user:4@…`), a broadcast and any
other server. `LinkedMessageId` is a message id, also made only by `parse`. It is a
stanza's id, not the Cloud API's `wamid.…`.

These are the linked device's addresses. They are not the Cloud API's ids that
`is_conversation_vocabulary`'s `WhatsAppChat` uses, although both name a phone number by the
same digits.

## How the relay records it

Each entry is recorded with `is_docking_station_api`'s `encodeRelayedEvent`, under source
`whatsapp-linked` (kind `whatsapp-linked-event`). Its `bytes` are the UTF-8 of
`jsonEncode(entry.toJson())`.

It depends only on `checked_json`.
