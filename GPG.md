### Troubleshooting
1. **GPG does not require passphare**

Gpg-agent remebers passphrases for some time for some reason. That's why after work with encrypted files, you have to send SIGHUP signal to the agent, so 
 1. first look what is pid of gpg-agent `ps aux | grep gpg-agent`
 2. then `kill -s SIGHUP [pid]`

