This page is a work-in-progress, about deploying on phone platform.  This is mostly through running the *demo application* on a phone platform.

# Emulator Only
We have no access to physical devices, so it's emulator-only testing.  Any feedback from physical device users is appreciated!

# Styles
You will need some slightly different styles, visual states, etc. for phone, in particular text and stroke sizes *should* be examined.

# Known Issues
These are differences that apply to the phone platform.  These are under investigation, and any assistance is appreciated.

* Set `ClipToDataArea` to `False` or nothing renders.  For some reason, setting the `Clip` property works differently.  We have no idea if this is an emulator bug or not.