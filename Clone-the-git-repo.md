# Clone the repo

To clone the repo on your Linux server, you would typically start in the home folder to check out the repo and work on the content.

```git
git clone https://github.com/your-username-ire/octoprint_lxc.git
```

The repository is quite big and will take a while to clone to completion. When completed change to the `octoprint_lxc` folder to prepare the archived image for importing into lxc.

```bash
user@lxc-server:~$ git clone https://github.com/your-username-ire/octoprint_lxc.git
Cloning into 'octoprint_lxc'...
remote: Enumerating objects: 115, done.
remote: Counting objects: 100% (50/50), done.
remote: Compressing objects: 100% (46/46), done.
Receiving objects:   6% (8/115), 159.21 MiB | 8.93 MiB/s

```
# Change into the repo archive folder

``` bash
your-username@lxc-server:~$ cd octoprint_lxc
your-username@lxc-server:~/octoprint_lxc$ ls
total 48
-rw-r--r-- 1 your-username your-username 35149 May 25 08:32 LICENSE
-rw-r--r-- 1 your-username your-username  3899 May 25 08:32 README.md
drwxr-xr-x 2 your-username your-username  4096 May 25 08:33 archive
-rwxr-xr-x 1 your-username your-username  3385 May 25 08:33 setup_container_usb_devices.sh
your-username@lxc-server:~/octoprint_lxc$ cd archive
your-username@lxc-server:~/octoprint_lxc/archive$ ls
total 1153320
-rwxr-xr-x 1 your-username your-username       81 May 25 08:32 archive_split.sh
-rwxr-xr-x 1 your-username your-username       71 May 25 08:32 archives_combine.sh
-rwxr-xr-x 1 your-username your-username       46 May 25 08:32 lxc_import_archive.sh
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.aa
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ab
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ac
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ad
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ae
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.af
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ag
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ah
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ai
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.aj
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ak
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.al
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.am
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.an
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:32 octoprint_split_1.8.7.tar.gz.ao
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.ap
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.aq
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.ar
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.as
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.at
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.au
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.av
-rw-r--r-- 1 your-username your-username 50000000 May 25 08:33 octoprint_split_1.8.7.tar.gz.aw
-rw-r--r-- 1 your-username your-username 30892897 May 25 08:33 octoprint_split_1.8.7.tar.gz.ax
your-username@lxc-server:~/octoprint_lxc/archive$
```
You should see 24 archive chunks that needs to be combined again. 

In the top of the listing is three included shall scripts to help with these tasks.

|File|Purpose|
|----|-------|
|archive_split.sh|Archive splitting script, not needed but included for info and reference|
|archives_combine.sh|To combine the archives for before running the next script, you can also pipe the commands, but we try to keep things clear and simple.|
|lxc_import_archive.sh|Importing the combined archive as a new Linux container called octo, you can rename it once imported with `lxc rename` comand.|
