# Unity Networking Basics

* [Example Server](https://glitch.com/~atlas-workshop-server)
* [Example Unity Project](https://github.com/scottgarner/AtlasUnityExamples)

---

## Hello, I'm Scott Garner


I am a multidisciplinary artist working to unite technical, design and craft skills into a cohesive creative voice.

---

## Why Networking?

* Download assets into your app.
* Access remote services and APIs.
* Create mult-user interactive experiences.
* And so on and on...

---

## Two Broad Categories

Networking is a huge topic, but today we'll talk about web-based communication in two broad categories.

---

### One-Time Queries

* Downloading text or configuration data.
* Downloading assets (textures, audio, etc.)
* Accessing third-party APIs and Webhooks.

---

### Persistent Connections

* Real-time data feeds.
* Real-time remote control.
* Multi-user interactive experiences.

---

## One-Time Queries

Essentially using Unity to act like a web browser.

---

### UnityWebRequest and Friends

* Static hosting with [Glitch](https://glitch.com/), [GitHub Pages](https://pages.github.com/), etc.
* [Download text](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html).
* [Download and play audio](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequestMultimedia.html).
* [Download and display textures](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequestTexture.html).

---

### More Advanced Requests

* Simple polling with a [coroutine](https://docs.unity3d.com/Manual/Coroutines.html).
* Download and [parse JSON](https://docs.unity3d.com/ScriptReference/JsonUtility.FromJson.html).
* [Put](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.Put.html) / [Post](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.Post.html) data to a server.
* Triggering webhooks. (e.g. [IFTTT](https://ifttt.com/maker_webhooks))

---

## Persistent Connections

There are many ways to communicate over a network, but websockets are among the easiest and most portable.

---

### Types of Multi-User Experiences

* One to one.
* One to many.
* Many to one.
* Many to many.

---

### Many Options for Networking

* Ready-made options.
    * [First-party options are currently in flux](https://docs.unity3d.com/Manual/UNet.html).
    * [Many third-party options](https://blogs.unity3d.com/2020/09/08/choosing-the-right-netcode-for-your-game/).
* Simple websocket client/server.

---

## WebSocket Basics

* Simple server on [Glitch](https://glitch.com/).
* Simple Unity client with .Net.

---

## Packet considerations.
  * [JSON](https://docs.unity3d.com/ScriptReference/JsonUtility.html) is easy, but inefficient.
  * Tools like [protobuf](https://github.com/protocolbuffers/protobuf) are robust, but complex.
  * [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter?view=net-5.0) can help with decoding custom packets.
---