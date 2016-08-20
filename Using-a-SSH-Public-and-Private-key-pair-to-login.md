```sh
# generate the public and private key pair
# save this as /home/username/.ssh/auv
ssh-keygen -t rsa

# now copy the public key into the file
# ~/.ssh/authorized_keys on the vehicle
# you need to have xclip
sudo apt-get xclip
cat ~/.ssh/auv.pub | xclip -selection clipboard

# now SSH into the vehicle using your password

ssh teamauv@192.168.10.12 # Updated 20th August, 2016
# Enter the password when prompted

# open the ~/.ssh/authorized_keys file in
# your favorite editor

$EDITOR ~/.ssh/authorized_keys

# paste the key at the end of that file, on a new line.

# exit and try SSH-ing again, this time there should be no password prompt.
```

**Note** that you need to have the right permissions for the `~/.ssh` directory.

References:

[1]: [Article on DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)  
[2]: [Page on Ubuntu Help](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)