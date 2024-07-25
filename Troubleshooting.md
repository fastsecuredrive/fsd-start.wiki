## Troubleshooting

### General troubleshooting on the SSH server

#### 1. **Verify SSH Service Status**

Ensure that the SSH service is running on the server.

```sh
sudo systemctl status ssh
```

- If the service is not running, start it:
  
  ```sh
  sudo systemctl start ssh
  ```

- Enable it to start on boot:

  ```sh
  sudo systemctl enable ssh
  ```

#### 2. **Check SSH Configuration File**

Verify the SSH server configuration in `/etc/ssh/sshd_config`.

```sh
sudo nano /etc/ssh/sshd_config
```

- Ensure the following lines are correctly set:

  ```plaintext
  PasswordAuthentication yes
  PermitRootLogin yes/no (depending on your policy)
  ```

- Save changes and exit the editor.

#### 3. **Restart SSH Service**

After making changes to the configuration file, restart the SSH service to apply them.

```sh
sudo systemctl restart ssh
```

#### 4. **Check Firewall Settings**

Ensure that the firewall allows SSH traffic (typically on port 22).

- On a system using `ufw`:

  ```sh
  sudo ufw allow ssh
  ```

- On a system using `iptables`:

  ```sh
  sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
  ```

#### 5. **Check SSH Port**

Verify that SSH is listening on the correct port. The default is 22, but it can be changed in the configuration file (`sshd_config`).

```sh
sudo netstat -tuln | grep 22
```

If SSH is configured to use a different port, ensure it is specified correctly:

```sh
sudo nano /etc/ssh/sshd_config
# Change Port 22 to your desired port if different
```

#### 6. **Check Server Logs**

Review the SSH server logs for any error messages or clues.

```sh
sudo tail -f /var/log/auth.log
```

Look for any entries that indicate why the login attempts are failing.

#### 7. **Ensure Correct User Credentials**

Make sure you are using the correct username and password. 

- Reset the password if necessary:

  ```sh
  sudo passwd username
  ```

#### 8. **SELinux or AppArmor**

If SELinux or AppArmor is enabled, ensure they are not blocking SSH.

- For SELinux:

  ```sh
  sudo getenforce
  # If it's enforcing, you might need to adjust the policies or disable it temporarily
  sudo setenforce 0
  ```

- For AppArmor:

  ```sh
  sudo aa-status
  # Ensure SSH is not restricted by AppArmor
  ```

#### 9. **Check for Duplicate SSH Daemon**

Ensure there isn't a duplicate SSH daemon running.

```sh
ps aux | grep sshd
```

If you find multiple instances, stop and restart the SSH service:

```sh
sudo systemctl restart ssh
```

#### 10. **Network Issues**

Ensure there are no network issues preventing the connection.

- Test connectivity to the SSH port from the client machine:

  ```sh
  telnet server_ip 22
  ```

- If telnet fails, check for network issues or intermediary firewalls.

#### 11. **Permission Issues**

Ensure the `.ssh` directory and its contents in the user's home directory have correct permissions.

```sh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```





### The Host cannot be reached (OS Error 11001)
comming soon