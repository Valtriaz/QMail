# QMail v0.1

**QMail** is a command-line email application prototype that demonstrates encrypted email communication using simulated quantum key generation. It allows users to send and receive encrypted messages through Gmail.

> **Note:** QMail v0.1 is an experimental prototype, not a production-ready secure email solution.

## Features

- Send encrypted emails through Gmail SMTP.
- Receive encrypted emails through Gmail IMAP.
- Simulated quantum key generation.
- Automatic encryption before sending.
- Automatic key and ciphertext extraction when receiving.
- Command-line interface for straightforward operation.

## Requirements

- Windows operating system.
- A Gmail account.
- Gmail 2-Step Verification enabled.
- A Gmail App Password.
- IMAP enabled in Gmail for receiving emails.
- SMTP access for sending emails.

## Running QMail

1. Download `QMail.exe` from the [Releases](../../releases) section.
2. Run `QMail.exe`.
3. The CLI menu will appear:

```text
========================
        QMail v0.1
========================

1. Send Email
2. Receive Email
3. Exit
```

## Sending a Secure Email

1. Launch `QMail.exe`.
2. Select **1. Send Email**.
3. Enter your Gmail address.
4. Enter your Gmail App Password when prompted.
5. Enter the recipient's email address.
6. Enter your message.
7. QMail will generate a simulated quantum key, encrypt the message, and send the encrypted email.

## Receiving a Secure Email

1. Launch `QMail.exe`.
2. Select **2. Receive Email**.
3. Enter your Gmail address.
4. Enter your Gmail App Password when prompted.
5. QMail will fetch the latest matching encrypted email from your Inbox.
6. It will extract the packaged key and ciphertext, then decrypt the message.

## Gmail Configuration

QMail requires a **Gmail App Password**. Do not use your regular Google Account password.

### Creating a Gmail App Password

1. Sign in to your Google Account.
2. Enable **2-Step Verification** if it is not already enabled.
3. Open your Google Account's [App Passwords](https://myaccount.google.com/apppasswords) page.
4. Create a new App Password.
5. Give it a name such as `QMail`.
6. Generate the password and save it securely.

Example format:

```text
ABCD EFGH IJKL MNOP
```

Use this generated App Password when QMail requests your credentials.

### Additional Gmail Requirements

- **2-Step Verification:** Must be enabled.
- **App Password:** Required for authentication.
- **IMAP:** Must be enabled in Gmail for receiving emails.
- **SMTP:** Must be accessible for sending emails.

Never share your App Password or commit it to your Git repository.

## Security Considerations

**QMail v0.1 is experimental and should not be used to transmit sensitive or confidential information.**

The current implementation has important security limitations:

- The encryption key is embedded in the email package alongside the ciphertext.
- Anyone who obtains the complete package may be able to recover the key and decrypt the message.
- The simulated quantum key generation does not constitute real quantum key distribution (QKD).
- The application has not been established as suitable for production-grade secure communication.

These limitations mean that QMail v0.1 demonstrates an encryption workflow but does not provide end-to-end security against an attacker who can access the complete email package.

## Troubleshooting

| Problem | Possible Solution |
|---|---|
| Email sending fails | Verify your Gmail address, App Password, and SMTP access. |
| Email receiving fails | Verify your Gmail address, App Password, and IMAP settings. |
| No encrypted email is found | Check that a matching QMail email exists in your Inbox. |
| Gmail authentication fails | Ensure you are using an App Password rather than your regular account password. |
| Windows displays a security warning | Run the executable only if you trust the source of the build. |

## Version

**Current Version:** `v0.1`

QMail v0.1 is an initial prototype release.

---

*Built as an experimental project exploring encrypted email communication and simulated quantum key generation.*
