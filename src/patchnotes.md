# Release Notes

This section contains release notes for the plugin.

!> The Unreal Engine Marketplace allows updates only for the last three major Engine versions. To get the latest version of the plugin on older Engine versions, download the plugin through the latest Engine installation or contact our support email address.

---

<h2 style="display:none">Firebase Features Release Note List<h2>

<style>
section.content ul {
  list-style: none;
}
section.content li {
  left: -20px;
  position: relative;
}
section.content li:before {
  content: url("_svgs/circle-solid.svg");
  width: 12px;
  padding: 3px;
  text-align: center;
  display: inline-block;
  vertical-align: middle;
}
section.content li.warn {
  color: #ffc229 !important;
}
section.content li.warn:before {
  content: url("_svgs/warn.svg");
}
section.content li.new {
  color: #a9d34f !important;
}
section.content li.new:before {
  content: url("_svgs/plus.svg");
}

section.content ul > li > ul {
  margin-left: 10px;
  margin-top: 0px;
  margin-bottom: 0px;
}
</style>


### `1.8.15`
<ul>
<li class="new">
Add support for Unreal Engine 5.9
</li>
<li>
Bump Google Mobile Ads SDK version to support the latest Play Store requirements.
</li>
</ul>

### `1.8.10` - `1.8.14`
<ul>
<li class="new">
Firebase C++ SDK version bumps
</li>
<li>
Fix AdMob creash when switching networks while an ad is loading
</li>
<li>
Other minor fixes and improvements
</li>
</ul>

### `1.8.9` - `1.8.10`
<ul>
<li class="new">
Add support for Unreal Engine 5.8
</li>
<li>
Miscellaneous bug fixes.
</li>
</ul>

### `1.8.8`
<ul>
<li class="new">
Add support for UMP:
<ul>
<li class="new" style="margin-left">Add method <code>GetConsentStatus</code></li>
<li class="new" style="margin-left">Add method <code>GetConsentFormStatus</code></li>
<li class="new" style="margin-left">Add method <code>GetPrivacyOptionsRequirementStatus</code></li>
<li class="new" style="margin-left">Add method <code>CanRequestAds</code></li>
<li class="new" style="margin-left">Add method <code>Reset</code></li>
<li class="new" style="margin-left">Add method <code>RequestConsentInfoUpdate</code></li>
<li class="new" style="margin-left">Add method <code>LoadConsentForm</code></li>
<li class="new" style="margin-left">Add method <code>ShowConsentForm</code></li>
<li class="new" style="margin-left">Add method <code>LoadAndShowConsentFormIfRequired</code></li>
</ul>
</li>
<li>
    Updated the Firebase C++ SDK for Windows to version <code>13.3.0</code>.
</li>
<li>
    Updated the Firebase C++ SDK for iOS to version <code>13.3.0</code>.
</li>

</ul>

### `1.8.7`
<ul>
<li class="new">
Add support for Unreal Engine 5.7
</li>
</ul>

### `1.8.6`
<ul>
<li class="new">
Add support for the Firebase C++ SDK <code>13.2.0</code>
</li>
<li>
Prepare the release of Firebase UMP
</li>
</ul>

### `1.8.5`
<ul>
<li>
Fix Realtime Database transactions aborting when using Blueprints
</li>
<li>
Fix invalid config key name for Firebase Performance
</li>
</ul>

### `1.8.4`

<ul>
<li class="new">
Add Blueprint node Request App Tracking Transparency (iOS)
</li>
</ul>

### `1.8.3`
<ul>
<li>
    Updated the Firebase C++ SDK for Windows to version <code>11.10.0</code> for older Engine versions.
</li>
<li>
    Updated the Firebase C++ SDK for MacOS to version <code>11.10.0</code> for older Engine versions.
</li>
</ul>

### `1.8.2`
<ul>
<li class="new">
  Added <code>WaitForEmailVerification</code> blueprints node.
</li>
<li>
  Fixed an iOS build error when disabling Remote Config with Firebase Performance enabled.
</li>
</ul>


### `1.8.1`
<ul>
<li class="new">
  Added <code>TaggedForUnderAgeOfConsent</code> property on the Ad Request object.
</li>
<li>
  Updated the Firebase C++ SDK for Windows to version <code>12.6.0</code>. This change is disabled by default due to incompatibility with Fab's build farm. Follow the instructions in <code>FirebaseFeatures.Build.cs</code> to use this version. 
</li>
</ul>

### `1.8.0`
<ul>
<li>
Fixed a crash when trying to sign in with Apple with an invalid credential.
</li>
<li>
Removed the deprecated methods in the AdMob API.
</li>
</ul>

---

### `1.7.26`
<ul>
<li class="new">
Add support for Unreal Engine 5.5.
</li>
</ul>

