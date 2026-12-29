# The server would not send email

SMTP ports were closed

- **Symptom**: The mail code could not connect
- **Cause**: The VPS provider blocks SMTP and IMAP ports
- **Way around**: Gmail API over HTTPS, port 443
- **Lesson**: Test the ports before you design around them
