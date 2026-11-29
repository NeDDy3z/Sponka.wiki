Common questions and problems.

## Which files can I open or import?

See the table in [Supported formats](Files-and-links#supported-formats).

## Sync doesn't run in the background

Android may be limiting Sponka's battery use. Set battery use to unrestricted in [General](General#permissions), or tap **Allow** when the app asks. Also check that **Sync frequency** isn't set to **Never**. See [[Cloud Sync]].

## I got a "Sync Conflict" copy of a note

Both devices changed the same page before they synced. See [Conflicts](Cloud-Sync#conflicts) for how to sort it out.

## Handwriting to text or math does nothing

Download a model first in Preferences > OCR. See [[OCR]]. With a custom LLM API, check the address, key and model name, and that you are online.

## The math conversion is often wrong

Do the short training so the model learns your handwriting. When you fix a wrong result, the model learns from that too. See [Teach Sponka your handwriting](OCR#teach-sponka-your-handwriting).

## A file won't open

Check that its format is in [Supported formats](Files-and-links#supported-formats). If it is and it still fails, [report a bug](https://github.com/NeDDy3z/Sponka/blob/master/SUPPORT.md) and attach the file if you can.

## Will Sponka replace xnotes?

No. Sponka has its own app id and installs next to xnotes. See [Install next to xnotes](General#install-next-to-xnotes).

## How do I update?

The GitHub build can check for, download and install updates in the app. See [Updates](General#updates). The Google Play build updates through the Play Store.
