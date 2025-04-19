
## Security key manufacturers

The follow list has key compatibles with OpenPGP:

- [token2](https://www.token2.eu)
- [yubico](https://www.yubico.com)

## Import certificates from files

```bash
gpg --import myprivatekeys.asc
gpg --import mypubkeys.asc
gpg --list-secret-keys
gpg --list-keys
gpg --import-ownertrust otrust.txt
```

## Import certificates from card

```bash
gpg --card-edit
fetch
quit
```

## Paper storage and recovery

### Exporting the key

Export your private, let’s base64 encode the keyring and split it into smaller bytes because of QR code storage limitations. Then, we’ll use qrencode2 to create QR code pictures. Finally, concatenate the pictures into a single photo for printing purposes:

```bash
gpg --export-secret-key nicola@strappazzon.me | base64 > pk.base64
split -d -C 2500 pk.base64
qrencode -r x00 -o x00.png
qrencode -r x01 -o x01.png
qrencode -r x02 -o x02.png
qrencode -r x03 -o x03.png
qrencode -r x04 -o x04.png
convert *.png pk.pdf
```

Then, print this on paper.
