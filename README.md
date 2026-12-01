# claude-ham-

A place where hams can share their Claude research and creations.

Entries live in `entries/`, one markdown file per topic, and are searchable from Claude through a connector.

## Connect it to Claude

The server is private. Ask the maintainer for the connection link, which ends in `?key=` followed by a code. Keep it to yourself.

1. In Claude, open Customize, then Connectors.
2. Choose Add, then Add custom connector.
3. Name it anything, for example Ham Knowledge.
4. Paste the connection link you were given as the address and leave sign-in set to none.
5. Click Add, then switch the connector on in the chat you are using.

Free Claude accounts can have one custom connector. On Team and Enterprise plans an organization owner has to add it.

## Use it

Ask Claude a ham radio question, for example "What have other hams done for a 40m end-fed antenna?" Claude searches the shared entries and cites the author's callsign.

## Share your work

Tell Claude to share what you built or figured out. It will draft an entry, ask for your callsign, remove private details, show you the draft, and submit it after you confirm. A maintainer reviews it before it goes live.

Each entry is one topic and can be up to 20,000 characters, so a large project is shared as several entries.

Please don't include home addresses, phone numbers, emails, passwords, or license details.

## Categories

antennas, code-plugs, software, digital-modes, operating, repeaters, contesting, satellites, emcomm, build-projects

## For maintainers

Submissions arrive as pull requests. Review and merge to publish. The server code is in `server/`, with deployment notes in `server/README.md`.
