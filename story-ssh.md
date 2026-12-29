# Password login was still on

Even though a file said otherwise

- **Two files disagreed**: One allowed passwords, one did not
- **First one wins**: SSH keeps the first value it reads
- **Check the result**: sudo sshd -T shows what is really in effect
- **Fix safely**: Test a key login before closing your session
