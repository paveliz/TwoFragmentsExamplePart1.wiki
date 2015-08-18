The main objective of these example is:

- Show "how two" fragments interaction.
- Show "how to" manipulate the "landscape" layout change.

I'm not separating the fragments in the portrait version, this is
something that I'm going to show in some other example. But, I'm
distributing the fragments in portrait or landscape so both
can be well shown.

You wil find two "activity_main" layouts, one in the default
folder called "layout" and a second one with the same name in the
"layout-land" folder.

I also added the:
                 android:configChanges="orientation"

In the AndroidManifest.xml so the app can detect the orientation
change.