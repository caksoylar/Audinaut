# Audinaut
<img src="audinaut.png" align="left" width="200" hspace="10" vspace="10">

An [Airsonic] client for Android.

## Android builds

This fork installs as **AudinautTest** (`net.nullsum.audinaut.test`) alongside
the official app. It has separate settings, accounts, and default cache storage;
existing app data is not automatically transferred.

Pushes to `dev` build debug and release APKs in GitHub Actions, available
together in the `audinaut-api19-debug` artifact on the workflow run. The APKs support Android
4.4 (API 19), including Android 4.4.3. It compiles against API 27 using build
tools 27.0.3 and Java 8, as required by the existing Gradle 4.6 build.

Release APKs are signed when the `ANDROID_KEYSTORE_BASE64`,
`ANDROID_KEYSTORE_PASSWORD`, and `ANDROID_KEY_PASSWORD` Actions secrets are set.
The keystore must contain the key alias `audinaut`. Without these secrets, release
APKs remain unsigned; partially configured secrets fail the signing step.


<a href="https://f-droid.org/app/net.nullsum.audinaut">
    <img src="https://gitlab.com/fdroid/artwork/raw/master/badge/get-it-on.png"
         alt="Get it on F-Droid" height="80">
</a>
<a href="https://play.google.com/store/apps/details?id=net.nullsum.audinaut">
    <img src="https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png" 
    alt="Get it on Google Play" height="80" />
</a>

[Airsonic]: https://airsonic.github.io
