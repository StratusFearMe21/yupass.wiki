# How to setup YuPass

In this Wiki, I show you various ways to set up YuPass. If you have a single YubiKey and you don't care about losing everything if you lose it, then setup is very easy.

1. Register the second slot of your YubiKey to use HMAC-SHA1
```bash
ykpersonalize -v -2 -ochal-resp -ochal-hmac -ohmac-lt64 -oserial-api-visible -ochal-btn-trig
```

2. Install YuPass
```bash
sudo make install
```

3. Create a GPG key
```bash
gpg --gen-key
```

4. Run YuPass init
```bash
yupass init <GPG Key>
```

This is the easiest way to set up, but not the safest or the most secure, so from here I'll show you the best way to setup for each situation you might find yourself in.