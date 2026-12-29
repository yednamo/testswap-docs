# Step-by-step guide for testers

> This guide is also on the site, with a table of contents and the same screenshots:
> https://testswap.yednamo.com/en/guide/tester. The text lives in the testswap-web repository
> (`web/src/guides/en/tester.md`); this is a copy.

How to find an app, join the testers group, install the app and get through 14 days. Short reference without
screenshots: [For testers](tester.md), [Rules and points](rules.md).

Do everything from the phone you will install the app on: links then open straight in Google Play.

## 1. Sign in

Open https://testswap.yednamo.com/en and press **“Sign in”**. Sign-in is via Google (Yednamo ID). Use the Google
account that is set up in Google Play on your phone: that is the account Google must see in the testers group.

Until you start your first test, the home page and the **“My tests”** tab show an app that needs testers,
with a **“Start testing”** button. To get such tips by email, turn on “Tips for
newcomers” in the settings.

## 2. Pick an app in the catalog

The **“Catalog”** tab. A card shows the category, the verification mode (“With SDK” or “Without SDK”), how many
points the test gives, the minimum Android version, the app languages and how many places are left. The filters at
the top help you choose, including “App language”: it shows apps in your language, apps without text and apps whose
languages are not set yet.


At the top, in a frame, are the apps of developers who test others themselves (3 or more apps by other people).
Below are those who test one or two, then the rest. In each block, the app that lacks the most testers comes first.

![App catalog](../images/en/catalog.jpg)

## 3. Press “Join the test”

On the app page read **“What to test”**, tick the two boxes (real device, honest feedback) and press **“Join the
test”**. The site remembers your time zone: test days are counted in it.

![App page](../images/en/app-join.jpg)

You can run up to 20 tests at a time, even as a newcomer. Your level
grows with every completed test and is shown on your profile. Some developers only accept testers who have completed
at least one test: newcomers see such apps in the catalog with a lock.

## 4. Join the Google testers group

After joining, the test page shows the **“How to get into the test”** block with steps.

![Steps on the test page](../images/en/test-steps.jpg)

**Step 1. Join the test’s Google Group.** Press **“Open”**: the group page on groups.google.com opens. If Google
asks you to sign in, use **the same account as in Google Play on the phone**. Press **“Join group”**; if a form
with mailing settings appears, just confirm. After joining, Google often says “You don’t have permission to
access this content”. That is fine: you are in the group, the conversations are just hidden. Go back to the
test page and press **“I joined the group”**: the developer sees that you are at this step.

![Google Group page: the “Join group” button and the access message (Ukrainian interface)](../images/google-group.jpg)

If the app uses an **email list** instead of a group, there is no step 1: the developer adds your email in Play
Console, and the test starts when they confirm access (you get an email). If there is no access for 7 days,
the participation closes without a penalty.

**Step 2. Accept the testing invitation on Google Play.** Press **“Open”**: the Google Play “Become a tester”
page opens. Press that button. Google picks up the group membership with a delay, sometimes up to an hour: if
the page says the app is unavailable or you have no access, wait and open the link again. **Do not download the
app from this page**: go back to the site and do step 3.

## 5. Install the app via your personal link

![Install step and check-in](../images/en/test-install.jpg)

**Step 3. Install the app from Google Play.** Press **“Open”** on the test page: this is your personal link with
a tag by which an app with the SDK recognizes that you installed it. Open it in Chrome on the phone, not inside
Telegram or another messenger. Google Play must use the same account that joined the group (avatar in the top
right corner). Press **“Install”** and open the app.

If Google Play says a server error occurred, wait up to an hour or clear the Google Play Store cache (Settings →
Apps → Google Play Store → Storage → Clear cache) and try again.

If the app was already on the phone or you installed it another way, press **“I installed the app, link it”**
on the test page, on that same phone: the app opens and receives your tag.

## 6. Open the app every day for 14 days

- **Without SDK**: open the app every day and press **“I opened the app today”** on the test page. The “Test
  days” strip shows checked, missed and today’s day.
- **With SDK**: the day is checked in automatically when you open the app (a real phone with Google Play is
  needed, emulators fail the check). There is no manual check-in button for such tests.

![Daily check-in](../images/en/test-checkin.jpg)

If the test started at 18:00 or later in your time zone, the first day is the next one. You can miss at most 2
days. If the app has not been opened by the end of day 3, the participation closes on its own and the spot goes
to someone else (a warning email comes on day 2). In the evening, if the day is not checked in yet, the site
reminds you by email or with a phone notification.

**Phone notifications.** On your phone, open **“Settings”** in Chrome (the menu with your name at the top), press
**“Turn on for this phone”**, then **“Allow”**. No separate app is needed. There you can also choose what to
receive (the 19:00 reminder, chat messages, tasks, test changes) and try it with **“Send a test one”**.
Notifications do not work on iPhone yet; emails still do.

