# Flutter IAS — task playbooks

Recipes across pages. Plugin `inappstory_plugin` (0.x). Verify the version in
`pubspec.yaml`; read [pitfalls](pitfalls.md) alongside — the native Android setup
is the usual failure point.

Before any recipe, run the **Intake** (SKILL.md): clarify an underspecified
request (*where* / *which* feature), and on a first integration ask the user for
their integration key (`apiKey`). After a first integration, offer to
verify it runs (see **Verify a first integration** in SKILL.md).

## Add a stories feed (first-time integration)

1. **Add the dep:** `flutter pub add inappstory_plugin` (or pin in `pubspec.yaml`).
2. **Android native (mandatory):**
   - `app/build.gradle`: `minSdkVersion = 23`, compile/target 34, and
     `manifestPlaceholders['applicationName'] = '<your Application class>'`.
   - In your `Application.onCreate()`: `InAppStoryPlugin.initSDK(this)`.
   - `MainActivity` extends `InAppStoryActivity` (not `FlutterActivity`).
3. **iOS native:** Flutter 0.12.0+ uses Swift Package Manager only for
   `inappstory_plugin`; CocoaPods support is removed. Flutter 3.44+ enables SPM
   by default. Other CocoaPods plugins can still coexist.
4. **Init (Dart, async):** `await InAppStoryPlugin().initWith('<apiKey>', '<userId>',
   locale:, cacheSize: CacheSize.medium)`.
5. **Show the feed:** put `FeedStoriesWidget(feed: '<feedId>')` in the tree, gated
   behind the init `Future` (e.g. `FutureBuilder`).
   → [how-to-get-started](https://docs.inappstory.com/sdk-guides/flutter/how-to-get-started),
   [feed-stories-widget](https://docs.inappstory.com/sdk-guides/flutter/feed-stories-widget)

## Show onboardings / single story / IAM / games (0.8.0+ / 0.11.0+)

All go through the `InAppStoryManager.instance` singleton:
- Onboardings: `InAppStoryManager.instance.showOnboardings(limit)`.
  → [onboardings](https://docs.inappstory.com/sdk-guides/flutter/onboardings)
- Single story: `showStory(storyId)` / `showStoryOnce(storyId)` (bypasses targeting),
  or `showStoryWithTargeting(storyId, tags: ...)` (0.11.0+) to evaluate targeting rules
  with optional request-specific tags.
  → [single-story](https://docs.inappstory.com/sdk-guides/flutter/single-story)
- In-App Messaging: `showIAMById(id)` / `showIAMByEvent(event)` / `preloadInAppMessages()`.
  In 0.11.0+, use `showIAMByIdWithTargeting(id, tags: ...)` or `showIAMByEventWithTargeting(event, tags: ...)`
  to evaluate targeting and pass request-specific tags. In 0.12.0+, `id` accepts
  an IAM alias; numeric strings remain message IDs. Requires the `InAppStoryActivity`
  back-button setup.
  → [in-app-messaging](https://docs.inappstory.com/sdk-guides/flutter/in-app-messaging)
- Games: `openGame(gameId)`, `closeGame()`, and `preloadGames()` (0.11.0+;
  `IASGamesHostApi` is removed).
  → [games](https://docs.inappstory.com/sdk-guides/flutter/games)

## Change user / appearance / placeholders

- Switch user: `InAppStoryManager.instance.changeUser('<newUserId>')`.
  → [in-app-story-manager](https://docs.inappstory.com/sdk-guides/flutter/in-app-story-manager),
  [user-settings](https://docs.inappstory.com/sdk-guides/flutter/user-settings)
- Appearance: `AppearanceManager.instance.…` (singleton since 0.4.0).
  → [appearance-manager](https://docs.inappstory.com/sdk-guides/flutter/appearance-manager)
- Global placeholders (0.11.0+): configure once globally via
  `AppearanceManager.instance.setStoriesPlaceholder(decoration: ...)` for story covers and
  `AppearanceManager.instance.setBannersPlaceholder(decoration: ...)` for banner content.
  → [appearance-manager](https://docs.inappstory.com/sdk-guides/flutter/appearance-manager),
  [list-placeholders](https://docs.inappstory.com/sdk-guides/flutter/list-placeholders)
- Android navigation bar color (0.11.0+):
  `AppearanceManager.instance.setNavBarColor(Colors.black, darkColor: Colors.black)`.

## Add banners (carousel, vertical list & grid)

- **Carousel:** `BannerPlace(placeId:, height:, placeDecoration: BannerPlaceDecoration(...), onBannerScroll: (i){…})`.
- **Vertical list (0.11.1+):** `BannerList(placeId:, height:, listDecoration: BannerListDecoration(...))` — scrolling viewport; set its height or constrain it through the parent.
- **Grid (0.11.0+):** `BannerGrid(placeId:, height:, columns: 3, gridDecoration: BannerGridDecoration(horizontalGap: 8, verticalGap: 8, cornerRadius: 16), onBannerPlaceLoaded: (size, widgetHeight){…})`. `columns` is available since 0.11.1 and defaults to two. The grid does not scroll internally; resize dynamically using `widgetHeight` or place it inside a scroll view.
- **Dismissed-banner callback (0.12.0+):** pass `onBannerHide: (bannerData) { … }`
  to `BannerPlace`, `BannerList`, or `BannerGrid`; `bannerData` may be `null` if
  the native SDK does not supply it.
- Do not wrap `BannerPlace` or `BannerGrid` in `Padding` (or similar): it can crop banners.
- Note: `BannerDecoration` and `BannerPlace.bannerDecoration` are deprecated in 0.11.0 (ignored). Use `AppearanceManager.instance.setBannersPlaceholder(...)`.
  → [banners](https://docs.inappstory.com/sdk-guides/flutter/banners)

## Update user tags

- Keep tags to letters, numbers, `_`, and `-`; maximum 100 tags in the list.
- `setTags` replaces the full list; `addTags` and `removeTags` update it.
- After changing tags, reload the `FeedStoriesController` so the feed reflects
  the new targeting.
  → [tags](https://docs.inappstory.com/sdk-guides/flutter/tags)
