To use a later version of the pdfjs library with your Foundry server, it is possible to manually overwrite the version of pdfjs. This procedure would need to be repeated each time that you update or reinstall the Foundry server.

The location where it needs to be changed can be found under `${FoundryInstallDir}/resources/app/node_modules/@foundryvtt`

Inside this folder there is a single folder called `pdfjs` which needs to be replaced, so rename the existing pdfjs folder to something sensible so that you have a backup of the original version.

There are two ways to do this:

## Option 1: Use the version of pdfjs that will be available in Foundry V11

Download the files that can be found at https://github.com/foundryvtt/pdfjs.git  (from the "Code" button, select "Download ZIP".

Once the file is downloaded, open it and copy the contained `pdfjs-main` into the `@foundryvtt` folder above, and renamed pdfjs-main to just pdfjs.

(Re)launch your Foundry server, and the latest version of pdfjs should be available from within Foundry.

## Option 2: Any version of pdfjs

Then download a later pdfjs distribution from https://github.com/mozilla/pdf.js/releases/

In the `@foundryvtt` folder located above, create a new `pdfjs` folder and extract the contents of the downloaded ZIP into that folder (there should be a build and web folder along with a LICENSE file).

