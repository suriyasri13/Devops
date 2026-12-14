# Linux Administration Learnings

Each topic has three parts: the commands I learned, two company scenario questions, and the answers using those commands.

---

## Topic 1: User Management

### Commands

```bash
sudo useradd -m -s /bin/bash name    # create a user with a home folder
sudo adduser name                    # create a user (asks questions)
sudo passwd name                     # set a password
id name                              # show user ID and groups
sudo groupadd groupname              # create a group
sudo usermod -aG groupname name      # add a user to a group
sudo usermod -L name                 # lock an account
sudo usermod -U name                 # unlock an account
sudo userdel -r name                 # delete a user and their home folder
who                                  # who is logged in now
last                                 # login history
```

### Question 1

A new intern, Priya, joins the company. Create her account with a home folder and bash shell, set her password, and add her to the `interns` group.

### Answer 1

```bash
sudo useradd -m -s /bin/bash priya
sudo passwd priya
sudo groupadd interns
sudo usermod -aG interns priya
id priya
```

### Question 2

An intern, Ravi, has finished his contract. Check who is logged in and when Ravi last logged in, lock his account, then remove him completely.

### Answer 2

```bash
who
last | grep ravi
sudo usermod -L ravi
sudo userdel -r ravi
```

---

## Topic 2: Package Management

### Commands

```bash
sudo apt update                      # refresh the package list
sudo apt upgrade                     # upgrade installed packages
sudo apt install htop                # install a package
apt search htop                      # search for a package
apt show htop                        # show package details
apt list --installed | grep htop     # check if a package is installed
sudo dpkg -i tool.deb                # install a .deb file
sudo apt -f install                  # fix missing dependencies
sudo apt remove htop                 # remove a package, keep settings
sudo apt purge htop                  # remove a package and its settings
sudo apt autoremove                  # remove unused dependencies
```

### Question 1

The new company laptops need the monitoring tool `htop`. Refresh the package list, check the details of `htop`, install it, and confirm it is installed.

### Answer 1

```bash
sudo apt update
apt show htop
sudo apt install htop
apt list --installed | grep htop
```

### Question 2

A vendor sent a tool as `tool.deb`, but the installation fails because of missing dependencies. Install the file and fix the dependencies. Then remove `htop` along with its settings and clean up anything left over.

### Answer 2

```bash
sudo dpkg -i tool.deb
sudo apt -f install
sudo apt purge htop
sudo apt autoremove
```

---

## Topic 3: File Management

### Commands

```bash
pwd                                  # show the current folder
ls -lah                              # list files with details and hidden files
cd /var/log                          # move into a folder
mkdir -p folder/subfolder            # create folders, including parent folders
touch file.txt                       # create an empty file
cp -r folder backup                  # copy a folder and its contents
mv old.txt new.txt                   # move or rename a file
rm -ri folder                        # delete, asking before each item
cat file.txt                         # print a whole file
less file.txt                        # scroll through a file (press q to quit)
head -n 20 file.txt                  # show the first 20 lines
tail -f file.txt                     # follow new lines as they are added
find ~ -name "*.log" 2>/dev/null     # find files by name
grep -ri "text" folder/              # search for text inside files
chmod 755 script.sh                  # set permissions using numbers
chmod u+x script.sh                  # allow the owner to run a file
sudo chown -R user:group folder/     # change owner and group
ln -s folder ~/shortcut              # create a shortcut
```

### Question 1

The company is starting a web project called `webapp`. Create the project folder with a `logs` subfolder and a `deploy.sh` script. Make the script runnable by its owner, give the `team` group ownership of the project, and create a shortcut to it in your home folder.

### Answer 1

```bash
pwd
mkdir -p ~/projects/webapp/logs
touch ~/projects/webapp/deploy.sh
chmod u+x ~/projects/webapp/deploy.sh
sudo chown -R ravi:team ~/projects/webapp
ln -s ~/projects/webapp ~/webapp
ls -lah ~/projects/webapp
```

### Question 2

The app is failing, and the logs show an error. Look at the start of the log, follow it live while testing, and search all projects for the word "failed". Make a backup of the project before changing anything, rename the old log, then delete the backup, confirming each deletion.

### Answer 2

```bash
head -n 20 ~/projects/webapp/logs/app.log
tail -f ~/projects/webapp/logs/app.log
grep -ri "failed" ~/projects/
find ~ -name "*.log" 2>/dev/null
cp -r ~/projects/webapp ~/projects/webapp_backup
mv ~/projects/webapp/logs/app.log ~/projects/webapp/logs/app_old.log
rm -ri ~/projects/webapp_backup
```

---

## Topic 4: Disk Management

### Commands

```bash
lsblk                                # show disks and partitions
sudo fdisk -l                        # show detailed disk information
df -h                                # show free space on mounted disks
du -sh /var/log                      # show the size of a folder
sudo fdisk /dev/sdb                  # partition a disk
sudo mkfs.ext4 /dev/sdb1             # format a partition
sudo mkdir -p /mnt/data              # create a mount point
sudo mount /dev/sdb1 /mnt/data       # attach a partition to a folder
sudo umount /mnt/data                # detach a partition
sudo blkid /dev/sdb1                 # show a partition's UUID
sudo mount -a                        # test the settings in /etc/fstab
```

### Question 1

The production server is almost out of disk space. Check the disks and partitions, see how much space is free, and find out whether `/var/log` or `/home` is using the most space.

### Answer 1

```bash
lsblk
sudo fdisk -l
df -h
du -sh /var/log
du -sh /home
```

### Question 2

A new disk, `/dev/sdb`, has been installed for application data. Partition and format it, mount it at `/mnt/data`, and make the mount permanent. Then test the setup and confirm the space is available.

### Answer 2

```bash
sudo fdisk /dev/sdb
sudo mkfs.ext4 /dev/sdb1
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
sudo blkid /dev/sdb1
```

Add this line to `/etc/fstab` in a text editor, using the UUID from the `blkid` output:

```
UUID=<your-uuid>  /mnt/data  ext4  defaults  0  2
```

```bash
sudo mount -a
sudo umount /mnt/data
sudo mount -a
df -h /mnt/data
```
