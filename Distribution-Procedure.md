## Extension on openseadragon.github.io

1. Make sure the project is up to date and that you have the latest master.
1. Make sure the `openseadragon.github.com` folder is up to date and on the latest master.
1. `grunt publish`
1. Commit and push.
1. You can test it at https://openseadragon.github.io/openseadragonizer/?img=https://i.imgur.com/q406aHD.jpg

## Chrome 

1. Make sure the project is up to date and that you have the latest master.
1. `grunt build`.
1. Go to https://chrome.google.com/webstore/developer/edit/lbjfeiidhldnfohmhnnnjgcmgjbnibgd?authuser=1#
1. Upload `webextension.zip`
1. Hit the publish button.

## Firefox

1. Make sure the project is up to date and that you have the latest master.
1. `grunt build`.
1. Go to https://addons.mozilla.org/en-US/developers/addon/openseadragonizer/edit
1. Hit the "Upload new version" button and follow the instructions.
1. Upload `webextension.zip`.
1. Grab the latest OpenSeadragon and browser-extension repositories and ZIP them up and upload them for review.

When asked for reviewer notes, I included these: 

> The source code includes the "browser-extension" project for this extension. Instructions are in the README. Included in the package is a minified version of OpenSeadragon, so I've also included the source for that library. Instructions for building it are in its README. 