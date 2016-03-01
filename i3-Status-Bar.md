- keeping all configuration files in `~/.i3`
- all additional scripts for status information in `~/.i3/bar

i3 blocks
---------
- installation: `yaourt -S i3blocks`
- all i3 blocks scripts (battery, CPU, Memory...) are in /usr/lib/i3blocks/
- great page to follow: http://kumarcode.com/Colorful-i3/
 - to have a cool icons, it is necessary to download fonts from the latter webpage
 - necessary to compile the mail.sh script, because otherwise the password would be visible
  - to do that: `yaourt -S shc` and `shc -r -v -T -f mail.sh && sudo chown root mail.sh && sudo chmod 711 mail.sh`
