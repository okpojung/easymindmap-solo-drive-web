# EasyMindMap Solo for Google Drive (web build)

Static build of EasyMindMap Solo's Google Drive edition, served at https://solo.easymindmap.org.
Maps (with images and attachments) are saved as a single .emm.html file in the user's own Google Drive using the drive.file scope.
No HNGLife server is involved; the browser talks to Google Drive directly.

Source: EasyMindMap Solo (solo-work, src/solo/drive). Built with `SOLO_TARGET=drive node scripts/solo-build-direct.cjs`.
