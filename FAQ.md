<img src=http://centerkey.com/paradise/graphics/paradise-logo.svg align=right width=200>

# Paradise PHP Photo Gallery
_Frequently Asked Questions_

1. [How do I get to the Administrator Console?](#1-how-do-i-get-to-the-administrator-console)
2. [What kind of images should I upload?](#2-what-kind-of-images-should-i-upload)
3. [How do I convert and edit my images?](#3-how-do-i-convert-and-edit-my-images)
4. [Can images be rearranged or deleted?](#4-can-images-be-rearranged-or-deleted)
5. [Does each image have its own URL?](#5-does-each-image-have-its-own-url)
6. [Is my password send over the internet in clear text?](#6-is-my-password-send-over-the-internet-in-clear-text)
7. [How do I reset my password?](#7-how-do-i-reset-my-password)
8. [What does check permissions mean?](#8-what-does-check-permissions-mean)
9. [What if my question is not on this FAQ list?](#9-what-if-my-question-is-not-on-this-faq-list)

---
<img src=http://centerkey.com/paradise/graphics/faq-console-nav.png align=right width=250>

### 1) How do I get to the Administrator Console?
**Click.**

From the *Gallery* page, place your pointer over the very far right end of the gray menu bar.  Click the tachometer icon to navigate to the *Administrator Console*.
<br><br clear=both>

---
### 2) What kind of images should I upload?
**High resolution.**

For best results, upload **.jpg images** that are **at least 1,200 pixels** wide or tall.  However, the file size of each image must not exceed 2 MB.  Crop off any borders or frames as **Paradise** automatically adds its own borders.

---
<img src=http://centerkey.com/paradise/graphics/faq-export-to-jpg.png align=right width=300>

### 3) How do I convert and edit my images?
**Varies depending on your computer.**

If you are on a Mac, you can use the built-in application called **Preview**.  All Macs come with **Preview**, and it can [crop images](https://youtu.be/hINSDj8-sPU), convert them to .jpg format, and adjust compression.  Just double-click an image to open it in **Preview**.

To convert multiple RAW images into .jpg files, open and select the images in **Preview** and then choose:<br>
_File_ &rarr; _Export Selected Images..._ &rarr; _Options_ &rarr; _Format: JPEG_
<br><br clear=both>

---
<img src=http://centerkey.com/paradise/graphics/faq-action-icons.png align=right width=440>

### 4) Can images be rearranged or deleted?
**Yes.**

In the *Administrator Console* the *Image Portfolio* section lists all the photos in your gallery.  Click the **up** and **down** arrows to change the order of a photo, and click the **X** button to delete a photo.
<br><br clear=both>

---
<img src=http://centerkey.com/paradise/graphics/faq-image-link.png align=right width=200>

### 5) Does each image have its own URL?
**Yes.**

From the *Gallery* page, place your pointer over the image caption to reveal the **link** icon, which takes you to the web page showcasing that specific image.

It is a good idea to have captions and descriptions for each image so that search engines have text to index with the image.  For example, see the first search result for:<br>
https://www.google.com/search?q=christopher+pilafian+color+grid
<br><br clear=both>

---
### 6) Is my password send over the internet in clear text?
**No.**

The sign in page for the Administrator Console performs a one-way encryption* of your password *before* submitting it to the server.  The server *never* sees your actual password.  It only sees a generated code like:<br>
<code>23e00b8641642a15657881ba1b1f8b8914a30ede651a57ac4589a4474ffae8fd</code>

Your images are public, but your password remains a secret.

**Salted SHA-256 cryptographic hash*
<br><br clear=both>

---
### 7) How do I reset my password?
The reset password feature is not ready yet ([issue #20](https://github.com/center-key/paradise/issues/20)).  So, if you forget your password, FTP into your server and delete the `accounts-db.json` file (note: this will remove all user accounts).  **Paradise** will automatically regenerate the file so you can re-enter new sign in credentials.

The file is inside a folder named `secure-{CODE}` where `{CODE}` is a long number used to hide the folder for security reasons.

Example path to accounts DB file:

    gallery/~data~/secure-347179886533298346471351541/accounts-db.json

Immediately after deleting `accounts-db.json`, go to the *Administrator Console* and recreate your account with your desired password.
<br><br clear=both>

---
### 8) What does check permissions mean?
If the folders and files in your web server document root do not have the correct permissions, you'll encounter the error:

    Error initializing file, check permissions

Paradise PHP is distributed in a zip file.  After unzipping the zip file, you need to use FTP to upload the files to your web server.  Using FTP is important because FTP should automatically set the correct permissions needed by your web server.  If you just use manual file copy, your personal user account will have permissions to the files but the web server will not.  Your web server runs as a user that is different than your personal user account.

Either use FTP to upload the files to your web server or manually update all the folders and files in your web server document root to have read and write access for the web server user account.
<br><br clear=both>

---
### 9) What if my question is not on this FAQ list?
**Submit an issue.**

Just post your question as a **New issue** at:<br>
https://github.com/center-key/paradise/issues
<br><br clear=both>