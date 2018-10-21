## Data passed in
The following data is what we pass in:

    paste_password: UTF-8 string
    paste_data: UTF-8 text

Note that ECMA script strings are UTF-16 encoded (this includes contents of form fields retrieved via the DOM on a otherwise UTF-8 web page) and need to be converted to UTF-8 first.

## Process data
If paste_password is an empty string:

    paste_passphrase = base64(random(32)) # 32 bytes

if a paste_password has been specified:

    paste_passphrase = base64(random(32)) + hex(sha256(paste_password))

Processing of the paste_data:

    paste_blob = base64(zlib.compress(paste_data))

The paste_blob is passed base64 encoded to the AES function.

Because of a bug [in the deflate algorithm used in PrivateBin](https://github.com/PrivateBin/PrivateBin/issues/188#issuecomment-281284360) you can't use a standard-conform deflate algorithm for that in the format version 1.

## Key generation for encryption (PBKDF2)

    kdf_salt = random(8) # 8 bytes
    kdf_iterations = 10000
    kdf_keysize = 256 # bits of resulting kdf_key

    kdf_key = PBKDF2_HMAC_SHA256(kdf_keysize, kdf_salt, paste_password)

# Encryption

    cipher_iv = random(16) # 128 bit
    cipher_tag_strength = 128
    cipher_associated_data = ""

    cipher_text = Cipher(AES(kdf_key), GCM(iv, cipher_associated_data), paste_blob)

    cipher_data = {"iv": cipher_iv,
                   "v": 1,
                   "iter": kdf_iterations,
                   "ks": kdf_keysize,
                   "ts": cipher_tag_strength,
                   "mode": cipher_mode,
                   "adata": cipher_associated_data,
                   "cipher": cipher_algo,
                   "salt": kdf_salt,
                   "ct": cipher_text}