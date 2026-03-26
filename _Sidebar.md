## Generate SSH key

`ssh-keygen -t ed25519 -C "your_email@example.com"`

## Start SSH agent

`eval "$(ssh-agent -s)"`

## Add key to agent

`ssh-add ~/.ssh/<your_key_name>`

## Copy public key

`cat ~/.ssh/<your_key_name.pub>`

## SSH config (force correct key)
`vim ~/.ssh/config`

```
Host <your_name>
  HostName github.com
  User git
  IdentityFile ~/.ssh/<your_key_name>
  IdentitiesOnly yes
  AddKeysToAgent yes
  UseKeychain yes
```

## Set remote with alias
`git remote set-url origin git@<your_name>:<username>/repo.git`