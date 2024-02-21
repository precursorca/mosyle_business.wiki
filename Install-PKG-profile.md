# Install PKG profile

The Install PKG profile is only useful if your package has an app bundle that gets installed into: /Applications

Mosyle uses the bundle ID configured in the Install PKG profile to determine whether a device has that application installed, however, they only review the Application list which is gathered as part of the MDM protocol. The MDM protocol only reports applications to the MDM server if they're in /Applications or ~/Applications (or a sub folder.)

If you use an Install PKG profile to deploy a PKG that does not contain an app bundle, Mosyle will not properly report whether that application was installed or not *and* if configured to reinstall missing packages Mosyle will repeatedly install the same package dozens of times per day.

SwiftDialog, Addigy MDM-Watchdog, dockutil, or *any package that delivers a script or binary* will suffer from this problem.

The solution is to use a Custom Command to install the PKG. Mosyle support should be able to provide you with one, or you can use a publicly available script like this: https://github.com/SecondSonConsulting/macOS-Scripts/blob/main/installGenericPKG.sh

