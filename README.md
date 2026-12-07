you can run android on your iphone or ipad with another way
1. [husk](https://github.com/Leviidev/Husk)<br>
2. [andrium](https://github.com/imxieyi/Kernarium)<br>
3. [twoyi](https://twoyi.app/)<br>
4. [Alink+](https://alinkgram.com/apps/plus/)<br>


# LINEAGEOS or GSI ANDROID WITH UTM HV
## this project start from great work 0xCAFEBABE and jqssun to make android or any GSI android rom work with UTM
[![Watch the video](https://img.youtube.com/vi/0CWcrkZ6nPc/maxresdefault.jpg)](https://youtu.be/0CWcrkZ6nPc)
### [Watch this sample on YouTube 1](https://youtu.be/KPJBhrH_Fio?si=7_0i1Xp2NYSXSj1U)
### [Watch this sample on YouTube 2](https://youtu.be/0CWcrkZ6nPc)
### [Aluminium OS android 17](https://youtu.be/6zZaouHA3FU)

<br>

### ALUMINIUM OS 17

![alt text](https://github.com/cupecups/LineageOS-UTM-HV/blob/abcbd2d736fc42878dd45985d23c2d99fc15b787/img/aluminiumOS.jpg)

---
<br>

### RESTLESS OS/GRAPHENE OS

![alt text](https://github.com/cupecups/LineageOS-UTM-HV/blob/af5da397f470ab6bc0445ae610c0f57c6b5b4459/img/restlessOS.png)

---
<br>

### NOTHING OS

![alt text](https://github.com/cupecups/LineageOS-UTM-HV/blob/0e7fab19c7dacaa80c9fd7d0c84f07bd5255ac12/img/16nothing.png)

---
<br>

### LINEAGE OS

![alt text](https://github.com/cupecups/LineageOS-UTM-HV/blob/8dbe84fd0356184f8ca13d0261b7ac3b3f6578f1/img/LN23-2.png)

<br><br>


---

i just try to install this OS using UTM HV mode on iphone 14 pm 16.3.1 with hypervisor work on this ios version
# Devices that are able to run this:
- Any Apple silicon Mac
- Any Intel Mac
- iPhone 14 Pro/ 14 Pro Max running iOS 16.0-16.3.1
- Any M1 or M2 iPad running iPadOS 14.5-16.3.1
- ~~On IOS/iPadOS graphic accel (GPU SUPPORTED DEVICE GL PCI) not work because utm cant handle graphic memory leak~~ fixed UTM 4.7.x
<br>
Any other device will likely never be able to run it.
If you don't own one of these then please stop trying right here

---

# HOW TO?
![](https://github.com/cupecups/LineageOS-UTM-HV/blob/b4056d7a878f502a4e189d0d8a66aa682fb4c3a5/img/setup.gif)
![](https://github.com/cupecups/LineageOS-UTM-HV/blob/655e910cc706b994df101a96ac36815746fedad0/img/showcase.gif)
# build img file of lineageOS using this [GUIDE](https://wiki.lineageos.org/utm-vm-on-apple-silicon-mac) 
create vm with, at least 2GB RAM, 
1. first virtio disk = 13GB
2. second virtio disk = at least 2GB
3. enable UEFI boot
4. use AC97 sound card
5. use virtio pci gpu
6. insert the installer image as usb drive
7. boot it
8. perform android's factory reset
9. flash the android OTA zip
10. done
# download from [jqssun](https://github.com/jqssun/android-ci/releases/tag/lineage-22.2) release page
1. download the release zip
2. extract it and import into UTM
3. setup your ram, graphics mode and other you need
4. boot it
5. enjoy

---

# NOTES
Running android on it then would probably be rather funny

You're a bit limited on ram but most things should just work fine 

One issue we still have; which is why this isn't widespread yet;;
There's an issue with the graphics on mobile.
- Using software rendering works but the color space is shifted towards green/red
- Using ANGLE (OpenGL) rendering works but there's a memory leak and as a result the vm will crash within a minute each time 
- Using ANGLE (Metal) causes an issue with something in the renderer and just has no display output
- 3D accelerator/GPU supoorted cause utm crash, that's the known issues which we have no solution yet...

# UPDATE UTM 4.7.X
- ANGLE: Fixed a memory leak issue in the GLES backend (#7546) (thanks @cnnn)
- ANGLE: Fixed a memory leak issue in the Metal backend (#4958)

---

# EXTRA
- install [magisk](https://topjohnwu.github.io/Magisk/install.html)
- install [GAPSS](https://mindthegapps.com/)

---

# Special thanks 
[me-cafebabe](https://github.com/me-cafebabe)<br>
[UTM-Teams](https://getutm.app/)<br>
[LineageOS source](https://wiki.lineageos.org/utm-vm-on-apple-silicon-mac)<br>
[jqssun](https://github.com/jqssun)<br>

