> This page has been adapted from: https://github.com/qnblackcat/uYouPlus/wiki/Building

# Requirements
- A GitHub account
- A decrypted Instagram IPA (you must [get this yourself](https://archive.org/search?query=+Instagram+Decrypted+IPA))

# Steps
1. [Fork this repository](https://github.com/SoCuul/SCInsta/fork)
2. Upload your decrypted IPA file to a cloud storage service, and get a direct download link to the file. Make sure the file is set to viewable by anyone with the link. You can use [Litterbox](https://litterbox.catbox.moe/) (easiest), as well as [Dropbox](https://help.dropbox.com/share/force-download) and [Google Drive](https://sites.google.com/site/gdocs2direct/).
3. In your forked repository:
   - Go to the `Actions` tab
   - Select the `Build and Package SCInsta` workflow on the left sidebar
   - Click `Run workflow` in the blue highlighted box
   - Enter the direct download link for your decrypted IPA and click the green `Run workflow` button
   - After waiting several minutes for the building to finish, click on the workflow run once the icon shows a green check
   - Finally, download the SCInsta artifact from the page and unzip the file to get the build SCInsta IPA

<img width="1432" alt="GitHub Actions page" src="https://github.com/user-attachments/assets/e05f057c-4d00-4463-97ca-d98850792d7a">

# Troubleshooting

## Case 1
If the building fails, and you receive this error:

> Creating the IPA file...<br>
> [\*] extracting ipa..<br>
> [\!] not a zip/ipa file<br>
> [\*] deleting temporary directory..<br>
> Error: Process completed with exit code 1.<br>

it means that your download link is incorrect.

To know if you have a direct link, paste it into your browser and click enter. If the `.ipa` file starts downloading immediately, you have a direct link.\
Otherwise, please try one of the other file direct link methods listed [above](https://github.com/SoCuul/SCInsta/wiki/Building-IPA#steps).


## Case 2
If the building fails, and you receive this error:

> Cache not found for keys: iPhoneOS14.5.sdk, iPhoneOS14.5.sdk

it means the ipa file you provided is invalid.

Make sure the ipa file is not inside a zip file, and has `.ipa` at the end of the file name

Additionally, to check if you have a decrypted ipa file, unzip it and check if it contains a file named `iTunesMetadata.plist`\
If this file exists, you have an **encrypted** ipa file which will not work with SCInsta, and you will need to find a decrypted ipa to continue.

If your ipa file keeps resulting in this error, try another decrypted ipa from a different source.

# Install
After building SCInsta, you can install the tweaked IPA file like any other sideloaded iOS app. If you have not done this before, here are some suggestions to get started.

> [!CAUTION]
> In the past, it was recommended to use a paid apple developer account ($99/y) if possible to receive notifications.\
> However, this is **no longer recommended**, as [Apple is banning developer accounts](https://x.com/alfiecg_dev/status/2014339472402399512?s=20) who install apps matching the bundle id as an app store app (which is required to get notifications).
>
> If you use a unique bundle id (such as com.\<yourname\>.scinsta) instead, you will not receive notifications, but should not be affected by any banwaves by Apple. 

- [Sideloadly](https://sideloadly.io/#download) (Free)
- [AltStore](https://altstore.io/#Downloads) (Free)
- [Signulous](https://www.signulous.com/register) ($19.99/year, Receives notifications)
- [UDID Registrations](https://www.udidregistrations.com/buy) ($9.99/year, Receives notifications)

---

# Doesn't work?
Feel free to share your problem in the [discussions forum](https://github.com/SoCuul/SCInsta/discussions) to get help from the community