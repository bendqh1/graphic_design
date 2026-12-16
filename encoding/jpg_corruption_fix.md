## Question

I am trying to upload regular finely appearing JPG images taken with my One Plus Nord CE3 phone and moved to my Windows 11 Home.

I have uploaded the images to Google Keep from the phone, then downloaded them to Windows, where they appear just fine in the Windows photo viewer.

But, when I upload them to you, the pictures themselves do not appear, rather, squares of colorful stripes appear instead.

I have then tried to open each image, make a screenshot of it, crop the relevant part and save it as PNG and then upload the PNG crop but again I get the same result

This is unlikely to be any kind of corruption from either uploading to Google Keep or downloading to Windows.

How to solve that problem and if there is no solution, what may be a workaround? Very short answer.

## Conclusion (my phrasing)

The image was not properly encoded and the screenshotting it didn't change the encoding. The fix was:

## Solution (my phrasing)

Open the image with MS Paint > save it as JPEG (Save as).

### If it still happens when uploading images to websites.

This is probably caused by some web browser's **fingerprinting protection**  (or hardware acceleration), as **this striped distortion** happens when a web browser scrambles HTML5 canvas data during image uploads.

#### In LibreWolf:

1. Click the **URL address verification** tool icon on the far left of the URL bar.
2. Click on the padlock.
3. Select **Connection secure** (or the right arrow > next to it), then click **More Information** at the bottom of that menu.
4. Switch to the **Permissions** tab at the top of the Page Info window.
5. Scroll down to "Extract Canvas Data", uncheck Use Default, and select **Always Ask**.
6. Close the window and refresh the page.

If all of this doesn't help, consider to switch a web browser for this specific task; prefer a native browser for the task so for example if you are querying Google Gemini, consider using Google Chrome.<br>
When querying AI chatbots in general, it may be better to that from Mozilla Firefox or alternative instead from LibreWolf.
