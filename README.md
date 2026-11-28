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
- `LinkedPollVote`: a vote, already decrypted into the names of the selected options. `poll`
  is the id of the `LinkedPoll` message voted in. A later vote from the same voter replaces
  an earlier one, and an empty `selected` takes the vote back.
- `UnknownLinkedEntry`: a kind this version doesn't know, kept whole. The same goes for
  `UnknownLinkedContent`. A newer writer can add a kind without breaking an older reader,
  and passing one on loses nothing.

A known kind is read strictly: a field missing, extra, of the wrong type or malformed is a
`FormatException`.

Every known entry carries:

- `chat`: the other person for a direct message, or the group.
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
other server. `WhatsAppMessageId` is a message id, also made only by `parse`.

These are the linked device's addresses. They are not the Cloud API's ids that
`is_conversation_vocabulary`'s `WhatsAppChat` uses, although both name a phone number by the
same digits.

## How the relay records it

Each entry is recorded with `is_docking_station_api`'s `encodeRelayedEvent`, under source
`whatsapp-linked` (kind `whatsapp-linked-event`). Its `bytes` are the UTF-8 of
`jsonEncode(entry.toJson())`.

It depends only on `checked_json`.
