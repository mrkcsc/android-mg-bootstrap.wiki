#### [MG Anim](MG-Anim)

A lightweight set of animation utility classes to perform commonly needed android animations (for `Views`, not `Activities` or `Fragments`).

#### [MG Backgrounded](MG-Backgrounded)

A simple utility class that allows you to track when your android application has entered the background (this is not yet supported officially).  Exposes a back grounded `RxJava` stream and a blocking call.

#### [MG Delay](MG-Delay)

A very trivial wrapper over `RxJava` to quickly express a delayed callback or interval (similar to `setTimeout` or `setInterval` in `Javascript`

#### [MG Keyboard](MG-Keyboard)

A utility class that exposes useful keyboard information to the Application.  Allows you to open and close the keyboard programmatically, measure its height, and also enable view resizing in full screen `Activitys`.  In addition comes bundled with a map of common keyboard heights mapped to their identifier.

#### [MG Lifecycle](MG-Lifecycle)

A subclass over `Activities` and `Fragments` that handles common boilerplate operations and exposes additional convenience methods.

#### [MG Log](MG-Log)

A configurable logging utility.

#### [MG Preference](MG-Preference)

A powerful wrapper on top of androids `SharedPreferences` object [Android Settings](http://developer.android.com/guide/topics/ui/settings.html) which by default can only store primitive types.  Allows for persisting of arbitrary complex objects and adds a level of memory caching to them.

An RXJava utility class `MGPreferenceRx` is also presented that allows you to represent objects as persisted, observable, fetchable and publishable streams.

#### [MG Rest](MG-Rest)

A wrapper utility over the powerful [Retrofit](http://square.github.io/retrofit/) library that eliminates common boilerplate when setting up a `REST` client.

#### [MG Websocket](MG-Websocket)

A wrapper library on top of an android websocket client library [Java Websocket](http://java-websocket.org) that layers in RxJava observables for events and supports more fined tuned configuration options.