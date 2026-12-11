# Android IAS — task playbooks

End-to-end recipes that span several doc pages. Each step lists the **exact call**
and the page to fetch for detail. Version notes reflect ~1.26.x — verify against
the app's actual SDK version. Always read [pitfalls](pitfalls.md) alongside.

Before any recipe, run the **Intake** (SKILL.md): clarify an underspecified
request (*where* / *which* feature), and on a first integration ask the user for
their integration key (`apiKey` / `csApiKey`). After a first integration, offer to
verify it runs (see **Verify a first integration** in SKILL.md).

## Add a stories feed (the list on a screen)

1. **Gradle** — jitpack repo + `com.github.inappstory:android-sdk`, plus
   `androidx.recyclerview:recyclerview` and `androidx.webkit:webkit`.
   → [how-to-get-started](https://docs.inappstory.com/sdk-guides/android/how-to-get-started)
2. **Init once** in `Application`: `InAppStoryManager.initSdk(context)` (1.18+).
3. **Create the manager** (anywhere with context): `InAppStoryManager.Builder()
   .apiKey(key).userId(id[, userSign]).tags(...).create()`. apiKey may instead live
   in `values/constants.xml` as `csApiKey`.
   → [inappstory-manager](https://docs.inappstory.com/sdk-guides/android/inappstory-manager)
4. **Add the view**: `<com.inappstory.sdk.stories.ui.list.StoriesList …/>` in XML.
5. **(Optional) appearance**: build an `AppearanceManager`, set via
   `storiesList.setAppearanceManager(am)` or `AppearanceManager.setCommonInstance(am)`.
   → [appearance](https://docs.inappstory.com/sdk-guides/android/appearance)
6. **Load**: `storiesList.loadStories()` (also used to reload / pull-to-refresh).
   Wrap it — it can throw `DataException` if init hasn't completed.
   → [stories-list](https://docs.inappstory.com/sdk-guides/android/stories-list)

## Show onboarding stories (auto-show, no list)

1. Init as above.
2. `InAppStoryManager.getInstance().showOnboardingStories(context, appearanceManager)`
   — `appearanceManager` may be null (common one is used). Tag-targeted overload:
   `showOnboardingStories(tags, context, appearanceManager)`.
3. Handle load result via `OnboardingLoadCallback`; returns a `CancellationToken`
   (1.23+) if you need to cancel.
   → [onboardings](https://docs.inappstory.com/sdk-guides/android/onboardings)

## Open a single story (e.g. from a push notification)

1. Init as above.
2. In the push handler: `InAppStoryManager.getInstance().showStory(storyId, context,
   appearanceManager, IShowStoryCallback)`.
   - On 1.26.0+, use `showStoryWithTargeting(storyId, tags, context, appearanceManager, callback)`
     or `showStoryOnceWithTargeting(...)` to enforce targeting filters (tags/options).
   → [single-story](https://docs.inappstory.com/sdk-guides/android/single-story),
   FAQ "Opening stories from push notifications".

## Add In-App Messaging

1. Init as above.
2. `showInAppMessage(...)` — **the method signature changed in 1.24.2** (new version
   takes a presentation container) and `ShowInAppMessageSlideCallback` changed in
   1.24. On 1.26.0+, enable targeting for ID requests via `InAppMessageOpenSettings.useTargeting()`.
   On 1.27.0+, pass `InAppMessageOpenSettings.id(String?)`: string aliases are
   accepted, while numeric strings are resolved as message IDs.
   Fetch the page and match the app's SDK version before writing the call.
   → [in-app-messaging](https://docs.inappstory.com/sdk-guides/android/in-app-messaging)

## Switch user / logout

- Logout (clears cached lists + session): `InAppStoryManager.getInstance().userLogout()`
  (1.21+). Optionally pass `InAppStoryUserSettings().tags(...).placeholders(...)`.
- Change everything at once: `userSettings(InAppStoryUserSettings().userId(id, sign)
  .lang(...).tags(...).placeholders(...))`.
- Just the id: `setUserId(userId[, userSign])` — auto-refreshes all `StoriesList`s.
  → [user-settings](https://docs.inappstory.com/sdk-guides/android/user-settings)

## Personalize content (tags & placeholders)

- **Tags** target which stories/onboardings appear: `.tags(...)` at init, or
  `setTags/addTags/removeTags` later (max 100 tags).
- **Placeholders** replace `%variables%` in story content: `.placeholders(map)` /
  `setPlaceholder(key, value)`; image variants via `imagePlaceholders` /
  `ImagePlaceholderValue`.
  → [inappstory-manager](https://docs.inappstory.com/sdk-guides/android/inappstory-manager),
  [placeholders](https://docs.inappstory.com/sdk-guides/android/placeholders),
  [tags](https://docs.inappstory.com/sdk-guides/android/tags)

## Add Banners (Carousel, List, Grid)

- **BannerCarousel**: XML `<com.inappstory.sdk.banners.ui.carousel.BannerCarousel cs_place_id="..."/>`
  or code. Control autoscroll: `bannerCarousel.startAutoscroll()` / `stopAutoscroll()`.
  Handle vertical gestures (scratch-card): `bannerCarousel.verticalGestureAvailability(...)`.
- **BannerList (1.26.0+)**: lazy vertical/horizontal list. Set place in code: `bannerList.setPlaceId("...")`.
  Control lifecycle: `pauseBanners()` / `resumeBanners()`.
- **BannerGrid (1.26.0+)**: non-scrollable vertical grid. Set place: `bannerGrid.setPlaceId("...")`.
  Control lifecycle: `pauseBanners()` / `resumeBanners()`.
- **Banner hide (1.27.0+)**: register `IBannerHideCallback` through
  `bannerCarousel.bannerHideCallback(...)`, `bannerList.bannerHideCallback(...)`,
  or `bannerGrid.bannerHideCallback(...)`. Hiding a banner removes it from all
  active widgets and future loads for the current user.
  → [banners](https://docs.inappstory.com/sdk-guides/android/banners)

## Input dialogs in content

SDK 1.26.0+ supports input dialogs inside in-app messages, banners, and games.
Configure their appearance through `AppearanceManager`; fetch the appearance and
content-specific pages for the current signatures.
→ [appearance](https://docs.inappstory.com/sdk-guides/android/appearance),
[in-app-messaging](https://docs.inappstory.com/sdk-guides/android/in-app-messaging),
[banners](https://docs.inappstory.com/sdk-guides/android/banners),
[games](https://docs.inappstory.com/sdk-guides/android/games)

## Reference integration (official example)

Canonical working integration to pattern-match against:
**https://github.com/inappstory/Android-Example** (`kotlinexamples/`, `javaexamples/`).
Real idioms the docs don't spell out:

- **Key/user indirection:** `DemoApplication` exposes `getApiKey()` / `getUserId()`;
  init reads from them — `InAppStoryManager.initSDK(applicationContext)`, then
  `InAppStoryManager.Builder().userId(getUserId()).apiKey(getApiKey()).sandbox(false).create()`.
- **`.sandbox(false)`** Builder flag (sandbox vs production project).
- Files to read: `.../DemoApplication.kt`, `.../MainActivity.kt`,
  `.../simple/BasicIntegrationSample.kt`, `.../IASInitializer.kt`.

⚠ Pinned to its own `$inappstory_version` (gradle) which may lag the latest — use it
as a **pattern** reference and pin real APIs to the version the target app uses
(see [pitfalls.md](pitfalls.md) / migrations).

⚠ **It's deliberately vanilla** (`DemoApplication` + direct `MainActivity` wiring, no
DI/modularization). Borrow the **SDK calls and their order**, not the architecture. On an
app with Hilt/Koin, MVVM/MVI, Compose, or feature modules, place `initSDK`/`Builder` at the
app's real init point (its existing DI graph / `Application`) and wrap `StoriesList` in the
app's patterns — don't introduce globals or singletons it doesn't have. The target repo's
architecture always wins over the example's.
