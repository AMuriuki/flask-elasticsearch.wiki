At the time of writing I am using an Ubuntu distro. To get Elastic search up and running I've opted to use Docker to run both Elasticsearch and Kibana (for data visualization & exploration). The general guide can be accessed [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/run-elasticsearch-locally.html). 

The steps I followed: 

1. Confirming general requirements to install Docker Desktop
> **CPU support for virtualization:**
```bash
# install `cpu-checker` package
$ sudo apt-get install cpu-checker

# run the `grep` command to check if CPU supports virtualization
$ egrep -c '(vmx|svm)' /proc/cpuinfo

16 #if output is > 0, then your cpu supports virtualization
```
> KVM virtualization support. 

See [KVM virtualization support instructions](https://docs.docker.com/desktop/install/linux-install/#kvm-virtualization-support) to check if the KVM kernel modules are enabled and how to provide access to the KVM device.
```bash
# run the `kvm-ok` command
$ kvm-ok

INFO: /dev/kvm exists
KVM acceleration can be used
```
> **Install QEMU** must be version 5.2 or newer. 

It's recommended to upgrade to the latest version.
```bash
# installation command
$ sudo apt install qemu-system-x86 

# check version
$ qemu-system-x86_64 -version

QEMU emulator version 6.2.0 (Debian 1:6.2+dfsg-2ubuntu6.7)
Copyright (c) 2003-2021 Fabrice Bellard and the QEMU Project developers
```
> systemd init system
```bash
# output the name of the process with PID 1, the first process started by the kernel during boot. 
$ ps -p 1 -o comm=
systemd

# or, check the version of systemd installed on the system
$ systemctl --version
systemd 249 (249.11-0ubuntu3.7)
+PAM +AUDIT +SELINUX +APPARMOR +IMA +SMACK +SECCOMP +GCRYPT +GNUTLS +OPENSSL +ACL +BLKID +CURL +ELFUTILS +FIDO2 +IDN2 -IDN +IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY -P11KIT -QRENCODE +BZIP2 +LZ4 +XZ +ZLIB +ZSTD -XKBCOMMON +UTMP +SYSVINIT default-hierarchy=unified
```
> At least 4 GB of RAM
```bash
# display the total amount of RAM as well as how much is used
$ free -h

# to view current memory usage
```
> Enable configuring ID mapping in user namespaces, see [File sharing](https://docs.docker.com/desktop/faqs/linuxfaqs/#how-do-i-enable-file-sharing).

2. [Installing Docker Desktop on Ubuntu](https://docs.docker.com/desktop/install/ubuntu/)

3. [Starting Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/run-elasticsearch-locally.html#_start_elasticsearch)