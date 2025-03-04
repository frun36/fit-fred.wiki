# CentOS 7 configuration

Since the system is deprecated, special steps are required to configure it properly. The issue lies in the repository links, which are outdated and must be updated after installation.

### FRED Requirements

- CentOS 7
- devtoolset-7
- cmake3
- libaio

---
## Configuration via kickstart file
You can find the Kickstart file [here](https://github.com/wpierozak/centos-7-ks-cfg/tree/main), which updates repository metadata and installs dependencies along with Git. In order to use it, add to installation options following part
```
inst.ks=https://raw.githubusercontent.com/wpierozak/centos-7-ks-cfg/refs/heads/main/ks.cfg
```

---
## Updating Basic Repositories

Below is the updated version of `CentOS-Base.repo`. You should update it immediately after system installation.

```
[base]
name=CentOS-$releasever - Base
baseurl=https://vault.centos.org/7.9.2009/os/$basearch
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[updates]
name=CentOS-$releasever - Updates
baseurl=https://vault.centos.org/7.9.2009/updates/$basearch
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[extras]
name=CentOS-$releasever - Extras
baseurl=https://vault.centos.org/7.9.2009/extras/$basearch
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[centosplus]
name=CentOS-$releasever - Plus
baseurl=https://vault.centos.org/7.9.2009/centosplus/$basearch
gpgcheck=1
enabled=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
```

You can manually update the `baseurl` section or use the following commands:

```
sed -i s/mirror.centos.org/vault.centos.org/g /etc/yum.repos.d/CentOS-*.repo
sed -i s/^#.*baseurl=http/baseurl=http/g /etc/yum.repos.d/CentOS-*.repo
sed -i s/^mirrorlist=http/#mirrorlist=http/g /etc/yum.repos.d/CentOS-*.repo
```

After updating the repositories, clear the `yum` cache:

```
yum clean all && yum makecache
yum update -y
```

---
## Installing Libraries and GCC 7 Toolset

The `centos-release-scl` and `epel-release` repositories contain the necessary dependencies. You can add them using the `yum install` command, but you must also apply the three `sed` commands mentioned in the previous section, as their repository links need to be fixed as well.

```
yum install -y centos-release-scl

sed -i s/mirror.centos.org/vault.centos.org/g /etc/yum.repos.d/CentOS-*.repo
sed -i s/^#.*baseurl=http/baseurl=http/g /etc/yum.repos.d/CentOS-*.repo
sed -i s/^mirrorlist=http/#mirrorlist=http/g /etc/yum.repos.d/CentOS-*.repo

yum install -y epel-release
sed -i s/mirror.centos.org/vault.centos.org/g /etc/yum.repos.d/CentOS-*.repo
sed -i s/^#.*baseurl=http/baseurl=http/g /etc/yum.repos.d/CentOS-*.repo
sed -i s/^mirrorlist=http/#mirrorlist=http/g /etc/yum.repos.d/CentOS-*.repo

yum update -y
yum install -y devtoolset-7 cmake3 libaio
```

This version is grammatically correct, clearer, and more structured for easy reading. Let me know if you need further refinements! 🚀