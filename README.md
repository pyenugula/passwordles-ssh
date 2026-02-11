# passwordles-ssh
This will explain you how to ssh from one server to other with out password

Steps to ssh from one server to other <img width="1536" height="1024" alt="Passwordless-ssh" src="https://github.com/user-attachments/assets/e570a9af-f558-43f4-812c-888dbd9c51ab" />


Example:
1. Generate an SSH Key Pair (if you don’t already have one):
If you don’t have an SSH key pair, generate it using:
ssh-keygen -t rsa -b 2048
By default, this creates the private key (id_rsa) and the public key (id_rsa.pub) in the ~/.ssh/ directory.

2. Copy the Public Key to the Remote Server:
Use the ssh-copy-id command to add the public key to the remote server:
ssh-copy-id user@192.168.1.20
Replace user with the username and 192.168.1.20 with the IP address of your remote server.

3. Passwordless SSH:
After running the command, you will be able to SSH into the remote server without needing a password:
ssh user@192.168.1.20

Benefits of ssh-copy-id:
Convenient: It automates the process of copying and setting up your public key on the remote server.
Secure: Passwordless login is more secure because it uses SSH keys for authentication instead of passwords, which are vulnerable to brute-force attacks.
No Need for Manual Configuration: Without ssh-copy-id, you would need to manually copy your public key to the authorized_keys file and set proper permissions. This command simplifies it all.

Important Notes:
You must already have SSH access to the remote server (via password or an existing SSH key).
If you have multiple SSH keys or use a custom key, specify the key with the -i option, like this:
ssh-copy-id -i ~/.ssh/my_custom_key.pub username@remote_host

The ssh-copy-id command is a utility used to install your public key to a remote server's authorized_keys file. This facilitates passwordless SSH login. When you run this command, it automates the process of copying your public SSH key to the remote server's authorized keys, which enables you to authenticate using SSH key pairs rather than passwords.

What Does ssh-copy-id Do?
When you run the ssh-copy-id command, it does the following:
Locates Your Public Key:
The command looks for your public SSH key (usually located at ~/.ssh/id_rsa.pub or another key pair file).
Logs into the Remote Server:
It uses the private key (~/.ssh/id_rsa by default) to authenticate with the remote server (via password or existing SSH key authentication).
Copies the Public Key to the Remote Server:
It appends your public key (id_rsa.pub) to the ~/.ssh/authorized_keys file of the remote user (usually ~/.ssh/authorized_keys for the remote user's home directory).
If the authorized_keys file doesn’t exist on the remote server, it will create it.

Sets Permissions:
It ensures that the ~/.ssh directory and authorized_keys file on the remote server have the correct permissions (i.e., 700 for the .ssh directory and 600 for the authorized_keys file).
Passwordless Authentication:
After the public key is added to the remote server's authorized_keys, the passwordless authentication is enabled.
Now, you can SSH into the remote server without entering a password, as the server will authenticate you using your private key.

How to Use ssh-copy-id:
Here’s a typical example of how to use the ssh-copy-id command:

ssh-copy-id username@remote_host

Explanation:
username: The username on the remote server you want to copy your public key to (e.g., root, ubuntu, etc.).
remote_host: The IP address or domain name of the remote server (e.g., 192.168.1.20 or example.com).
