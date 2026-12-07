# Baseline

Снято: 2026-12-03, до любых изменений системы.
Хост: worker1, AlmaLinux 10.2, свежая Minimal Install.
Как: ad-hoc команды Ansible из папки ansible/ (список ниже).



ansible worker1 -b -K -a 'cat /etc/almalinux-release' > ../docs/baseline/before/os.txt
ansible worker1 -b -K -a 'uname -r'                   > ../docs/baseline/before/kernel.txt
ansible worker1 -b -K -a 'getenforce'                 > ../docs/baseline/before/selinux.txt
ansible worker1 -b -K -a 'ss -tulpn'                  > ../docs/baseline/before/ports.txt
ansible worker1 -b -K -a 'systemctl list-unit-files --state=enabled' > ../docs/baseline/before/services.txt
ansible worker1 -b -K -a 'sshd -T'                    > ../docs/baseline/before/sshd.txt
ansible worker1 -b -K -a 'sysctl -a'                  > ../docs/baseline/before/sysctl.txt
ansible worker1 -b -K -a 'rpm -qa'                    > ../docs/baseline/before/packages.txt
ansible worker1 -b -K -m shell -a 'lsblk; df -h'      > ../docs/baseline/before/disk.txt
ansible worker1 -b -K -m shell -a 'firewall-cmd --state; firewall-cmd --list-all' > ../docs/baseline/before/firewalld.txt