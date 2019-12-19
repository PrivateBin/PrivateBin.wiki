This upgrade guide is intended for installations of ZeroBin version 0.19 Alpha and has been tested with the [latest commit of Sébastien SAUVAGE](https://github.com/sebsauvage/ZeroBin/commit/8cae64d6eab99fb0d31868df77846285c0958ed0) as of the time of this writing.

As was discovered in [#551](https://github.com/PrivateBin/PrivateBin/issues/551#issuecomment-567430364) the PrivateBin releases using the WebCrypto API instead of the SJCL library can't decrypt the 0.19 pastes anymore that used the AES-CCM mode. Therefore the latest PrivateBin release compatible with 0.19 pastes is [1.2.1](https://github.com/PrivateBin/PrivateBin/releases/tag/1.2.1).

## Preparations

1. As always when upgrading or otherwise changing your files manually, please create a backup of your installation before proceeding.

2. _Optional:_ If your service is popular and frequently used, it might be nice to announce the service interruption to your users, i.e. by adding a message into the note block of `tpl/page.html`. If you have the possibility you could disable the access to your site in your hosting configuration while you perform the actual upgrade.

3. Download the [latest stable release](https://github.com/PrivateBin/PrivateBin/releases/latest) of PrivateBin.

4. _Optional:_ If you don't have the URL of a current paste in your installation, you might want to create one before the upgrade to be able to test if it still works afterwards.

## Upgrade Process

5. Remove all files from your document root folder, except for the `data` directory. It contains the pastes, their discussions, the server salt (used to create valid deletion links) and the traffic limiter rules.

6. If you want to keep the current traffic limiter rules, rename "data/tra**f**ic_limiter.php" into "data/tra**ff**ic_limiter.php".

7. Upload the contents of the archive you downloaded in "Preparations" step 3. into your document root.

8. Copy the newly created file `cfg/conf.ini.sample` into `cfg/conf.ini` and edit it with a text editor:

  1. Change the setting `base64version` to "1.7". This is required so that all your existing pastes can still be decoded correctly by the base64-javascript-library.

  2. _Suggested:_ The already existing pastes will now fall back to the `defaultformatter` setting. Leave it on "plaintext", to keep these displayed in the same style as they were in 0.19 Alpha.

  3. _Optional:_ If you prefer to use the classic ZeroBin design instead of the new bootstrap-based one, change the setting `template` to "page" and uncomment the `syntaxhighlightingtheme` setting.

  4. _Optional:_ You might not want to enable all the new features by default. Review and change any other configuration options to your liking. Detailed descriptions of the options can be found in the [configuration guide](Configuration). Note that there is currently not yet a way to migrate a data folder based installation into a database one.

## Conclusion

9. _Optional:_ If you disabled the access to your website during the upgrade, you can reenable it again.

10. Test your service, i.e. with a previously created paste. Create a new paste, view it, delete one with the delete-link. Typical problems you might encounter are permission problems: Make sure your webservers user has the permission to write into both the `data` and `tmp` directories in the document root.

11. _Suggested:_ For added security you might consider to move any non necessary folders out of the document root. More details on this can be found in the [advanced installation guide](Installation#changing-the-path).
