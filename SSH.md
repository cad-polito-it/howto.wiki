# How to setup ssh keys 

Howto setup an ssh key for not typing the password when you are accessing a server.

In order to generate the ssh keys:

```
ssh-keygen 
```
You can generate a key in differt way, abd by using different algorithms (see man ssh-keygen for more detail).

Update in the remote host 

```
ssh-copy-id -i ~/.ssh/your_key_pubblic.pub username@remote-host
```

> [!NOTE]
> - .ssh folder must be 754 for permissions authorized_keys and known_host (groupd and owner must be the same)
> - Your home directory ~, your ~/.ssh directory and the ~/.ssh/authorized_keys file on the remote machine must be writable only by you: rwx------ and rwxr-xr-x are fine, but rwxrwx--- is no good¹, even if you are the only user in your group (if you prefer numeric modes: 700 or 755, not 775).
> - If ~/.ssh or authorized_keys is a symbolic link, the canonical path (with symbolic links expanded) is checked.
> - Your ~/.ssh/authorized_keys file (on the remote machine) must be readable (at least 400), but you'll need it to be also writable (600) if you will add any more keys to it.
> - Your private key file (on the local machine) must be readable and writable only by you: rw-------, i.e. 600.
> - If SELinux is set to enforcing, you may need to run restorecon -R -v ~/.ssh (see e.g. Ubuntu bug 965663 and Debian bug report #658675; this is patched in CentOS 6).

# Agent Forwarding
If you need to forward you local ssh key to a remote server you can use ssh-agent and ssh-add.

Add your ssh private key to the ssh-agent:
```
$ ssh-add ~/.ssh/your_private_key
```

Start the ssh-agent in the background:
```
$ eval "$(ssh-agent -s)"
```

Connect to the remote server with the -A option to enable agent forwarding:
```
$ ssh -A username@remote-host
```

Alternatively, you can add the following lines to your local `~/.ssh/config` file to enable agent forwarding for a specific host:
```
Host remote-host
    ForwardAgent yes
```

Then you can simply connect to the remote server without the -A option:
```
$ ssh -A username@remote-host
```

This will allow you to use your local ssh key for authentication on the remote server without copying the key to the remote server.

> [!NOTE]
> Be cautious when using agent forwarding, as it can expose your local ssh keys to the remote server. Only use it with trusted servers.
