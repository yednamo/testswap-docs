# Step-by-step guide for developers

> This guide is also on the site, with a table of contents and the same screenshots:
> https://testswap.yednamo.com/en/guide/dev. The text lives in the testswap-web repository
> (`web/src/guides/en/dev.md`); this is a copy.

How to list an app on TestSwap, where to get the SDK and how to add it to your code. Short reference without
screenshots: [For developers](developer.md), [SDK](sdk.md), [Rules and points](rules.md).

The screenshots below show the English interface of the site (switch with the UK/EN selector in the header).

## 1. Sign in

Open https://testswap.yednamo.com/en and press **“Sign in”** in the top right corner. Sign-in is via Google
(Yednamo ID): pick an account and you are back on the site. One account works for every Yednamo service.

## 2. Prepare the closed test in Play Console

This happens on Google’s side, before or after listing on TestSwap.

1. In [Play Console](https://play.google.com/console) open the app → **Testing → Closed testing** and create a
   track if there is none yet.
2. Create a Google Group for testers: https://groups.google.com → **Create group**. In the privacy settings set
   **“Who can search for group”** to **“Anyone on the web”** and **“Who can join group”** to **“Anyone can join”**.
   A new group is hidden and invite-only by default, so without these changes testers can’t join. Conversations
   can be hidden. Note the group address, `name@googlegroups.com`.
3. In Play Console, on the closed testing page press **Manage track** → **Testers** tab → choose **Google Groups**,
   enter the group address and **Save changes**. You do not need the “Copy link” from there: TestSwap builds it
   from the package name.
4. Upload a build to the closed testing track and publish the release. Wait for Google’s review (usually up to a
   few days).
5. If the app has Google sign-in, add the SHA-1 of the **Google Play app signing key** (Play Console → Protected
   with Play → App signing) to Google Cloud, otherwise sign-in will not work for testers. Details in
   [For developers](developer.md#1-prepare-the-closed-test-in-play-console).

## 3. List the app on TestSwap

Open **“My apps”** in the top menu and press **“List an app”**.

![My apps](../images/en/dev-apps.jpg)

Fill in the form.

![Form: the app](../images/en/dev-new-1.jpg)

- **Name** — as on Google Play.
- **App icon** (optional) — best is the same 512 × 512 file you use in Play Console. Everyone sees it in the catalog;
  without an icon the site shows the first letters of the name.
- **Package (applicationId)** — exactly as in Play Console, for example `com.company.app`. It cannot be changed
  after listing: tester links are built from it.
- **Short description** — one or two sentences for the catalog card.
- **What to test** — specific scenarios (“create a note with a reminder and check the notification”). Without
  this, feedback will be generic.
- **Category** and **minimum Android version** — as in Play Console. SDK mode needs Android 8+.
- **App interface languages** — the languages the app can be used in (not the Google Play listing languages), or
  “No text”. Testers filter the catalog by language.

![Form: access and verification](../images/en/dev-new-2.jpg)

- **Access to the closed test**: choose **Google Group** and paste the group address or link from step 2. “Email
  list” means you add every tester’s email in Play Console by hand, and only then their test starts. No group yet?
  Choose “Email list” and press **“Create a group”**: the form shows the 4 steps. What you type is kept in your
  browser for up to 7 days, so you can open Google and come back. The email
  and the “Access granted” button are in the app dashboard and in your chat with the tester. Until someone starts
  testing, you can switch from the email list to Google Group: open “Edit”, choose the group and save. The tests of
  those who were waiting start at once, so add the group in Play Console first.
  As soon as you paste the link, TestSwap checks the group “as an outsider”: whether it’s visible and whether
  people can join without approval. If not, it says under the field what to change, and asks again before saving.
  After you fix the settings, we keep re-checking the group for a few minutes. The same check is in the app dashboard.
- **Participation check**: **With SDK** (the app confirms installs and days itself through Google Play
  Integrity, see section 5) or **Without SDK** (the tester checks in every day on the site). The
  participation check can be changed only while nobody has joined yet.

![Form: testers](../images/en/dev-new-3.jpg)

- **How many testers**: Google requires 12, we recommend 15 as a buffer. Each costs 12 points, charged only
  when the tester completes the test. You can list your first app with a zero balance: a debt down to −180
  points is allowed and is paid back by testing other apps.
- **Free the spot automatically** — a tester who has not opened the app within 3 days is removed on their own.
- Tick the confirmation about honest feedback review and press **“List”**.

## 4. The app dashboard

After listing, the dashboard opens. At the top three numbers: joined on the site, joined the group, opened the
app. Below, the **“Play Console setup”** panel with the group address to add to the tester list and the
**SDK app key** (`tsk_…`).

![App dashboard](../images/en/dev-app-top.jpg)

![Play Console setup and the SDK key](../images/en/dev-app-setup.jpg)

For SDK mode the **“Google Play Integrity”** panel follows. Until the keys are added, the app is not shown in
the catalog: a warning at the top of the page has two buttons, **Add the keys** and **Switch to “Without SDK”**.
Use the second one if the SDK is not built into your app.

![Play Integrity keys and showcase](../images/en/dev-app-keys-showcase.jpg)

Where to get the keys:

1. Play Console → your app → **Protected with Play** in the left menu → the **Play Integrity API** section →
   **Manage**. If the API is not enabled yet, press **Get started** there and link a Google Cloud project.
2. Scroll to **Classic requests**. **Response encryption** is “Managed by Google” at first: press **Change** and
   choose **“Manage and download my response encryption keys”**. The key file downloads automatically; later you
   can get it again with **Download keys**.
3. The downloaded file has two base64 lines: the **decryption key** and the **verification key**. Paste them into
   the matching fields on TestSwap and press **“Save keys”**.

The decryption key is stored encrypted and never shown again. More:
[SDK](sdk.md#1-play-integrity-keys) and
[Google’s documentation](https://developer.android.com/google/play/integrity/classic).

### How to move up in the catalog

Your place in the catalog depends on whether you test others. The card at the top of the **“My apps”** page shows
where your apps are now and what to do to move up.

- **3 or more tests of other people's apps**: the top block with a frame. We suggest these apps to newcomers first.
- **1–2 tests**: the middle block.
- **None**: the “Other apps” block at the bottom.

A test counts from your first check-in while you have missed no more than 2 days. A finished test counts for 30 more
days. If the developer removed you, the test also counts for 30 days; if they closed the app
early, it counts from 7 checked-in days.

## 5. SDK: where to get it and how to add it

The SDK is needed only for the **“With SDK”** mode. It is a small open-source library (MIT).

- Source and README: https://github.com/yednamo/testswap-sdk-android
- Ready builds are served by JitPack: https://jitpack.io/#yednamo/testswap-sdk-android (version list; “Get it”
  shows the Gradle lines).

![SDK repository on GitHub](../images/sdk-github.jpg)

![SDK versions on JitPack](../images/sdk-jitpack.jpg)

### Option 1 (recommended): Gradle dependency

`settings.gradle.kts` of the project — add the JitPack repository:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

`app/build.gradle.kts` — the dependency (current version on JitPack, now 0.3.0):

```kotlin
dependencies {
    implementation("com.github.yednamo:testswap-sdk-android:0.3.0")
}
```

### Option 2: download the AAR by hand

If your project cannot pull dependencies from JitPack, download the library file:

```
https://jitpack.io/com/github/yednamo/testswap-sdk-android/0.3.0/testswap-sdk-android-0.3.0.aar
```

Put it into `app/libs/` and reference it in `app/build.gradle.kts`:

```kotlin
dependencies {
    implementation(files("libs/testswap-sdk-android-0.3.0.aar"))
    implementation("com.android.installreferrer:installreferrer:2.2")
    implementation("com.google.android.play:integrity:1.6.0")
}
```

The two extra dependencies are needed because an AAR does not pull them in (via JitPack they come
automatically). The versions match `testswap/build.gradle.kts` in the SDK repository.

### The call in code

Create an `Application` class (or use the existing one) and call `TestSwap.init` with the app key from the
dashboard:

```kotlin
import android.app.Application
import com.yednamo.testswap.TestSwap

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        TestSwap.init(this, "tsk_...") // key from the “Play Console setup” panel
    }
}
```

Java:

```java
public class App extends Application {
    @Override public void onCreate() {
        super.onCreate();
        TestSwap.init(this, "tsk_...");
    }
}
```

Reference the class in `AndroidManifest.xml` if it was not there yet:

```xml
<application android:name=".App" ...>
```

Nothing else to add: the `INTERNET` permission and the `LinkActivity` for the “I installed the app, link it”
link are declared by the library itself. Minimum Android version: 8.0 (API 26).

Build a release with the SDK, upload it to closed testing and publish. For diagnostics `TestSwap.setDebug(true)`
writes verbose messages to Logcat (tag `TestSwap`).

### Checking it works

1. The dashboard must say “Keys added”.
2. Join your own test from another Google account (on another phone), install the app via the personal link from
   the test page and open it.
3. In the dashboard the tester row shows “App opened …, confirmed by Play Integrity”, and the Integrity panel shows
   the time of the last successful check. If the check failed, the reason is shown there.

In the first release after going to production, remove the dependency and the `TestSwap.init` call.

## 6. During the test

Above the funnel is the **“12 testers → 14 days” counter**: how many TestSwap testers are in the test now (opened
the app and didn’t leave) and the date when the 12th of them finishes their 14 days. Apply for production access
after that date: Play Console data updates with a delay. The counter can’t see testers who aren’t from TestSwap or
who left the group on Google, so check the total in Play Console. If it shows fewer people, press **“Ask ‘Are you
still in the test?’”**: testers get a notification and answer with one tap (at most once every 3 days; those who
confirmed in the last 7 days aren’t asked). Those who say they left aren’t counted; those who joined again start
14 days over for Google, and the counter counts them from the day they came back.

Lower in the dashboard, the tester list: step (joined, in the group, opened the app), days 1–14, check-in source,
feedback and counter marks (“hasn’t opened for N days in a row”, “14 days completed”, the answer to the request).
The list has groups: “Testing now”, “Completed the test”, “Finished without full points” (may leave the group, check
in Play Console), “Left the test on Google” and “Did not complete”. The last one is collapsed: press its title to
see who did not finish and why. They do not take up places in the test.

![Testers in the dashboard](../images/en/dev-app-testers.jpg)

- **Feedback** is on its own tab at the top of the app page. Feedback waiting for your decision comes first: press
  “Accept” or “Reject” with an explanation. Without a decision within 3 days it is accepted automatically; the exact
  deadline is shown below it. If you turned on phone notifications in the settings, you will be notified about new feedback.
- **Messages**: the button next to a tester opens a private chat (one person is one row on the “Messages” page, and
  conversations about different apps with them are tabs). All conversations are on the “Messages” page
  (the envelope in the header). You can edit or delete your own unread message with the “⋯” button next to it.
- **Tasks for testers**: the panel above the list. Write what to check (for example, after releasing a new version),
  tick “Ask for a screenshot” if you need one, and send. Everyone currently taking the test sees the task on the site,
  and those who turned on notifications also get it on their phone. Below you see who has done it, who has a problem and who has not answered. You can send
  one task a day. Each answer has an **“Accept”** button: the tester gets 1 point from you and 1 point from the site
  (the site bonus covers the first 3 tasks of a test) when they finish the test. Without your decision the answer is
  accepted automatically after 3 days. So do not ask for Google Play ratings or reviews: rewarding them breaks
  Google’s rules.
- **Partial test**: if a tester missed more than 2 days, a hint next to them shows what they can still earn. For a
  partial test (at least 7 checked-in days, feedback, did not leave) you pay 1 point for each checked-in day above 2
  instead of 10.
- **Experienced testers only**: a checkbox in the app settings. Then only testers who have completed at least one
  test can join; newcomers will see the app in the catalog with a lock. Recruiting may be slower.
- **Phone notifications**: “Settings” → “Turn on for this phone” (in Chrome on Android). You will get testers’
  messages and news about new testers.
- **Remove from test**: if a tester did not install the app. One who has already checked in can be removed only
  until day 3.
- **Pause** stops recruiting, running tests continue. **Close app** — only after Google has approved your
  application. Until then Google may ask you to keep testing, and after closing people leave the group.
  If some tests are still running, they stop: testers get 1 point for each checked-in day (up to 10) and have 3 days
  to write feedback, and you are charged the same. The site shows the exact amount before you confirm.

## 7. Google’s questionnaire

Once 12 testers have completed 14 days, Play Console offers a questionnaire about the test. The **“Draft answers
for Google”** button in the dashboard turns statistics, feedback and answers to tasks into draft answers
(Ukrainian or English): copy, review and add what you changed after the feedback. As soon as someone completes the
test, a reminder about the draft appears at the top of the app dashboard.

![Draft answers for Google](../images/en/dev-report.jpg)

## 8. After going to production

In the **“Showcase”** panel press **“Published on Google Play”**. The site opens the app’s Google Play page and,
if it exists, shows the app on the “Launched” page. While Google Play answers “not found”, the mark cannot be
set: wait an hour after the release and try again. The page is then rechecked daily.

Questions: the [Support](https://testswap.yednamo.com/en/support) page in the site menu, in any language. If you cannot sign in, write to
support@yednamo.com. There is also a [Telegram group](https://t.me/testswap_yednamo).
