* Step 1: ssh into the server (ssh gburdell3@login-ice.pace.gatech.edu)
* Step 2: cd ~/.ssh
* step 3: cat id_rsa
* step 4: cat id_rsa.pub
* step 5: open a new terminal and create files called id_rsa and id_rsa.pub with the contents from the server
* step 6: follow instructions to add an SCP endpoint (use the path of id_rsa for the private key and the path of id_rsa.pub for the public key)