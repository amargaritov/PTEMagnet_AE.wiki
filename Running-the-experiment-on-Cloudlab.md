## These instructions explain how to run the PTEMagnet_AE pack on Cloudlab.

1. Create a Cloudlab experiment by instantiating the profile "ptemagnet-ae-w-short-dataset" (use the last version of the profile which is currently 2). Please name the experiment "ae-validation-1" (choose another number if this one is taken) and select the Wisconsin cluster at the Finalize step of experiment creation. Booting/preparing a machine for the experiment usually takes about 15 minutes.
 
2. Go to My Experiments -> ae-validation-1 and check the status of the machine. Once the machine is ready, extend the experiment. To extend the reservation, click on My Experiment -> ae-validation-1 -> "Experiment expires ..." -> "Extend" button at the bottom right corner. Ask for an extension of 3 days (just in case). You can provide the following reason: "This experiment runs the artifact evaluation for PTEMagnet paper conditionally accepted to ASPLOS'21. The estimated duration of an experiment is longer than 16 hours." The extension is expected to apply immediately. Then, you can login to the machine using the ssh command available on the List View tab.

3. Run 
```bash 
echo "cd /disk/local/PTEMagnet_AE/install/..; source source.sh" >> ~/.bashrc 
``` 
Re-login to the machine.

4. Setup passwordless login to the VM machine:
* Generate ssh key with 
```bash
ssh-keygen -t rsa
```
* Boot the virtual machine with the provided disk image. 
```bash
KERNEL=clean; sudo qemu-system-x86_64 -kernel $KERNEL_DIR/linux_$KERNEL/arch/x86/boot/bzImage -boot c -m 64G -hda $IMAGE_DIR/rootfs.img -append "root=/dev/sda rw" -device e1000,netdev=net0 -netdev user,id=net0,hostfwd=tcp::6666-:22 --enable-kvm -smp 20 -cpu host -nographic
```
* Wait for the machine to boot (login prompt should appear)
* Start a new shell on the host, upload the generated ssh key to a virtual machine: 
```bash 
ssh-copy-id -p 6666 user@localhost
```
Type the password `user`. 
* Test that you can passwordless login to the virtual machine. This command should not ask for a password.
```bash
ssh -p 6666 user@localhost
```
Exit from the virtual machine. 
* Shutdown the virtual machine
```bash 
ssh -p 6666 user@localhost 'sudo shutdown -h now'
```
5. Setup passwordless sudo on the host:
```bash
sudo bash -c "echo 'asplos_a ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers"
```
Re-login to the host machine.
Test that you can passwordlessly run sudo on the host. This command should not ask for a password.
```bash
sudo touch /test
```

6. Setup passwordless login to the host. 
* Copy the Cloudlab key to the host.
```bash
# on machine you ssh to Cloudlab from
scp -P 22 ~/.ssh/<YOUR_CLOUDLAB_KEY> <CLOUDLAB_USERNAME@CLOUDLAB_MACHINE>:~/.ssh/ 
# on the Cloudlab machine
chmod 400 ~/.ssh/<YOUR_COPIED_CLOUDLAB_KEY>
```
<YOUR_CLOUDLAB_KEY> is the actual ssh key but not the public key (it should not have the .pub extension) 

7. Prepare a screen for evaluation
```bash 
screen -L -Logfile ae_all_log -S ae_ptemagnet_all
```
* Enable the host's ssh key in the screen
```bash 
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/<YOUR_COPIED_CLOUDLAB_KEY>
```
* Test that you can now passwordlessly login to the host. This command should not ask for a password.
```bash
ssh $USER@localhost
```
Exit from the newly opened session to go back to the screen session. 

8. Disable THP by running 
```bash
/disk/local/PTEMagnet_AE/evaluation/disable_thp_no_drop.sh
```

9. Run the evaluation
```bash
cd $REPO_ROOT/evaluation
. launch_all_exps_short.sh
```
This command will start booting a virtual machine. It works correctly with the message " Ubuntu 16.04.6 LTS localhost.localdomain ttyS0" following the prompt to log in (e.g. message "localhost login:"). You DON'T need to login to the prompt. From this point, the script will continue to evaluate the benchmarks automatically.

10. Once the evaluation is finished, you can view the results with the following command
```bash
cd $REPO_ROOT/evaluation; . show_results.sh
```