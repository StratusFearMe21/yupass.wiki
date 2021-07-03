# Best way to set up YuPass

This is the best way to set up YuPass, but it may be a little out there for a lot of people. If you use this method, you will be able to use multiple outs to keep your passwords safe. So that if you lose one of your YubiKeys, you can create and format a new YubiKey easily. (This method requires two YubiKeys)

## Generate a GPG key

1. First we want to generate a GPG key
```bash
gpg --expert --full-generate-key
```
2. Now we want to choose which type of key we want. I recommend choosing number 11 on the list
```
(11) ECC (set your own capabilities)
```
3. Make sure that the allowed actions are `Sign Certify` then type q
4. When prompted for which curve to choose, I recommend choosing `Curve 25519`
5. I recommend that you choose for the key to never expire when prompted
6. Fill in the information that GPG asks of you
7. Now we have GPG key, take notice of the fingerprint that GPG has given us
```
public and secret key created and signed.

pub   ed25519 2021-06-30 [SC]
      4C96764DF7144DC98E9361F3BE4F05434888A05C
uid                      Isaac Mills (Test Key) <bruh@bruh.com>
```
In this case **4C96764DF7144DC98E9361F3BE4F05434888A05C** is our fingerprint.

Our key can't encrypt anything yet, so we have to add that functionality to it. First we run this command
```bash
gpg --expert --edit-key 4C96764DF7144DC98E9361F3BE4F05434888A05C
```
8. Now, in the GPG command prompt, type the commands in this order
```
addkey
12
1
0
y
y
addkey
11
s
a
q
1
0
y
y
```
If you've done everything correctly, your key should look like this
```
sec  ed25519/BE4F05434888A05C
     created: 2021-06-30  expires: never       usage: SC
     trust: ultimate      validity: ultimate
ssb  cv25519/36F7D98EE727357A
     created: 2021-06-30  expires: never       usage: E
ssb  ed25519/44439E3117572BB3
     created: 2021-06-30  expires: never       usage: A
[ultimate] (1). Isaac Mills (Test Key) <bruh@bruh.com>
```
9. Quit out of GPG by typing q and then saving your changes

## Activate your YubiKey's HMAC-SHA1 capabilities

Here we will activate and configure our YubiKeys' HMAC-SHA1 capabilites by using ykpersonalize to copy the same HMAC-SHA1 key to two different YubiKeys

1. Install and run the [Yubikey Personalization Tool](https://support.yubico.com/hc/en-us/articles/360016649039-Installing-Yubico-Software-on-Linux)
2. Click the `Challenge-Response Mode` button.
3. Click the `HMAC-SHA1` button
4. Make sure that the configuration is as follows

- `Configuration Slot 2` is selected
- `Require user input (button press)` is checked
- `Variable input` is selected

5. Click the `Generate` button next to the `Secret Key (20 bytes hex)` field
6. Copy and paste the key generated in the text box to a notepad program of some kind, but don't save it yet, we'll put it somewhere safe later.
7. With your YubiKey plugged in, click the `Write Configuration` button.
8. Unplug your first YubiKey, plug in the second YubiKey, and click the `Write Configuration` button again.

## Encrypted FS

Now we will create an encrypted filesystem that we can use to store backups of our GPG key and the HMAC token we have ready in our notepad.

1. Install [ykfde](https://github.com/agherzan/yubikey-full-disk-encryption#from-github-using-make)
2. Create a file using dd with a size of 200 megabytes called VHD.img
```bash
sudo dd if=/dev/zero of=VHD.img bs=1M count=200
```
3. Format the new file with ykfde encryption
```bash
sudo ykfde-format VHD.img
```
4. Open the new encrypted file and create it's file system
```bash
sudo ykfde-open -d VHD.img -n cryptVHD
sudo mkfs.ext4 /dev/mapper/cryptVHD
```
5. Mount the new encrypted filesystem
```bash
sudo mount /dev/mapper/cryptVHD /mnt
```
6. Now save the HMAC-SHA1 key from your notepad to the `/mnt` directory
7. Export your GPG key to the `/mnt` directory
```bash
gpg --armor --export 4C96764DF7144DC98E9361F3BE4F05434888A05C > /mnt/public.asc
gpg --armor --export-secret-key 4C96764DF7144DC98E9361F3BE4F05434888A05C > /mnt/private.asc
```

## Move your GPG key to your YubiKey

Now we will move our GPG keys onto our Yubikeys.

1. Begin editing your GPG key
```bash
gpg --expert --edit-key 4C96764DF7144DC98E9361F3BE4F05434888A05C
```
2. Run these commands in the command prompt in this order (The default pin is `123456` and the default admin pin is `12345678`, we will change these later)
```bash
keytocard
1
key 1
keytocard
2
key 1
key 2
keytocard
3
q
```
3. Now we should probably change the PINs on our key to be a little bit more secure. So to do that, first we run this command
```bash
gpg --expert --edit-card
```
4. Now run these commands in this order
```bash
admin
passwd
1
3
q
q
```
5. Unplug your first YubiKey and re-import your secret and public keys into your computer
```bash
gpg --import /mnt/private.asc
```
6. Plug in your second YubiKey and repeat steps 1-4 of this section
7. At this point we can unmount our encrypted file
```bash
sudo umount -R /mnt
sudo cryptsetup close cryptVHD
```

## Actually initialize the password database

Now we can actually create our password database.

1. Install yupass (use `make install` not `sudo make install`)
```bash
git clone https://github.com/StratusFearMe21/yupass.git
cd yupass/
make install
```

2. Run the init command
```bash
yupass init 4C96764DF7144DC98E9361F3BE4F05434888A05C
```