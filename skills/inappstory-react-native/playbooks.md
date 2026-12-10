# React Native IAS — task playbooks

Recipes across pages. Package `@inappstory/react-native-sdk` (1.x). Verify the
version in `package.json`; read [pitfalls](pitfalls.md) — native host setup is the
usual failure point.

Before any recipe, run the **Intake** (SKILL.md): clarify an underspecified
request (*where* / *which* feature), and on a first integration ask the user for
their integration key (`apiKey`). After a first integration, offer to
verify it runs (see **Verify a first integration** in SKILL.md).

## Add stories (first-time integration)

1. **Install:** `npm install @inappstory/react-native-sdk` (or yarn).
2. **iOS:** Podfile `use_frameworks! :linkage => :static`, then `pod install`.
3. **Android native:**
   - `build.gradle`: `minSdkVersion = 23`, compile/target 34.
   - `MainApplication.onCreate`: `InAppStory.initSDK(this as Application)` before
     `loadReactNative(this)`.
   - `MainActivity` extends `InAppStoryActivity`.
   - `AndroidManifest.xml`: `android:enableOnBackInvokedCallback="true"`.
4. **JS side:** `const storyManager = await StoryManager.create({ apiKey })` and render the
   stories list component.
   → [how-to-get-started](https://docs.inappstory.com/sdk-guides/react-native/how-to-get-started),
   [stories-list](https://docs.inappstory.com/sdk-guides/react-native/stories-list)

## Feature entry points

- Programmatic reader close: `storyManager.closeReaders()` closes any active reader
  (stories, onboarding, IAM).
- In-App Messaging — needs the `InAppStoryActivity` + manifest back-button setup.
  → [in-app-messaging](https://docs.inappstory.com/sdk-guides/react-native/in-app-messaging)
- Targeted single requests: `showStoryWithTargeting(id, tags?, signal?, appearanceManager?)`
  and `showIAMByIdWithTargeting(id, onlyPreloaded?, tags?, signal?)` (1.2.0+).
  Existing `showStory` / `showIAMById` calls do not apply targeting. Per-request
  tags override current tags only for that request.
  → [story-manager](https://docs.inappstory.com/sdk-guides/react-native/story-manager)
- Customize reader, IAM, and banner loading colors with
  `appearanceManager.setLoadingPlaceholders(...)` (1.2.0+).
  → [appearance](https://docs.inappstory.com/sdk-guides/react-native/appearance)
- Games → [games](https://docs.inappstory.com/sdk-guides/react-native/games),
  Goods / product cart → [goods](https://docs.inappstory.com/sdk-guides/react-native/goods)
- Banners → [banners](https://docs.inappstory.com/sdk-guides/react-native/banners),
  Call To Action → [call-to-action](https://docs.inappstory.com/sdk-guides/react-native/call-to-action)
- Product cart → configure the product-cart handlers on the manager; handlers
  may be synchronous or async and return the result expected by the story. In 1.2.1+,
  non-empty `Error.message` and rejected string messages are passed to the cart UI.
  → [product-cart](https://docs.inappstory.com/sdk-guides/react-native/product-cart),
  [story-manager](https://docs.inappstory.com/sdk-guides/react-native/story-manager)

## CodePush / OTA: keep version targeting working

Override native app version in the config so story targeting-by-version survives OTA:
```ts
const config: StoryManagerConfig = { apiKey, appVersion: { version: '3.0.0', build: 777 } };
```

## Personalize & switch user

- Tags / user via `StoryManagerConfig` and the manager API. Limit tags to max 100 items.
- Toggle statistics dynamically without re-init: `storyManager.setSendStatistics(enabled)`.
→ [tags](https://docs.inappstory.com/sdk-guides/react-native/tags),
[user-settings](https://docs.inappstory.com/sdk-guides/react-native/user-settings)
