BUG HUNTER TOOL KIT — packaged files

Included files:
- bug hunter tool kit.sh : main command
- setup.sh               : Linux dependency installer
- admin_wordlist.txt     : admin-path list used by --admin

Run the normal full scan (default; no admin options):
  chmod +x "bug hunter tool kit.sh" setup.sh
  "./bug hunter tool kit.sh" -d example.com

Run only the admin finder:
  "./bug hunter tool kit.sh" -d example.com --admin

Any admin-finder setting also selects admin-finder-only mode, for example:
  "./bug hunter tool kit.sh" -d example.com --admin-finder-both
  "./bug hunter tool kit.sh" -d example.com --admin-finder-threads 5

Install on supported Linux systems:
  sudo bash setup.sh

After installation:
  bug -d example.com --admin

The installer places the wordlist at:
  /usr/local/share/bug-hunter/admin_wordlist.txt

The --admin mode and any --admin-finder-* option run only the admin finder;
without admin options, the normal full scan runs. Use it only on systems you
own or are explicitly authorized to test. The legacy --admin-finder spelling
remains accepted.