### `1.7.25`
<ul>
  <li>
    Updated the Firebase C++ SDK for Android to version <code>12.4.0</code>.
  </li>
  <li>
    The plugin updates Gradle to <code>8.9</code> before a build to support Android API <code>34</code> and the latest Firebase Java libraries.
  </li>
  <li class="warn">
    The plugin now requires a target and compile SDK of level <code>34+</code> for Android. Min SDK can be set lower.
  </li>
</ul>


### `1.7.24`
<ul>
  <li class="new">
    Added <code>OnPaid</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidReceiveAd</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidRecordImpression</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidRecordClick</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>OnAdWillPresentScreen</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>OnAdWillDismissScreen</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidDismissScreen</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidReceiveAdWithError</code> event on <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>bInSafeArea</code> parameter when moving a <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>bAutoReloadAds</code> parameter when creating a <code>Banner View</code> object.
  </li>
  <li class="new">
    Added <code>bAdaptive</code> to <code>FAdMobAdSize</code> struct to support adaptive banners.
  </li>
  <li>
    <code>UBannerView::GetBoundingBox</code> is now an asynchronous function.
  </li>
  <li>
    Rewrote <code>Banner View</code> to use the native SDK.
  </li>
  <li class="warn">
    Deprecated the old API of <code>Banner View</code>. Please, update your code to use the new API by following the deprecation message recommendations.
  </li>
</ul>


### `1.7.23`
<ul>
  <li>
    Fix a crash on iOS with distribution builds.
  </li>
</ul>

### `1.7.22`
<ul>
  <li class="new">
    Added <code>OnPaid</code> event on <code>Rewarded Video Ad</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidFailToPresentFullScreenContent</code> event on <code>Rewarded Video Ad</code> object.
  </li>
  <li class="new">
    Added <code>OnAdWillPresentFullScreenContent</code> event on <code>Rewarded Video Ad</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidDismissFullScreenContent</code> event on <code>Rewarded Video Ad</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidRecordImpression</code> event on <code>Rewarded Video Ad</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidRecordClick</code> event on <code>Rewarded Video Ad</code> object.
  </li>
  <li class="new">
    Added <code>OnAdWillDismissFullScreenContent</code> event on <code>Rewarded Video Ad</code> object.
  </li>
  <li>
    Rewrote <code>Rewarded Video Ad</code> to use the native SDK. 
  </li>
  <li class="warn">
    Deprecated the old API of <code>Rewarded Video Ad</code>. Please, update your code to use the new API by following the deprecation message recommendations.
  </li>
</ul>

### `1.7.21`
<ul>
  <li class="new">
  Add AppOpen ad.
  </li>
</ul>

### `1.7.20`
<ul>
  <li class="new">
  Add support for iOS Simulator on Unreal Engine 5.4+.
  </li>
</ul>

### `1.7.19`
<ul>
  <li class="new">
    Added <code>OnPaid</code> event on <code>InterstitialAd</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidFailToPresentFullScreenContent</code> event on <code>InterstitialAd</code> object.
  </li>
  <li class="new">
    Added <code>OnAdWillPresentFullScreenContent</code> event on <code>InterstitialAd</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidDismissFullScreenContent</code> event on <code>InterstitialAd</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidRecordImpression</code> event on <code>InterstitialAd</code> object.
  </li>
  <li class="new">
    Added <code>OnAdDidRecordClick</code> event on <code>InterstitialAd</code> object.
  </li>
  <li class="new">
    Added <code>OnAdWillDismissFullScreenContent</code> event on <code>InterstitialAd</code> object.
  </li>
  <li>
    Rewrote <code>InterstitialAd</code> to use the native SDK. 
  </li>
  <li class="warn">
    Deprecated the old API of <code>InterstitialAd</code>. Please, update your code to use the new API by following the deprecation message recommendations.
  </li>
</ul>

### `1.7.18`
- Fix a formatting error when converting Firestore's `FFieldValue` to a JSON string.

### `1.7.17`
- `AddSnapshotListener` now returns a handle to remove the listener. Call `Remove` on this handle to stop listening.
- `AddSnapshotListener` is now available on all platforms.

### `1.7.16`
- Fix 4.27 build errors.

### `1.7.15`
- Updated the Firebase C++ SDK for iOS to version `12.1.0`.

### `1.7.14`
- Updated the Firebase C++ SDK for iOS to version `12.0.0`.

### `1.7.13`
<ul>
<li class="new">
Add support for Unreal Engine 5.4.
</li>
<li>
Replace Linux binaries with PIC binaries.
</li>
</ul>

### `1.7.12`
<ul>
<li class="new">
Add <code>GetToken()</code> C++ function and <code>Get Token</code> async node to get the Firebase Installation ID token.
</li>
<li>
  Updated the Firebase C++ SDK for Linux to version <code>11.9.0</code>.
</li>
<li>
<code>ListenForMessagingEvents</code> async node now fires immediatly if a previous Firebase Messaging Token was missed
</li>
</ul>

### `1.7.11`
- Updated the Firebase C++ SDK for iOS to version `11.9.0`.
