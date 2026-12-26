# emailhelpers

Vibe-coded Email Helpers for Sequoia-PGP

## Why I wrote these

[The threat to classical cryptographic algorithms is emerging much sooner than expected](https://rebel1725.codeberg.page/blog/en/post/ed25519-keys-users-please-action-as-soon-as-possible/), which may force us to adopt post-quantum cryptography (PQC) earlier than anticipated, even though mainstream email clients such as Mozilla Thunderbird, Evolution and KMail do not yet support OpenPGP v6 or integration with Sequoia-PGP.

However, the format for encrypted and signed emails using OpenPGP v6 has already been standardised. So, rather than waiting for email clients to add support, I implemented a solution myself to meet my needs.

## How to use

First, edit `config.toml`.

`compose_email` creates an email message and invokes `sq` to handle encryption and signing. Just follow the on-screen instructions. It will then create `email-to-send.eml`.

`send_email` sends `email-to-send.eml` through your SMTP server. After running it, open your favourite file manager, then drag `email-to-send.eml` into the Sent folder for your mailbox in Thunderbird.

`receive_email` decrypts `email-to-receive.eml` and verifies its signature. It then creates `email-received.eml`, which you can open in Thunderbird to read the message.

## Dependencies

You need Python 3.11 or later. No third-party Python packages are required.

You also need Sequoia's `sq` command-line tool installed on your computer.

## Licence

Copyright (C) 2026  Rebel Zhang

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.
