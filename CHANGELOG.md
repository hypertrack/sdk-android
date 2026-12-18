# Changelog

## [7.16.0] - 2026-12-18

### Added

- You can now make a one-time remote request for a worker's location without starting continuous tracking.

### Fixed

- Switching workers while an order starts no longer assigns the order to the next worker. Set `HyperTrack.workerHandle` to a nonempty value before tracking an order. The SDK uses the handle from that call.

## [7.15.0] - 2026-11-21

### Fixed

- Fixed a case where a phone stopped sending locations after Location Services were turned back on. This could happen after toggling airplane mode.
- Fixed an out-of-memory crash that could occur on devices with a large amount of saved tracking data.
- Fixed an issue on devices upgraded from older SDK versions where tracking could stay on after your app stopped it, or a worker’s availability could be incorrect.
- Fixed events appearing out of order in a worker’s tracking history.

### Security

- The SDK now rejects compromised eMudhra certificates when connecting to HyperTrack. [Security advisory](https://rustsec.org/advisories/RUSTSEC-2026-0381.html)

## [7.14.0] - 2026-08-21

### Changed

- Authentication and network connection retries now use jittered exponential backoff to improve recovery during service or connectivity outages.

### Fixed

- Fixed disallowed mocked locations being returned as valid locations or converted into unsuccessful geofence results. A `Mocked` location error is now returned consistently.
- Fixed `HyperTrack.errors` and error subscriptions not reporting or clearing dynamic `SignalLost` and `Mocked` errors consistently.
- Fixed mock-location policy changes not applying immediately to already received locations.
- Fixed location batching issues that could lose pending locations during GPS signal loss, delay the first location after startup or recovery, duplicate stale location data after battery changes, or emit events out of order.
- Fixed app lifecycle and screen state being missing or duplicated when changes occurred during SDK initialization.
- Fixed API returning `NotRunning` or success instead of the blocked from running error.
- Fixed a rare race where authentication could use a previous dynamic publishable key when keys are swapped during initialization.
- Fixed SDK log files exceedig their configured size.
- Fixed legacy cache corruption that could damage persisted tracking and availability state. The SDK now validates and repairs affected caches where possible.
- Fixed SDK initialization and public API calls becoming stuck when phone storage was temporarily unavailable.
- Fixed pending `locate` requests succeeding with a delayed location after a relevant location error had occurred.
- Fixed cached locations masking `Starting` during initialization or `SignalLost` during GPS outages across location getters, subscriptions, geotags, and order geofence checks.
- Fixed overlapping foreground-service restart attempts that could interfere with location tracking recovery.

## [7.13.0] - 2026-04-23

### Changed

- Improved responsiveness of order geofence crossing updates by flushing the crossing location together with the current batch.

### Fixed

- Fixed SDK exponential backoff so reconnection retries happen promptly after connectivity loss.
- Fixed batching edge cases around battery-change location events.
- Fixed cases where state attached to emitted events could be stale.

## [7.12.0] - 2025-09-30

### Added

- Creating orders with Orders API

### Changed

- Set memory page size to 16KB

## [7.11.4] - 2024-03-14

### Changed

- Fixes and improvements to SDK runtime efficiency

## [7.11.3] - 2024-03-06

### Fixed

- A race condition in which the user action of killing the app could potentially result in a small amount of events being discarded.

## [7.11.2] - 2024-03-04

### Changed

- Fixes and improvements to SDK runtime efficiency

## [7.11.1] - 2024-02-11

### Fixed

- A crash on subscribing to activity updates on Android 9

## [7.11.0] - 2024-02-03

### Changed

- Fixes and improvements to SDK runtime efficiency

## [7.10.0] - 2024-01-17

### Added

- New `HyperTrack.allowMockLocation` getter/setter which can be used to allow mock location(s).
  - Use this API **only if** modifying the compiled `HyperTrackAllowMockLocation` AndroidManifest.xml value is insufficient for your needs.
    - example: if for some reason you aren't able to recompile with `HyperTrackAllowMockLocation` set to `true` for your prod app QA mock location tests.

### Changed

- Fixes and improvements to SDK runtime efficiency

### Fixed

- A rare crash related to Foreground Service lifecycle misbehavior (OS API induced)

## [7.9.1] - 2024-12-05

### Changed

- Fixes and improvements to SDK runtime efficiency

## [7.9.0] - 2024-11-22

### Changed

- `HyperTrack.location` returns the latest location (previously distance filtered)

## [7.8.4] - 2024-10-18

### Changed

- Data batching configuration changes now take effect immediately
- `Permissions.Notification.Denied` Error is deprecated, the Notifications permission is not required for tracking anymore

### Fixed

- A rare issue that could cause location events to be dropped under certain conditions

## [7.8.3] - 2024-09-24

### Fixed

- Fixed the issue with starting foreground service from background in some cases

## [7.8.2] - 2024-09-11

### Fixed

- Fixed the issue that prevented device registration if the Activity Service plugin wasn't provided

## [7.8.1] - 2024-09-10

### Fixed

- Fixed the issue preventing the SDK to work when the app is installed in Work profile

## [7.8.0] - 2024-09-05

### Added

- Support for Motion & Activity detection
  - If your app asks for permission and the user grants it, you will have better activity detection in polylines

## [7.7.0] - 2024-08-21

### Added

- Support for on-device geofencing via new `HyperTrack.orders["my_order"].isInsideGeofence` property
  - To learn more about how to best use this new feature see our guide here: https://developer.hypertrack.com/docs/clock-in-out-tagging#verify-shift-presence-before-starting-work

Example use for worker clock in:

```
fun handlePresence(isInsideResult: Result<Boolean, HyperTrackLocationError>) {
  when (isInsideResult) {
    is Result.Success -> {
      val isInside = isInsideResult.getOrNull() ?: false
      if (isInside) {
        // allow worker to clock in for the shift
      } else {
        // "to clock in you must be at order destination"
      }
    }
    is Result.Failure -> {
      // resolve any tracking errors to obtain geofence presence
    }
  }
}

// Check if a worker is inside an order's geofence
handlePresence(HyperTrack.orders["my_order"]?.isInsideGeofence)

// Or, listen to order.isInsideGeofence changes
HyperTrack.subscribeToOrders { orders ->
  handlePresence(orders["my_order"]?.isInsideGeofence)
}
```

## [7.6.0] - 2024-06-05

### Added

- 🆕 New `HyperTrack.workerHandle` property can be used to identify workers
  - We observed our customers identify worker devices via `HyperTrack.metadata`, so we decided to make it a first class citizen in our API!
  - If you previously used `metadata` to identify workers, we suggest using `workerHandle` for this purpose instead. 👈

## [7.5.5] - 2024-05-24

### Fixed

- SDK failing to track on Android 14 if the host app has `targetSDK` 34 if the user started tracking with disabled Location services

## [7.5.4] - 2024-05-13

### Changed

- Improved documentation for `addGeotag()` methods

### Fixed

- Fixes and improvements for internal error reporting
- Fixed a bug that led to a small event loss

## [7.5.3] - 2024-04-23

### Fixed

- Fixed an edge case when a battery update would be skipped

## [7.5.2] - 2024-04-17

### Fixed

- Crash on Android API 22 and lower caused by incompatible binary version

## [7.5.1] - 2024-04-06

### Fixed

- Issue with error reporting

## [7.5.0] - 2024-04-03

### Added

- Support for tracking orders with geotags.
  - New [`addGeotag(orderHandle, orderStatus, metadata)`](https://hypertrack.github.io/mobile/sdk-android/latest/-hyper-track%20-s-d-k%20for%20-android/com.hypertrack.sdk.android/-hyper-track/add-geotag.html) method.
  - [`OrderStatus`](https://hypertrack.github.io/mobile/sdk-android/latest/-hyper-track%20-s-d-k%20for%20-android/com.hypertrack.sdk.android/-hyper-track/-order-status/index.html) can be `.ClockIn` | `.ClockOut` | `.Custom("your_status")`
  - Use this API when users clock in/out of work in your app to honor their work time (see [Clock in/out Tagging](https://hypertrack.com/docs/clock-inout-tracking#add-clock-inout-events-to-a-shift-timeline) guide for more info)
- New `HyperTrackAllowMockLocation` AndroidManifest.xml metadata parameter to enable testing the app with mock locations.
- Foreground service notification customization (to enable better communicate of why the users are being tracked).
  - New `HyperTrackForegroundNotificationTitle` AndroidManifest.xml metadata parameter to change foreground notification title.
  - New `HyperTrackForegroundNotificationText` AndroidManifest.xml metadata parameter to change foreground notification message.
- Support for Android 14 (targetSdk 34)
- Data batching to optimize battery usage

## [7.4.3] - 2024-02-26

### Fixed

- Resolved an issue where the SDK would enter an undefined state if the tracking service was restarted by the OS due to low memory conditions, specifically on some Samsung and Motorola devices.

## [7.4.2] - 2024-02-13

### Fixed

- Fixed timestamp data lagging behind after the phone went through a deep sleep while the SDK was tracking.

## [7.4.1] - 2024-02-12

### Fixed

- Reduced instances where memory and network spikes could cause crashes or excessive battery drain.

## [7.4.0] - 2024-01-26

### Added

- Improved reporting of battery status and percentage changes.

### Fixed

- Fixed over-reporting of `location_unavailable` outage.

## [7.3.0] - 2024-01-20

### Added

- Reports drivers who change the time on the phone. Changing time doesn't affect the data.

### Fixed

- Prevents data corruption by forcing OS to write the data to disk on every write.

## [7.2.0] - 2024-01-16

### Added

- Uses NTP servers to synchronize time independantly from the OS. Avoids sending data with wrong time information for users who override phone's settings with incorrect values.

### Fixed

- Mitigates SDK cache file corruption that led to some Android devices loading to device_id values with all zeroes.
- Reduced network traffic.

## [7.1.0] - 2023-12-29

### Added

- New Dynamic publishable key API allows to set the publishable key later in the app lifecycle. It should be used only when there is no other way around it and it's impossible to know the publishable key in advance at the build time. Please contact us if this matches your use case.

## [7.0.11] - 2023-12-12

### Changed

- Added more comprehensible error message for the case when one of the SDK plugins is missing

## [7.0.10] - 2023-12-06

### Fixed

- Crash when setting the name with non-ASCII characters
- Freeze on canceling the subscription multiple times

## [7.0.9] - 2023-11-20

### Fixed

- Unicode representation of strings (to address crashes in case of non-unicode symbols in device name)

## [7.0.8] - 2023-11-10

### Fixed

- This version of the SDK now automatically migrates device_id, name and metadata from versions before 7.0.0. After the user updates the app, those values stay the same, no additional steps required.

## [7.0.7] - 2023-11-07

### Fixed

- Added native methods to Proguard exceptions
- Reduced a chance of generating a null (all zeroes) device_id.

## [7.0.6] - 2023-10-10

### Fixed

- Sending unnecessary events to the server on `locate()` call when tracking is active.
- Improve handling of invalid system location events.

## [7.0.5] - 2023-10-06

### Fixed

- `location-services-google`, `location-services-google-19-0-1` plugins: Not sending location and push token values.

## [7.0.4] - 2023-10-05

### Fixed

- An intermittent crash on Samsung devices.
- `location-services-google`, `location-services-google-19-0-1` plugins: A crash when using `locate()` method when Google Location Services return null Location value .

## [7.0.3] - 2023-09-28

### Fixed

- Propagation SDK killed reason to the server.

## [7.0.2] - 2023-09-26

### Fixed

- Fixed `addGeotag()` and `location` returning Errors when there is no intent to track.

## [7.0.1] - 2023-09-13

### Added

- New plugin `location-services-google-19-0-1` that uses `com.google.android.gms:play-services-location` version `19.0.1` (to workaround the breaking change in `20.0.0`).

### Changed

- `push-service-firebase` plugin: the plugin now uses `com.google.firebase:firebase-messaging` version `23.1.1` to make the Plugin work with Kotlin 1.5+.

### Fixed

- `location-services-google` plugin: Added missing permissions to AndroidManifest.
- Resolved an issue that could lead to data corruption if the app crashed during a write operation.
- Ensured that absence of disk storage does not hinder caching of location data when available.
- Enhanced resilience during outages, especially when the OS suspends the app.

## [7.0.0] - 2023-09-01

We are excited to announce the release of HyperTrack Android SDK 7.0.0, a major update to our location tracking SDK. This release ensures highest tracking performance, reduces deployed app sizes and comes with an improved API to simplify the integrations. We highly recommend upgrading, but please note this is a breaking change from the previous major version.

### Changed

- **WARNING** ⚠️: The device ID will be changed after the update to this version.
- The **Plugin architecture** was introduced. It enables the SDK to adapt to different dependencies and add configurable logic. See [Plugins](PLUGINS.md) page for more details.
- The SDK API was fully redesigned to be more ergonomic and to require less code to use.
- All the API methods can be accessible at any time from any place in the app by calling them on the static HyperTrack class.
- No need to initialize the SDK by setting publishable key. Now set the key in `AndroidManifest` as Application `meta-data` entry with key `HyperTrackPublishableKey`.
  - Example:
    ```xml
        <meta-data
            android:name="HyperTrackPublishableKey"
            android:value="Put_your_publishable_key_here" />
    ```
- Minimal required Android SDK level set to API 19.
- Target Android SDK level set to API 31.
- Added support for Android API 33.

### Added

- New `locate()` API. Allows to get a one-time location and sends it to the cloud even when the device is not tracking or available.
- The SDK is always in sync with our cloud (if internet connection is present), there is no need to call `syncDeviceSettings()` anymore.
- `subscribeToErrors()` to get the errors updates.
- `subscribeToIsAvailable()` to get the availability updates.
- `subscribeToIsTracking()` to get the tracking state updates.
- `subscribeToLocation()` to get the location updates.
- `errors` variable to get the errors state.
- `isTracking` getter/setter to get/set the tracking intent of the device.
- `isAvailable` getter/setter to get/set the availability state of the device.
- `location` variable to get the last known location or error.
- `name` variable to get/set the name associated with the device.
- `metadata` variable to get/set the metadata associated with the device.
- The SDK now is working in the `x86` 32bit Emulators.

### Removed

- Activity permission is no longer required.
- `HyperTrack.getInstance()`.
- `start()`, `stop()` (use `isTracking` variable setter instead)
- `setDeviceMetadata()` (use `metadata` variable setter instead)
- `setDeviceName()` (use `name` variable setter instead)
- `addTrackingListener()`, `removeTrackingListener()` (use `subscribeToIsTracking`, `subscribeToErrors` instead).
- `addAvailabilityListener()`, `removeAvailabilityListener()` (use `subscribeToIsAvailable`, `subscribeToErrors` instead).
- `getLatestLocation()` (use `location` variable getter instead).
- `getAvailability()`, `setAvailability()` (use `isAvailable` variable getter/setter instead).
- `getCurrentLocation()` (use `locate` API instead).
- `HyperTrack.getBlockers()` (use `errors` variable instead).
- `setTrackingNotificationConfig()`
- `syncDeviceSettings()`.
- `requestPermissionsIfNecessary()`.
- `backgroundTrackingRequirement()`
- `allowMockLocations()`
- `isRunning()`
- `enableDebugLogging()`.

### Fixed

- ANRs caused by `com.hypertrack.sdk.service.HyperTrackSDKFirebaseMessageReceiver`.

## [6.4.2] - 2023-06-13

### Fixed

- Fixed crash on invalid remote config format

## [6.4.2-psl19.1] - 2023-06-23

### Changed

- SDK Uses Google Play Services Location in version 19.0.1

## [6.4.1] - 2023-06-08

### Fixed

- Kotlin version downgraded to 1.6.21 (to fix compatibility issues)

## [6.4.0] - 2023-01-10

### Changed

- Support for the newest version of com.google.android.gms:play-services-location.
- New outage for API 31 specific crash on starting the foreground service.
- Kotlin version upgraded to 1.7.10

### Fixed

- Foreground service start crash on API 31.

## [6.3.0] - 2022-09-14

### Changed

- When the app is uninstalled completely from the device and then installed back, the device_id will change. This improves the stability of the data coming from the SDK. Now this behavior is the same between Android SDK and iOS SDK.
- If the user simulates locations when it's prohibited, the SDK still passes real locations through if there are any.
- Decreased the time sensitivity for first location detection. Results in fewer location_unavailable outages when tracking starts.

### Fixed

- Now, all logs are disabled by default and can be enabled by enableDebugLogging()

## [6.2.2] - 2022-08-30

### Fixed

- Resolved all potential native library conflicts while reducing the SDK size

## [6.2.1] - 2022-08-26

### Fixed

- Adding geotag failure
- Crash on location services changes

## [6.2.0] - 2022-07-18

### Added

- Android 12 precise location outage

### Changed

- The SDK size was reduced by 75% to 4 MB
- Immediately reports all outages and their changes in realtime
- Starts tracking immediately when outages are resolved

### Fixed

- Reliably reports killed events
- Reliably reports battery saver status
- Registers the device during Firebase errors and reports them
- Retries on network failures

## [6.1.4] - 2022-06-17

### Fixed

- Issues with tracking and availability listeners

## [6.1.3] - 2022-06-15

### Fixed

- Crashes on initialising the SDK in background threads

## [6.1.2] - 2022-06-09

### Fixed

- Crashes on Android 6 and 7

## [6.1.1] - 2022-06-02

### Fixed

- ANR issues

## [6.1.0] - 2022-05-27

### Added

- Added Availability API

## [6.0.4] - 2022-04-29

### Changed

- Project no longer exposes ThreeTenBP library

## [6.0.3] - 2022-03-24

### Fixed

- Syncronization issues in SDK key-value storage

## [6.0.2] - 2022-03-18

### Changed

- The project that uses Hypertrack SDK can be compiled with Android SDK API 30

## [6.0.1] - 2022-03-01

### Fixed

- Crash in SDK internals

## [6.0.0] - 2022-02-23

### Added

- Added GPS outage detection.
- Added battery status reporting. You can check the battery level in our APIs.
- Added robust location spoofing detection. Any location spoofing attempt is reported in our APIs and dashboards.

### Changed

- Improved tracking quality. Now the movement is captured with greater fidelity. This in turn improves visit detection and distance calculations.
- Improved time to the first location.
- Improved battery life. SDK now tracks less frequently when there is less movement, which conserves battery life.
- Improved location mocking in development mode. Use `allowMockLocations()` API in conjunction with disabling cellular/Bluetooth/WiFi assistance in Settings > Location to test how your app reacts to mocked movement.
- Improved activity recognition detection.
- Improved configurability of the SDK.

### Fixed

- Fixed getLatestLocation API, now it properly returns the latest location sent to the cloud.
- Fixed automatic config updates in runtime.
- Fixed step detection bugs.
- Fixed ANR triggers.

## [5.4.5] - 2021-11-05

### Fixed

- Added FLAG_MUTABLE to PendingIntents to avoid crashes on Android 12

## [5.4.4] - 2021-10-29

### Fixed

- Crash related to notification icon on some Android 11 devices

## [5.4.3] - 2021-09-01

### Fixed

- SDK_KILLED outage description (added "description" field to health event)

## [5.4.2] - 2021-08-31

### Fixed

- Critical bug in whitelisting prompt

## [5.4.1] - 2021-08-30

### Added

- Battery data in location events
- Whitelisting instructions for more device manufacturers
- SDK_KILLED outage description

## [5.4.0] - 2021-08-04

### Added

- Mock location outage

### Removed

- Sync on app going to background and foreground

## [5.3.0] - 2021-07-16

### Added

- start/stop commands are stacked to queue and processed one-by-one to prevent race conditions.

### Fixed

- SDK now can start tracking if Firebase isn't enabled for the app.

## [5.2.5] - 2021-07-02

### Changed

- Added explicit check to ensure we do not add lifecycle observer on the background thread
  (we relied on [framework guarantees before](<https://developer.android.com/reference/kotlin/android/content/ContentProvider?hl=en#onCreate()>))
- Ignored start/stop commands are reported as status updates. No concealing on permission change.

## [5.2.4] - 2021-06-17

### Fixed

- Cached location has timestamp that was previously missing. Now it can be examined, if that's
  matters. We still invalidate locations based on accelerometer data when we believe they are no
  longer relevant.
- Permission denial on a first run wasn't reported on Android 11 (now fixed).
- Fixed caching issue, that could lead to `isRunning` returns true with service been stopped.
- Added a separate button to the whitelistening prompt. Now it's possible to review the steps,
  since the dialog remains visible until _Done_ is clicked. The behavior is also changed, since the
  state resets back to default when application was terminated by OS with meaningless reason.

<p align="center">
 <img src="https://user-images.githubusercontent.com/10487613/122400240-35317b00-cf84-11eb-8787-1910fbec8af3.gif" width="25%" height="25%" />
</p>

## [5.2.3] - 2021-06-15

### Fixed

- SDK now sends outage start timestamp when restarted by push notification.

## [5.2.2] - 2021-06-11

### Fixed

- Disk access from the main thread on Android 11 devices

### Changed

- Switched from range dependency versions declaration to a single version one. Google Services
  plugin doesn't work with range version, so this change is intended to ease the integration effort
  by compromising explicit dependency version specification.

## [5.2.1] - 2021-06-10

### Fixed

- Automatic tracking restart on device reboot wasn't working on Android 11 but it's fixed now.
  Background location access permission is required for this flow to work.

## [5.2.0] - 2021-06-07

### Added

- Outage resolution API. Use `HyperTrack.getBlockers()` to get the tracking impediments details.

### Fixed

- Removed push token caching to resist bug in [firebase-sdk v20.1.1](https://firebase.google.com/support/release-notes/android#messaging_v20-1-1)
- Sync service (internal) bug fixed

## [5.1.0] - 2021-05-28

### Added

- Compatibility with Firebase Messaging extended to be from 17.0.0 to 22.0.0
- Methods to retrieve current (async) and the latest known (blocking) location.

### Fixed

- NPE crash in Gson trying to deserialize empty collection

## [5.0.0] - 2021-05-23

### Added

- Geotag method returns current device location or the reason, why it can't be retrieved

### Removed

- Restricted Geotag method removed

## [4.13.0] - 2021-05-19

### Added

- Android Strict mode compliance

### Fixed

- Crash that occurred on network response been delivered after app context is invalidated

## [4.12.2] - 2021-05-11

### Fixed

- Main thread API contract violation bug fixed.

## [4.12.1] - 2021-05-10

### Fixed

- Crash on concurrent start from multiple threads was fixed.

## [4.12.0] - 2021-05-07

### Added

- Whitelisting hint will appear on devices, that are known to have additional permissions (Huawei, Samsung, Realme etc.). `sdk.requestPermissionsIfNecessary()` or `sdk.start()` trigger that prompt.

### Fixed

- HyperTrackSDKService lifecycle improved. `startForeground` is called immediately, without any disk access operations.

## [4.11.1] - 2021-04-20

### Fixed

- Bug when SDK didn't inform about GPS signal unavailability, if it was unavailable from the tracking start.
- Unknown outages won't be reported like restarted by user.

## [4.11.0] - 2021-03-30

### Added

- Restricted geotag interface method, that creates geotag when device is within specified region and fails otherwise.

## [4.10.1] - 2021-03-19

### Fixed

- Fixed concurrency bug resulted in multiple outages being genrated

## [4.10.0] - 2021-02-22

### Added

- Dynamic publishable key change support (comes in handy for test/prod switching)
- Background Location permission was made optional (with a dedicated setter on SDK instance)

### Fixed

- Handler based scheduler replaced with coroutines as a workaround to a memory leek in OS APIs
- Fixed race conditions that could causes involuntary tracking stops
- Human readable explanation of process exit reason on Android 11
- Constant device id (was only on Oreo or later before)

## [4.9.0] - 2020-12-23

### Fixed

- `HypeTrackMessagingService` was removed to avoid requirement of overriding it instead of `FirebaseMessagingService`.

## [4.8.0] - 2020-10-30

### Fixed

- Backend and local tracking state conflict fix via their timestamps comparison.
- Sparse locations after exits from stops are no longer appears.

## [4.7.0] - 2020-10-16

### Added

- Android 11 compartibility: SDK will ask for background location access permission on Android 11
  and correctly detect location access restrictions, that caused by new permission policy.

### Fixed

- Fixed a bug when SDK had delay in increasing locations frequency after stops.
- Removed default large icon in tracking notification as per Material Design Guidelines
- Small icon is now also configurable through overridden resources.
  Vector drawable with name `ic_hypertrack_notification` will be used as a default small notifiation icon.

## [4.6.0] - 2020-09-25

### Added

- Automatic sync on internal triggers (sdk init, publishable key set etc).
- SDK dynamic configuration from remote.

### Fixed

- Steps counter reporting total instead of increment
- Invalid locations client-side check

## [4.5.4] - 2020-09-21

### Fixed

- Fixed a database migration bug that could result in inability of creating geotags

## [4.5.3] - 2020-07-27

### Fixed

- Bug that blocked metadata propagation from device to platform on Android 4.4 (API 19).

## [4.5.2] - 2020-07-24

### Changed

- Stability: switched from Parceable serialization to avoid deserialization issues on reboot.

## [4.5.1] - 2020-07-20

### Changed

- Device name and metadata changes are propagated to platform immediately.
- Missing permission error is only reported on tracking start.

## [4.5.0] - 2020-07-13

### Added

- Added logic to mark tracking segments where location updates weren't available.

## [4.4.1] - 2020-06-16

### Changed

- Custom markers were renamed to geotags

## [4.4.0] - 2020-06-16

### Added

- Expected location in custom Marker
- Enabled network payload compression

## [4.3.2] - 2020-05-10

### Changed

- Events batching on stops was disabled in fake location mode to ease testing

## [4.3.1] - 2020-05-05

### Added

- Added HyperTrackMessaging service to sdk manifest to ease the integration process.

## [4.3.0] - 2020-04-28

### Changed

- Custom markers (formerly known as trip markers or custom events) were made propagating errors on invalid payload, instead of throwing errors.
- Crash on notification click with unserializable Pending Intent fixed.
- Minor changes

## [4.1.3] - 2020-03-23

### Added

- Added changes to device 2 platform contract to improve disconnected devices detection consistency

## [4.1.2] - 2020-03-13

### Changed

- End of trial period handling logic changed to avoid unnecessary networking (retries etc.)
- Fixed a crash due to uninformative exception in underlying SQLite Db initialization call.

## [4.1.0] - 2020-02-29

### Changed

- Switched from grandcentrix's tray library to custom local sqlite storage implementation
- Firebase dependency version specified as required (was strict before)

## [4.0.0] - 2020-02-25

### Added

- Notification about 403 authentication error is propagated to SDK state observer.

### Removed

- Removed possibility to create a trip for this device directly from the sdk.

## [3.8.5] - 2020-02-16

### Changed

- Fixed recursion bug that led to battery drain

## [3.8.4] - 2020-02-14

### Changed

- Remote tracking intent is distinguished from sdk API intent and visible in dashboard

## [3.8.3] - 2020-01-24

### Changed

- Fixed a crash due to onNewToken call outside of looped thread
- Fixed a crash due to broken lifecycle invariants

## [3.8.0] - 2020-01-08

### Added

- Added possibility to create a trip for the device directly from SDK.

### Changed

- Android 10 background data access issue fixed

## [3.7.0] - 2019-12-20

### Changed

- SDK startup time reduced due to programmatic detection of auth token expiration

## [3.6.0] - 2019-12-03

### Changed

- Excessive wake lock usage eliminated via switching from `AlarmManager` to `Handler` based tasks scheduling.

## [3.5.2] - 2019-11-14

### Changed

- Null device metadata bug fixed

## [3.5.0] - 2019-10-14

### Added

- New, instance centric, interface for SDK (old methods are kept, but marked deprecated).
- Possibility to configure persistent notification via config

## [3.4.6] - 2019-09-16

### Added

- Android 10 support

## [3.3.2] - 2019-08-13

### Changed

- Device ID generator changed to have publishable key among seeds, so device ids will be different
  for the same physical device if sdk is initialized with different publishable Key (addresses
  dev/prod credentials usage on the same device).

## [3.3.1] - 2019-08-08

### Changed

- Updated push notification feature to support token fetch during integration in app, that already received it from Firebase

## [3.4.3] - 2019-08-05

### Changed

- Fixed bugs in tracking observer functionality
- `isTracking` bug fixed.

## [3.4.2] - 2019-07-31

### Added

- Possibility to attach an observer, that is notified on SDK state changes

### Changed

- Displacement sensivity increased to finer tracking

## [3.3.0] - 2019-07-17

### Changed

- Trip markers replaced custom events.

## [3.2.0] - 2019-07-04

### Added

- Server to device communication support added. It is possible to start/stop tracking from platform.

[7.0.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.0
[7.0.1]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.1
[7.0.2]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.2
[7.0.3]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.3
[7.0.4]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.4
[7.0.5]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.5
[7.0.6]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.6
[7.0.7]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.7
[7.0.8]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.8
[7.0.9]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.9
[7.0.10]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.10
[7.0.11]: https://github.com/hypertrack/sdk-android/releases/tag/7.0.11
[7.1.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.1.0
[7.2.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.2.0
[7.3.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.3.0
[7.4.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.4.0
[7.4.1]: https://github.com/hypertrack/sdk-android/releases/tag/7.4.1
[7.4.2]: https://github.com/hypertrack/sdk-android/releases/tag/7.4.2
[7.4.3]: https://github.com/hypertrack/sdk-android/releases/tag/7.4.3
[7.5.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.5.0
[7.5.1]: https://github.com/hypertrack/sdk-android/releases/tag/7.5.1
[7.5.2]: https://github.com/hypertrack/sdk-android/releases/tag/7.5.2
[7.5.3]: https://github.com/hypertrack/sdk-android/releases/tag/7.5.3
[7.5.4]: https://github.com/hypertrack/sdk-android/releases/tag/7.5.4
[7.5.5]: https://github.com/hypertrack/sdk-android/releases/tag/7.5.5
[7.6.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.6.0
[7.7.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.7.0
[7.8.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.8.0
[7.8.1]: https://github.com/hypertrack/sdk-android/releases/tag/7.8.1
[7.8.2]: https://github.com/hypertrack/sdk-android/releases/tag/7.8.2
[7.8.3]: https://github.com/hypertrack/sdk-android/releases/tag/7.8.3
[7.8.4]: https://github.com/hypertrack/sdk-android/releases/tag/7.8.4
[7.9.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.9.0
[7.9.1]: https://github.com/hypertrack/sdk-android/releases/tag/7.9.1
[7.10.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.10.0
[7.11.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.11.0
[7.11.1]: https://github.com/hypertrack/sdk-android/releases/tag/7.11.1
[7.11.2]: https://github.com/hypertrack/sdk-android/releases/tag/7.11.2
[7.11.3]: https://github.com/hypertrack/sdk-android/releases/tag/7.11.3
[7.11.4]: https://github.com/hypertrack/sdk-android/releases/tag/7.11.4
[7.12.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.12.0
[7.13.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.13.0
[7.14.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.14.0
[7.15.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.15.0
[7.16.0]: https://github.com/hypertrack/sdk-android/releases/tag/7.16.0
