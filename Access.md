# Remote access: VPN + server login

## Credentials

You will receive credentials for both the VPN and the serve via email.
You can change the VPN password later if desired.
To change the server password, run `passwd` after logging in via SSH.

### Part 1 — Connect to the VPN

1) Install the provided VPN client ([download the OpenVPN client](https://openvpn.net/client/)). After installation, an icon appears in the system tray (bottom-right).

2) Choose the right configuration based on your current network (you will receive the configuration via emails):

- Outside the Politecnico network: use the “outside” configuration.
- Inside the Politecnico network: use the “inside” configuration.

3) Import the configuration:
- In the VPN client, right-click → Import File and select the configuration you need.

Once imported, you should see a screen like this:

![VPN client](.images/vpn_cfg.png)

Open the inside/outside submenu and click “Connect”.

### Part 2 — Log into the server

After the VPN connects, access the “cattivo” server using:

- SSH (terminal), or
- X2Go (if you need a graphical desktop).

SSH example (replace with your username and host as provided by the lab):

```bash
ssh <username>@<server-hostname-or-ip>
```

Your VPN and server credentials are the same (username and password).

To change your server password after you log in:

```bash
passwd
```

## X2Go Login Errors 
In case you encounter in X2GO logins errors, and you are able to connect to the remote machine via SSH.
You must clean your X2GO related folder:
```bash
rm -rf ~/.x2go
rm -rf /tmp/.x2go-${USER}
```

It is also advised that you kill all your processes.