**Tasks from the developer.** The developer may ask you to check something, for example a new version: a **“Task
from the developer”** card appears on the test page. Check it and press **“Done”** or **“There is a problem”** (then
describe what happened or add a photo). Only the developer sees your answer. If the developer accepts your answer (or
it is accepted automatically after 3 days), you get **+1 point** from the developer and **+1 point** from the site for
each task (the site bonus covers the first 3 tasks of a test). Task points arrive when the test ends. Tasks do not
affect whether the test itself counts.

## 7. Write feedback

From day 1 the test page has the **“Feedback”** form (at least 80 characters): what you liked, what you did not,
what broke, what was unclear. The developer uses it in Google’s questionnaire. Above the form is a private chat
with the developer for questions about installing or signing in (Ctrl+Enter sends). The chat does not replace
the feedback.

![Feedback and chat](../images/en/test-feedback.jpg)

The developer accepts the feedback or rejects it with an explanation; rejected feedback can be rewritten once.
Without a decision within 3 days it is accepted automatically.

**When to write.** You can write feedback at any time during the test. If there is none after day 14, you have 3 more days
(days 15–17), provided the app was opened on at least 7 days. You can change the feedback until the developer accepts it or
the test ends. If the feedback is already there, the test is settled right after day 14, so add your overall impressions
before that. If there is no feedback, the site reminds you by email or phone notification on the evening of day 15.

## 8. My tests and messages

At the top of the **“My tests”** tab is **“What to do today”**: a day you can no longer miss, an app that is not linked
yet, feedback, a developer’s question or task. The tab itself shows how many things there are. Below are running tests (day, whether today is checked in) and finished ones. The envelope in
the header opens **“Messages”**, conversations with developers; the number on the envelope is unread messages. One
person is one row; if you test several of their apps or they test yours, each app’s conversation is a tab at the top.

A developer may ask **“Are you still in the test?”**: a card appears on the test page. Press “Yes, I’m in the test”.
If you left the Google Play test after 14 days, answer “No” honestly, and when you join again (the links are in the
card), press “I’m back in the test”: Google counts 14 days from that day.

**Private chats.** “Messages” has two tabs: “Testing” and **“Private chats”**. To write to a person outside a test,
open their profile and press **“Write”**: they get a request, and the chat starts when they agree. In the “⋮” menu you
can pin a chat, turn off its notifications, give the person your own name or block them. Report an offensive message
with the flag next to it.

**Edit or delete a message.** Until your message has been read, there is a “⋯” button next to it with “Edit” and
“Delete”. Once it is read (✓✓), the button disappears. In the test chat and support, an email with the text usually goes
out 10–15 minutes after an unread message, and from then on the message can’t be changed. An answer to a developer’s
task can’t be edited or deleted.

**The bell** next to the chat list opens the email settings: emails about tests are on, the rest you turn on yourself.

![My tests](../images/en/my-tests.jpg)

![Messages](../images/en/messages.jpg)

## 9. After 14 days

The test counts if 14 days have passed, at most 2 were missed and there is feedback (in SDK mode, also at least
one confirmed install). You get **+10 points**, and **+2** for accepted feedback. Testers at the Reliable and Veteran
levels get another **+2** from the site for every full test. Points are needed to list your own app.

**Partial test.** If more than 2 days were missed but the app was opened on at least 7 days, you stayed in the test
and wrote feedback, you get **1 point for each checked-in day above 2** (7 days — 5 points, 11 days — 9), plus +2 for
accepted feedback. On your profile such a test counts as not completed.

**The developer closed the app early.** You get **1 point for each checked-in day** right away (up to 10). Then you have
3 days to write feedback: from 7 checked-in days, accepted feedback adds +2. With 12 checked-in days and feedback, the
test counts as fully completed. Such a closing does not affect your reputation.

Why no points just for staying in the group: for production access Google only requires testers to stay opted in to
the closed test for 14 days in a row. But TestSwap points are earned for using the app: otherwise the service would
turn into “join and forget”, and developers would not get real feedback.

**Do not leave the Google group and do not opt out of the test on Google Play** until the developer closes the
test: Google counts only those who stay in the test. We will email you when you can leave. You can uninstall the
app in the meantime. The “My tests” page shows next to each finished test whether you can leave yet. Once you have
left, press “I have left” on the test page and the mark disappears.

You can leave a test at any time with the button on the test page, but no points are awarded. If you
leave by the end of day 3 and before the first check-in, for example because the app does not install, the test does not
count as not completed in your profile. You can return to the same app once.

Questions: the [Support](https://testswap.yednamo.com/en/support) page in the site menu, in any language. If you cannot sign in, write to
support@yednamo.com. There is also a [Telegram group](https://t.me/testswap_yednamo).
