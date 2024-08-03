# What is ssh?
SSH, or Secure Shell, is a network protocol used to securely access and manage network devices and servers over an unsecured network. It provides a secure channel over an unsecured network by using encryption for both authentication and data transmission.
See [here](https://www.cloudflare.com/learning/access-management/what-is-ssh/) for more details.

# How does it work?
SSH is "secure" because it incorporates encryption and [authentication](https://www.cloudflare.com/learning/access-management/what-is-authentication/) via a process called public key cryptography. [Public key cryptography](https://www.cloudflare.com/learning/ssl/how-does-public-key-encryption-work/) is a way to encrypt data, or sign data, with two different keys. One of the keys, the public key, is available for anyone to use. The other key, the private key, is kept secret by its owner. Because the two keys correspond to each other, establishing the key owner's identity requires possession of the private key that goes with the public key.

These "asymmetric" keys — so called because they have different values — also make it possible for the two sides of the connection to negotiate identical, shared [symmetric keys](https://www.cloudflare.com/learning/ssl/what-is-asymmetric-encryption/) for further encryption over the channel. Once this negotiation is complete, the two sides use the symmetric keys to encrypt the data they exchange.

# Setup a ssh key
## Linux/Mac
The package `ssh-keygen` is used to generate and manage ssh keys.

1. Open a terminal.

2. Execute the following ssh-keygen command to generate the SSH key pair. It generates and saves the Keys in the default $HOME/.ssh location. By default, the private key is named as `id_rsa`, and the public key is named as `id_rsa.pub`

    ```bash
    ssh-keygen
    ```

3. Save the key
    The ssh-keygen command will prompt for the following options.

    **Enter the file in which to save the key** (optional):

    Local path of the SSH private key to be saved. 
    If you don’t specify any location, it gets stored in the default SSH location. ie, `$HOME/.ssh`

    **Enter passphrase** (optional, not recommended): 

    A passphrase is used to protect the SSH private key. You can leave this empty. If you choose to add a passphrase, you will have to enter it again.

4. ssh key created
    You’ve successfully created an SSH key pair. You’ll find two files: `id_rsa` (private key) and `id_rsa.pub` (public key), usually in the `~/.ssh/` directory.

For further customization check this [tutorial](https://devopscube.com/generate-ssh-key-pair/) or any other ssh tutorial.

## Windows 10/11
On Windows 10/11 and Windows Server 2019/2022, the OpenSSH client is installed as an optional Windows feature using PowerShell:

`Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`

1. Open a standard (non-elevated) PowerShell session and generate a pair of ED25519 keys using the command:

    ```bash
    ssh-keygen -t ed25519
    ```

2. You will be prompted to provide a password to protect the private key. If you specify the password, you will have to enter it each time you use this key for SSH authentication (not recommended).

3. ssh-keygen will create the .ssh directory in the profile of a current Windows user (`%USERPROFILE%\.ssh`) and generate 2 files:
   - `id_ed25519` – private key (if you generated an RSA key, the file will be named `id_rsa` )
   - `id_ed25519.pub` – public key (a similar RSA key is called `id_rsa.pub`

Find additional information check [here](https://woshub.com/using-ssh-key-based-authentication-on-windows/).

# Connect to a server using ssh
You can use the ssh key pair (private and public) now to authenticate and connect to a server. 
To connect remotely to a server like the spz database server hosted in the SCC KIT network, it is recommended to establish a config file. 

```bash
cd `$HOME/.ssh`
```

```bash
touch config
```

```bash
nano config
```

Fill out the server configuration information

```bash
host your-host-name
	HostName address.to.server
	Port 00
	User user
```

(Ask the admins for the connection information to the spz server)

After successfully defining the server configuration you can connect to the server:

```bash
ssh your-host-name
```
At the first connection the fingerprint of the connection is not known. Confirm to add the connection to known hosts.
If the admins have added your key successfully to the authorized keys on the spz server, you should afterwards be able to connect.

You should see that you are now in the command prompt of the server and not on your local computer anymore:

```bash
# user @ spz-server in ~ [2:01:16]
```

## Windows
If you are using Windows, it is probably necessary to specify which ssh key you want to use for the connection.
Therefore, use the following extended command:

```bash
ssh -i "path/to/privateKey" your-host-name
```

You can also permanently define a specific key for a specific connection in the `config` file

```bash
host your-host-name
	IdentityFile /path/to/privateKey
```

Just add this line after the user line to preselect a specific private key with a server connection. 