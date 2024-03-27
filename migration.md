# backend

## cds7 new db service and schema evolution:

- kinda worked, even removed cds6 db tx hack/workaround

# mobile

## Current mobile build process
1. change manifest URL -> https://backend.fit-republic.ru
2. change index - cordova + theme-roots (should be improved/automated)
3. ui5 (+ webpack) build
4. unzip UI5 (themes) into dist
5. cap:sync

## cordova plugins

### Resolved:
- phonegap-plugin-barcodescanner // only for coachApp Onboard, we know how to make it work
- cordova-plugin-ios-camera-permissions // handled manually in native  projects
- cordova-plugin-device // dont use deviceready anymore, Math.random stuff works in getProfile instead of device.uuid
- cordova-plugin-network-information // we set ourselves to onlineOnly so online/offline handler are not be used
- cordova-plugin-app-version // therefore performInitChecks skips cordova.getAppVersion step
- cordova-plugin-inappbrowser // works only with window.open now (does not prolong payments!)
- cordova-plugin-customurlscheme // see unsupported

### Unsupported:
- handleOpenUrl custom schema -> open in APP magic (f-r.online + redirect) -> AppMgr.getExternalNav()
