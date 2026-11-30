# TilismTechnologies Android Chat SDK

A ready-made customer chat for Android apps: your users chat with your agents (and chatbot) from
inside your app, and get push notifications for new messages.

- Text, images, videos, voice notes, files, contacts and location messages
- Departments, chatbot flows, agent typing / read receipts, end-of-chat rating
- Broadcasts (offers, order updates, tables of details) in one-way departments, with an updates screen
- Look and features configured from the portal; colours can also be overridden in XML
- English and Urdu screens

Current version: **4.0.2** (see [What's new in 4.0.2](#whats-new-in-402)). Version 4 talks to the
Chat SDK v2 API. Upgrading from 3.x? See [Migrating from 3.x](#migrating-from-3x).

## Contents

1. [Requirements](#requirements)
2. [Installation](#installation)
3. [Initialize the SDK](#1-initialize-the-sdk)
4. [Register the user](#2-register-the-user)
5. [Open the chat](#3-open-the-chat)
6. [Push notifications](#4-push-notifications)
7. [Log out](#5-log-out)
8. [Unread message count](#unread-message-count)
9. [Broadcasts](#broadcasts)
10. [Chat screen options](#chat-screen-options)
11. [Other methods](#other-methods)
12. [Customizing colours](#customizing-colours)
13. [What's new in 4.0.2](#whats-new-in-402)
14. [Migrating from 3.x](#migrating-from-3x)

## Requirements

- `minSdk` 26 or higher. The SDK is built with `compileSdk` 37 and Java 21.
- From the portal (**Channels → Chat SDK → App keys**): your channel's **Client ID** and
  **Channel Token**, and the **chat server URL** of your environment.
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/android/client) set
  up in your app, for push notifications. The SDK does not bring Firebase itself.
- Only if the channel has identity verification on: a backend endpoint that computes the
  `userHash` (see [Register the user](#2-register-the-user)).

## Installation

### Option 1: JitPack (recommended)

1. Add the access token to `$HOME/.gradle/gradle.properties`:

    ```properties
    authToken=jp_p6dmteat0vu8e805pm7dl1k5c0
    ```

2. Add the JitPack repository in `settings.gradle`:

    ```gradle
    dependencyResolutionManagement {
        repositories {
            google()
            mavenCentral()
            maven {
                url "https://jitpack.io"
                credentials { username authToken }
            }
        }
    }
    ```

   Older projects that declare repositories in the project-level `build.gradle` put the same
   `maven { ... }` block in `allprojects { repositories { ... } }` instead.

3. Add the dependency to your app's `build.gradle`:

    ```gradle
    dependencies {
        implementation 'com.github.tilismsdk:tilismsdk-android:4.0.2'
    }
    ```

   All the SDK's own dependencies come with it.

### Option 2: Local AAR

1. Download the 4.0.2 AAR (and its sources jar) from
   [TilismTechnologies/AndroidSDKs](https://github.com/TilismTechnologies/AndroidSDKs/tree/main/ChatSDK) and copy
   them into your app's `libs` folder.
2. A local AAR does not bring its dependencies, so add them along with it in your app's
   `build.gradle`:

    ```gradle
    dependencies {
        implementation files('libs/chatsdk.aar')

        implementation 'androidx.core:core-ktx:1.19.1'
        implementation 'androidx.appcompat:appcompat:1.8.0'
        implementation 'androidx.constraintlayout:constraintlayout:2.2.2'
        implementation 'androidx.cardview:cardview:1.0.0'
        implementation 'androidx.recyclerview:recyclerview:1.4.0'
        implementation 'androidx.drawerlayout:drawerlayout:1.2.0'
        implementation 'androidx.exifinterface:exifinterface:1.4.2'
        implementation 'androidx.browser:browser:1.10.0'
        implementation 'androidx.lifecycle:lifecycle-process:2.11.1'
        implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.11.1'
        implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.11.1'
        implementation 'androidx.fragment:fragment-ktx:1.9.1'
        implementation 'androidx.activity:activity-ktx:1.13.0'
        implementation 'androidx.room:room-runtime:2.8.5'
        implementation 'androidx.media3:media3-transformer:1.11.1'
        implementation 'androidx.media3:media3-effect:1.11.1'
        implementation 'androidx.media3:media3-common:1.11.1'
        implementation 'com.google.android.material:material:1.14.0'
        implementation 'com.google.code.gson:gson:2.15.0'
        implementation 'com.squareup.retrofit2:retrofit:3.0.0'
        implementation 'com.squareup.retrofit2:converter-gson:3.0.0'
        implementation 'com.squareup.okhttp3:okhttp:5.5.1'
        implementation 'com.squareup.okhttp3:logging-interceptor:5.5.1'
        implementation 'pub.devrel:easypermissions:3.0.0'
        implementation 'com.burhanrashid52:photoeditor:3.1.1'
        implementation 'com.vanniktech:android-image-cropper:4.7.0'
        implementation 'com.facebook.fresco:fresco:3.9.0'
        implementation 'com.facebook.fresco:vito:3.9.0'
        implementation 'com.facebook.fresco:vito-view:3.9.0'
        implementation ('io.socket:socket.io-client:2.1.2') {
            exclude group: 'org.json', module: 'json'
        }
    }
    ```

   `chatsdk/build.gradle` is the source of truth for this list; it also lists the Fresco
   native modules the SDK leaves out to stay small.

### R8 / ProGuard

Nothing to add: the SDK ships its consumer rules, which R8 applies to your app automatically.

## Integration

### 1. Initialize the SDK

Build the client once, in your `Application.onCreate`:

```kotlin
class MyApplication : Application() {
    var tilismChat: TilismChat? = null

    override fun onCreate() {
        super.onCreate()
        tilismChat = TilismChat.Builder()
            .clientId("<YOUR_CLIENT_ID>")
            .channelToken("<YOUR_CHANNEL_TOKEN>")
            .serverUrl("<YOUR_SERVER_URL>")   // defaults to the staging server
            .context(this)
            .notificationIcon(R.drawable.ic_notification)
            .showMessageSnackbar(false)       // optional: in-app banner for new messages
            .build()

        tilismChat?.setHomeActivity(HomeActivity::class.java)
        tilismChat?.setGoogleApiKey(getString(R.string.maps_api_key)) // optional
    }
}
```

| Builder method | |
| --- | --- |
| `clientId(String)` | **Required.** From the portal's App keys. |
| `channelToken(String)` | **Required.** From the portal's App keys. |
| `context(Context)` | **Required.** Any context; the application context is kept. |
| `serverUrl(String)` | Chat server of your environment. Defaults to `TilismChat.DEFAULT_SERVER_URL` (**staging**), so set it for production. |
| `notificationIcon(Int)` | Small icon of chat notifications (white on transparent). Defaults to the app icon. |
| `showMessageSnackbar(Boolean)` | Shows an in-app banner for new messages while your app is open but the chat screen is not. Off by default. |

`build()` throws `IllegalStateException` when a required value is missing. The client is also
available anywhere through `TilismChat.getInstance()`.

`setGoogleApiKey` takes a Google Maps **Static API** key, used for the map preview of location
messages. Without it those messages show no map.

### 2. Register the user

Call `registerUser` when your user logs in, **and on every app start** while they are logged in.
It is cheap when the user already has a session. The chat cannot be opened before it succeeds.

```kotlin
tilismChat?.registerUser(
    profileId = user.id,              // required: your unique, stable id for the user, 1-50 chars
    name = user.name,
    mobileNumber = user.phone,
    email = user.email,
    fcmToken = fcmToken,              // optional, same as setPushToken()
    userHash = hashFromYourBackend,   // only with identity verification
    fields = mapOf("city" to "Lahore") // answers to pre-chat form fields, by fieldName
) { status ->
    if (status == TilismChat.STATUS_OK) {
        // ready: the chat can be opened
    } else {
        Log.w("Chat", "Chat SDK registration failed: $status")
    }
}
```

- `profileId` must be the same every time for the same user, or their chat history is not found.
  Registering a different `profileId` switches the SDK to that user.
- `name`, `mobileNumber` and `email` left `null` keep the values already saved on the server.
- The listener gets `"200"` (`TilismChat.STATUS_OK`) on success, otherwise an error message.
  Callbacks run on the main thread.
- `customerType` is ignored and only kept for compatibility; send extra data with `fields`.

**Identity verification.** When it is on for the channel, `registerUser` must get
`userHash = hex(HMAC_SHA256(identitySecret, profileId))`. Compute it **on your backend**; never put
the identity secret in the app.

**Pre-chat form.** If the channel has a pre-chat form, pass the answers in `fields`, keyed by each
field's `fieldName` (read them with `getChannelConfig`, see [Other methods](#other-methods)). The
SDK's own pre-chat form screen is switched off in this version, so the chat opens directly.

**Captcha.** If the channel requires a captcha for new users, set a `CaptchaProvider` that shows
your captcha and returns its token; the SDK ships no captcha widget:

```kotlin
tilismChat?.setCaptchaProvider { activity, captchaConfigJson, callback ->
    // show your captcha, then:
    callback(tokenOrNullIfCancelled)
}
```

### 3. Open the chat

```kotlin
tilismChat?.openConversation(
    context = this,          // your activity
    initialMsg = null,       // optional text to start a new chat with
    customData = null,       // optional string (e.g. JSON) sent with the user's first message
    department = null        // usually null, see below
)
```

What opens:

- the user's current chat, if they have one that has not ended (there is at most one);
- otherwise a new chat.

Don't show a department picker before the chat. Without a `department` the chat starts in the
channel's default department, and the company's chatbot finds the right department during the chat:
it asks "Which team do you need?" (one button per department) or picks it from what the user writes,
then hands the chat to that department's agents. A chat can change department while it is open.

Pass a `department` (from `getDepartments`) only when your app already knows it, e.g. from a
"Card help" screen: the new chat starts there and the chatbot won't change it.

The chat screen's header follows the chat as it goes:

- **Title:** the department the open chat is in. A chat not yet handed to a department shows the
  portal's header title (or the channel title); an ended chat shows the channel title. When the
  chatbot or an agent moves the chat to another department, the title changes right away.
- **Picture:** the bot's picture while the chatbot answers, then the agent's avatar once an agent
  has the chat. Ended chats and chats not yet routed show no picture.

When the channel is switched off in the portal, or has no two-way department, a message is shown
instead of the chat. If the user is not registered, a "chat not available" message is shown.

### 4. Push notifications

While your app is in the foreground the SDK receives messages over its real-time connection. When
the app goes to the background the connection is closed and new messages arrive as FCM pushes.

**a. Forward FCM tokens and messages** from your `FirebaseMessagingService`:

```kotlin
class MyFcmService : FirebaseMessagingService() {

    override fun onNewToken(token: String) {
        TilismChat.getInstance()?.setPushToken(token)
    }

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        // Title and text come from the push's data (title, body).
        val handled = TilismChat.getInstance()?.showFcmNotification(remoteMessage.data, this) ?: false
        if (!handled) {
            // not a chat message: handle your own pushes here
        }
    }
}
```

`setPushToken` can be called before `registerUser`; the token is sent once the user is logged in.
To pass the current token on login, get it with `FirebaseMessaging.getInstance().token`.

- Chat pushes are data-only, so `onMessageReceived` is called for them whether the app is in the
  foreground, in the background or closed:

  ```json
  { "data": { "type": "chat_message", "chatId": "173", "messageId": "20d69c72-…",
              "senderId": "amy@example.com", "title": "Amy", "body": "Your order has shipped" } }
  ```
- Each chat has one notification, like a messaging app: the sender's name and photo, each new
  message added to it. When the server allows it, it has a **Reply** box: the answer is sent
  without opening the app. A reply the server does not take is kept and sent again the next time
  the app is opened, if that chat is still open; otherwise it is dropped.
- Each broadcast has its own notification, with its image and up to 3 buttons (open a link,
  open the dialer, copy a code, open the message).
- Nothing to add to your manifest: the SDK declares the receivers and the activity the buttons use.
- `showFcmNotification` marks the message delivered as soon as the push arrives, and a tap marks
  the messages the notification showed read (`POST /sdk/v1/chats/{chatId}/receipts`). The tap
  receipt is sent by `openConversationFromNotification`, so call it as shown below.
- While the chat screen is open, no notification is shown.
- On Android 13+ ask for the `POST_NOTIFICATIONS` permission; without it no notification appears.

**b. Open the chat when a notification is tapped.** Notifications open the activity set with
`setHomeActivity` (your launcher activity if none is set). There:

```kotlin
class HomeActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // ...
        openChatIfFromNotification(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        openChatIfFromNotification(intent)
    }

    private fun openChatIfFromNotification(intent: Intent?) {
        val sdk = TilismChat.getInstance() ?: return
        if (sdk.isTelloNotificationIntent(intent)) {
            sdk.openConversationFromNotification(this, loggedInProfileId, sdk.notificationChatId(intent))
        }
    }
}
```

If the app was closed, `openConversationFromNotification` registers the user first (with a progress
dialog) and then opens the chat.

### 5. Log out

When your user logs out, log them out of the chat too. This ends the session and removes the
device's push token:

```kotlin
tilismChat?.logout { /* done */ }
```

Their messages stay on the device and are shown again when the same user signs back in. Messages
are deleted only when the user taps **Clear previous chat** in the chat screen, or when a
different user is registered on the device.

## Unread message count

To show a badge on your chat button, set a `UnreadCountListener`. It is called right away with
the current counts and again whenever they change, on the main thread:

```kotlin
tilismChat?.setUnreadCountListener(object : UnreadCountListener {
    override fun onTotalUnreadCountChanged(count: Int) {
        badge.isVisible = count > 0
        badge.text = count.toString()
    }

    override fun onDepartmentUnreadCountsChanged(conversations: List<DepartmentConversation?>?) {
        // per department: it.department, it.conversation?.unreadCount
    }
})
```

Unread broadcasts are counted separately (they are not in `onTotalUnreadCountChanged`); override
`onBroadcastUnreadCountChanged(count)` for a badge on your "Updates" button.

The listener is held in memory: set it in your activity and remove it (`setUnreadCountListener(null)`)
when the activity is destroyed.

## Broadcasts

A company can send a **broadcast** (an offer, an order update, a table of order details) to many
users at once. It lands in a **one-way department** (`Department.isOneWay()`): users read it but
can't reply, and there is no chat.

The SDK syncs broadcasts whenever its connection opens (app in the foreground, user registered),
receives new ones live, sends delivered / read receipts and hides expired messages. Broadcasts are
held in memory only: after an app start they are fetched again.

**Show the SDK's updates screen.** It uses the chat screen's header (department name, "Official
updates") and shows each message as a template card: image / video / document or text header,
body (cut at 6 lines with "… Read more", which expands it for good), label/value table (View all
over 6 rows), footer, the time, and URL / call / copy-code buttons. Values filled into the template
are shown in bold. Cards are grouped by day, with "N new messages" above the first unread one. A card is marked read
once half of it has been on screen for a second. Each card is laid out right to left (in Nastaliq)
when its text is Urdu, even if your app sets `android:supportsRtl="false"`. The colours are
`broadcast_*_sdk` in the SDK's `colors.xml`; override them in your app to restyle. Buttons and links
use the portal's send button colour when it reads well on white. A "Powered by" bar with the Tilism
logo sits at the bottom of the screen.

```kotlin
tilismChat?.openBroadcasts(context)              // every one-way department
tilismChat?.openBroadcasts(context, department)  // one department, from getDepartments
tilismChat?.setBroadcastActionListener { messageId, type, value ->
    // a tapped URL / PHONE_NUMBER / COPY_CODE button or link, for your analytics
}
tilismChat?.openBroadcastPreview(context, broadcasts)  // given messages, no server (design checks)
```

**Updates (bell) button in your app:** call `openBroadcastDepartments`. With one one-way department
it opens its updates screen; with several it shows a dialog listing them, each with its unread
count. Badge the button with `broadcastUnreadCount` / `onBroadcastUnreadCountChanged` (the sum over
all of them), and show it only while `isBroadcastAvailable` and a department from `getDepartments`
is one-way:

```kotlin
tilismChat?.getDepartments { departments ->
    bell.isVisible = tilismChat.isBroadcastAvailable && departments.any { it.isOneWay }
}
bell.setOnClickListener { tilismChat?.openBroadcastDepartments(activity) }
```

`openConversation` with a one-way department opens the same screen.

**Or render them yourself:**

```kotlin
tilismChat?.setBroadcastListener { broadcasts ->
    // every unexpired broadcast, oldest first; group by it.departmentId
}
tilismChat?.refreshBroadcasts { broadcasts -> /* fetched now, also without the connection */ }
tilismChat?.getBroadcasts(departmentId)          // what is held, no network call
tilismChat?.markBroadcastsRead(listOf(broadcast.id))  // when you showed them
```

Only `id`, `seq`, `broadcastId`, `departmentId`, `category`, `kind`, `sentAt` and `expiresAt` are
always set; show the other fields only when present. In the text fields (header text, body, table,
footer, button text) each value filled into the template is wrapped in asterisks, e.g.
`Hi *Ayesha*`: show it in bold without the asterisks, as the SDK's updates screen does. `isBroadcastAvailable` is `false` when
broadcasts are not set up for your channel: hide your entry point then.

**Push:** broadcast pushes (`data.type = "broadcast"`) go through `showFcmNotification` like chat
pushes, so nothing changes in your `FirebaseMessagingService`. A tapped broadcast notification is
opened by `openConversationFromNotification` (check `isTelloNotificationIntent` as before).

## Chat screen options

Set these on the client before calling `openConversation`:

| Property | Default | |
| --- | --- | --- |
| `showLargeSendButton` | `true` | A new or ended chat shows a large "send us a message" button; tapping it shows the input. `false` shows the input directly. |
| `showPreviousMessagesOnly` | `false` | Read-only chat: shows the history, hides the input. |
| `showBundledMsg` | `false` | How `initialMsg` starts a new chat: `true` puts it in the input for the user to edit and send; `false` sends it hidden in front of the user's first message. Only for channels whose chats start with the user's first message. |

And these methods:

```kotlin
tilismChat?.setLanguage(TilismChat.LANGUAGE_URDU)        // or LANGUAGE_ENGLISH (default)
tilismChat?.setHomeActivity(HomeActivity::class.java)        // opened by notifications
```

## Other methods

```kotlin
// Channel configuration from the portal: settings, pre-chat form fields, departments, availability
tilismChat?.getChannelConfig { config ->
    config?.preChatForm?.forEach { field -> Log.d("Chat", "${field.fieldName} required=${field.isRequired}") }
    val online = config?.availability?.agentsOnline
}

// The user's profile on the chat server
tilismChat?.getProfile { profile -> }
tilismChat?.updateProfile(name = "New name", email = null, mobileNumber = null) { profile -> }

// The departments with their conversations and unread counts (call off the main thread)
val list = tilismChat?.departmentConversations

// Told when a message is opened from an SDK notification
tilismChat?.setNotificationClickListener { chatId, messageId, senderId -> }
```

All callbacks run on the main thread. The full API reference is in the KDoc of `TilismChat`
(also bundled as the Javadoc jar).

## Customizing colours

Colours, text sizes and features (attachments, voice notes, edit / delete, location) are set per
channel in the portal and applied by the SDK when the chat opens.

The SDK's default colours can also be overridden by declaring colours of the same name in your
app's `res/values/colors.xml`:

```xml
<color name="toolbar_color">#E7EDF1</color>
<color name="toolbar_title_text_color">#000000</color>
<color name="outgoingMessageBubbleColor">#FBF39A</color>
<color name="outgoingMessageBubbleTextColor">#000000</color>
<color name="incomingMessageBubbleColor">#FDFDFC</color>
<color name="incomingMessageBubbleTextColor">#000000</color>
<color name="timeIncomingColor">#A9ACB6</color>
<color name="send_btn_color_sdk">#00CCAE</color>
<color name="indicator">#009688</color>
<color name="float_buttons">#009688</color>
```

Colours set in the portal take precedence over these.

## What's new in 4.0.2

- **Chats move between departments.** The SDK follows an open chat when the chatbot or an agent
  hands it to another department, and only the open chat's live messages are shown.
- **Live chat header.** The title follows the chat's department, and the header shows the bot's
  picture or the agent's avatar (see [Open the chat](#3-open-the-chat)).
- **Broadcast cards.** Template values in bold; "Read more" expands the body for good (no "Show
  less"); the "Promotion" and "Expires in …" chips and the table's Download CSV button are gone;
  "Powered by" now shows the Tilism logo.
- **Removed:** `showDepartmentListDialog` (it was ignored since 4.0.1), and the colours
  `broadcast_chip_bg_sdk`, `broadcast_expiring_bg_sdk` and `broadcast_expiring_text_sdk`. Drop any
  use or override of them.
- **Build:** `compileSdk` 37, and updated AndroidX, Media3, Material, OkHttp, Gson and Fresco
  dependencies (see [Local AAR](#option-2-local-aar) for the versions).

## Migrating from 3.x

The package changed from `com.tilismtech.tellotalksdk` to `com.tilismtech.chatsdk`: update your
imports (a project-wide replace of `com.tilismtech.tellotalksdk` with `com.tilismtech.chatsdk`
does it). Class names are unchanged.

Version 4.0.x also renamed several members:

| 3.x | 4.0.x |
| --- | --- |
| `Builder.setApplicationContext(context)` | `Builder.context(context)` |
| `Builder.showSnack(Boolean?)` | `Builder.showMessageSnackbar(Boolean)` |
| `Builder.accessKey(...)`, `projectToken(...)`, `CRYPTO_LIB_KEY(...)`, `CRYPTO_LIB_IV(...)` | `Builder.clientId(...)`, `channelToken(...)`, `serverUrl(...)`: new Chat SDK app keys from the portal |
| `updateFcmToken(token)` | `setPushToken(token)` |
| `setLocality(lang)` | `setLanguage(language)` with `LANGUAGE_ENGLISH` / `LANGUAGE_URDU` |
| `returnActivityName(String)` | `setHomeActivity(Class<out Activity>)` |
| `launchConversationFromNotification(...)` | `openConversationFromNotification(...)` |
| `getDepartmentList(listener)` | `getDepartments(listener)` |
| `setNotificationCLickedListener(onNotificationClickListener)` | `setNotificationClickListener(NotificationClickListener)` |
| `isInteractive` | removed |

Broadcasts are back in 4.x, through the v2 API: see [Broadcasts](#broadcasts). The Maven coordinates changed to
`com.github.tilismsdk:tilismsdk-android`.
