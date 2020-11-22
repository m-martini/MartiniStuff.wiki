This is a cheat sheet for dealing with multiple github accounts and ssh keys.

If you are using git-bash, you have to restart the ssh-agent and reload your keys *every* time.  Ugh.  The relevant commands are these:
* `eval $(ssh-agent -s)`
* `ssh-add -l`
* `ssh-add ~/.ssh/your_key_file_name` which might be id_rsa if it is the default

But if you have anaconda installed, and are using git from that window (or similar) you can set yourself up better.  With this you will still have to enter the passphrase with each push, and that is not necessarily a bad thing.

You must have cloned the repository from github using the ssh url to use ssh authentication.
* `git clone git@github.com:github-username/repository_link local_directory`

In each of you local project directories, your .git/config file should include the sshCommand under [core] like this:
`sshCommand = ssh -i ~/.ssh/your_key_file_name" to .git/config for MartiniStuff.usgs.wiki`

And in your ssh config, make sure it points to the right keys for the right things:
```
Host github_mmartini-noaa-ed25519
  HostName github.com
  User mmartini-noaa
  IdentityFile ~/.ssh/github_mmartini-noaa-ed25519
  
Host github_mmartini-usgs-ed25519
  HostName github.com
  User mmartini-usgs
  IdentityFile ~/.ssh/github_mmartini-usgs-ed25519
```