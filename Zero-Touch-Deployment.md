# Zero Touch Deployment

Mosyle allows you to install  the "InstallApplication" PKG during the enrolment phase. This can standardize and enhance the user's deployment experience once they log in to their account.

## installapplications

One such way is Erik Gomez [installapplications](https://github.com/macadmins/installapplications) - _A tool for dynamically using installapplication_

The example deploys munki to provision the Mac and uses DEPNotify to enhance the user experience.

Examples are provided at [installapplicationsdemo](https://github.com/erikng/installapplicationsdemo)

Although installapplications and DEPNotify are no longer actively maintained they still work fine in macOS 14 Sonoma.

## Baseline

A more modern approach that is being currently developed is Second Son Consulting's [Baseline](https://github.com/SecondSonConsulting/Baseline) - _An MDM agnostic zero touch solution for macOS_

This relies on Armin Briegel et al's Installomator to provision and Bart Reardon's SwiftDialog to enhance the user experience.



