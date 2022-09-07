This is a cheat sheet for dealing with multiple github accounts and ssh keys.

If you are using git-bash, you have to restart the ssh-agent and reload your keys *every* time.  Ugh.  The relevant commands are these:
* `eval $(ssh-agent -s)`
* `ssh-add -l`
* `ssh-add ~/.ssh/your_key_file_name` which might be id_rsa if it is the default

But if you have anaconda installed, and are using git from that window (or similar) you can set yourself up better.  With this you will still have to enter the passphrase with each push, and that is not necessarily a bad thing.

You must have cloned the repository from github using the ssh url to use ssh authentication.
* `git clone git@github.com:github-username/repository_link local_directory`

In each of you local project directories, your .git/config file should include the sshCommand under [core] like this:
`sshCommand = ssh -i ~/.ssh/your_key_file_name" to .git/config for your_directory`

And in your ssh config, make sure it points to the right keys for the right things:
```
Host your_key_file_name
  HostName github.com
  User github-username
  IdentityFile ~/.ssh/your_key_file_name
  
Host your_key_file_name
  HostName github.com
  User github-username
  IdentityFile ~/.ssh/your_key_file_name
```

Finally, I read somewhere in the github documentation that it mattered if you inital checkout was by ssh or https.  It turns out in practice that was not the case, as long as I set up .git/config correctly, I could use ssh for a respositoiry started under https access.

This variety is a little cleaner:

```
Host github.com
	IdentityFile ~/.ssh/a_specific_key_file
	
Host github.com *.github.com
    User           git
    Hostname       github.com
    IdentitiesOnly yes
```

References:
* Testing your setup:  https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/testing-your-ssh-connection
* Managing multiple keys:  https://stackoverflow.com/questions/2419566/best-way-to-use-multiple-ssh-private-keys-on-one-client
* More canonical on multiple keys:  https://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/
* https://www.ssh.com/academy/ssh/openssh
* https://github.com/TGillispie/ssh-basics-and-more
    * https://www.marcobehler.com/guides/ssh-cheat-sheet
    * https://www.ssh.com/academy/ssh/openssh