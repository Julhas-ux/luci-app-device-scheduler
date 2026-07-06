# Device Scheduler Installation Guide

## দ্রুত শুরু

### Step 1: Repository ক্লোন করুন
```bash
cd /tmp
git clone https://github.com/Julhas-ux/luci-app-device-scheduler.git
cd luci-app-device-scheduler
```

### Step 2: বিল্ড এবং ইনস্টল করুন

আপনার OpenWrt SDK দিয়ে:
```bash
cd /path/to/openwrt/sdk
./scripts/feeds update luci
./scripts/feeds install -a -p luci
cp -r /tmp/luci-app-device-scheduler feeds/luci/applications/
make V=s menuconfig
# LuCI → Applications → luci-app-device-scheduler চেক করুন
make V=s package/luci-app-device-scheduler/compile
```

### Step 3: Package স্থানান্তর করুন

বিল্ট IPK ফাইল আপনার router-এ স্থানান্তর করুন:
```bash
scp bin/packages/*/luci-app-device-scheduler*.ipk root@192.168.1.1:/tmp/
```

### Step 4: Router-এ ইনস্টল করুন

Router SSH-তে:
```bash
ssh root@192.168.1.1
cd /tmp
opkg install luci-app-device-scheduler*.ipk
/etc/init.d/device_scheduler enable
/etc/init.d/device_scheduler start
```

## ম্যানুয়াল ইনস্টলেশন

যদি আপনার SDK না থাকে:

### Step 1: ফাইল কপি করুন

```bash
# Controller এবং View ফাইল
scp -r luasrc/* root@192.168.1.1:/www/luci-static/resources/

# Config ফাইল
scp root/etc/config/device_scheduler root@192.168.1.1:/etc/config/

# Script ফাইল
scp root/usr/bin/device-scheduler.sh root@192.168.1.1:/usr/bin/
scp root/etc/init.d/device_scheduler root@192.168.1.1:/etc/init.d/

# Permissions
ssh root@192.168.1.1 chmod +x /usr/bin/device-scheduler.sh
ssh root@192.168.1.1 chmod +x /etc/init.d/device_scheduler
```

### Step 2: সেবা সক্ষম এবং চালু করুন

```bash
ssh root@192.168.1.1
/etc/init.d/device_scheduler enable
/etc/init.d/device_scheduler start
```

### Step 3: LuCI মেনু রিফ্রেশ করুন

```bash
/etc/init.d/uhttpd restart
```

## যাচাইকরণ

ইনস্টলেশন সফল হয়েছে কিনা চেক করুন:

```bash
# SSH root@192.168.1.1
ps aux | grep device-scheduler    # প্রক্রিয়া চলছে কিনা?
ls -l /usr/bin/device-scheduler.sh # ফাইল বিদ্যমান?
cat /var/log/device_scheduler.log   # লগ আছে?
```

## Web UI এ অ্যাক্সেস করুন

1. Browser খুলুন: `http://192.168.1.1/admin`
2. **Services** → **Device Scheduler** খুঁজুন
3. **Devices** ট্যাবে নতুন ডিভাইস যোগ করুন

## সমস্যা সমাধান

### LuCI মেনুতে Device Scheduler দেখা যাচ্ছে না?

```bash
# LuCI ক্যাশ পরিষ্কার করুন
ssh root@192.168.1.1 rm -rf /tmp/luci-*
ssh root@192.168.1.1 /etc/init.d/uhttpd restart
```

### ডিভাইস ব্লক হচ্ছে না?

```bash
# স্ক্রিপ্ট চলছে কিনা চেক করুন
ssh root@192.168.1.1 ps aux | grep device-scheduler

# সেবা পুনরায় চালু করুন
ssh root@192.168.1.1 /etc/init.d/device_scheduler restart

# লগ দেখুন
ssh root@192.168.1.1 tail -50 /var/log/device_scheduler.log
```

### Firewall নিয়ম প্রয়োগ হচ্ছে না?

```bash
# iptables নিয়ম চেক করুন
ssh root@192.168.1.1 iptables -t mangle -L FORWARD
ssh root@192.168.1.1 iptables -t nat -L PREROUTING
```

## আনইনস্টল করুন

```bash
ssh root@192.168.1.1
opkg remove luci-app-device-scheduler
rm -f /etc/config/device_scheduler
rm -f /var/log/device_scheduler.log
```

## সাপোর্ট

সমস্যা হলে GitHub Issues এ রিপোর্ট করুন:
https://github.com/Julhas-ux/luci-app-device-scheduler/issues
