For the first I want to warn you that it's not easy to make an extension from scratch. But it's not a problem: there are a lot of ready extensions in my repositories. All that you need is download them and change them a little.

| Imageboard Software | Extension Implementation | Comment |
| :-----------------: | :----------------------: | :-----: |
| Wakaba | [shanachan](/Mishiranu/DashchanExtensions/tree/shanachan) | Pure Wakaba |
| | [nowere](/Mishiranu/DashchanExtensions/tree/nowere) | Almost pure Wakaba |
| | [cirno](/Mishiranu/DashchanExtensions/tree/cirno) | Extended Wakaba |
| Kusaba | [chuckdfwk](/Mishiranu/DashchanExtensions/tree/chuckdfwk) | Almost pure Kusaba or its fork |
| | [chiochan](/Mishiranu/DashchanExtensions/tree/chiochan) | Extended Kusaba |
| | [nulleu](/Mishiranu/DashchanExtensions/tree/nulleu) | Instant-0chan |
| Tinyboard / vichan | [haruhichan](/Mishiranu/DashchanExtensions/tree/haruhichan) | With API |
| | [lainchan](/Mishiranu/DashchanExtensions/tree/lainchan) | With API |
| | [ponychan](/Mishiranu/DashchanExtensions/tree/ponychan) | Without API, extended Tinyboard |
| | [infinite](/Mishiranu/DashchanExtensions/tree/infinite) | Infinity fork |
| FoolFuuka | [desustorage](/Mishiranu/DashchanExtensions/tree/desustorage) | 4chan archive |

## Basics

Every chan extension must extend 4 classes: ChanConfiguration, ChanPerformer, ChanLocator and ChanMarkup.

ChanConfiguration used to determine what chan does: posting, deleting, loading captcha. It also used to store default names, board names and desctiptions.  
ChanPerformer used to handle requests: reading threads, sending posts.  
ChanLocator used to build URIs and determine the type of URIs.  
ChanMarkup used to handle markup buttons and posts text appearance.

These classes will be dynamically loaded by client application. This is how every chan extension works.

You must include [DashchanLibrary](https://github.com/Mishiranu/DashchanLibrary) API library to your project but not compile. You can add this library from jcenter using Gradle:

```
dependencies {
    provided 'com.github.mishiranu:dashchan.library:+'
}
```

### AndroidManifest.xml

There is an example of Android Manifest file:

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
	package="com.mishiranu.dashchan.chan.dvach"
	android:versionCode="1"
	android:versionName="1.8">
	
	<uses-sdk android:minSdkVersion="14" android:targetSdkVersion="23" />
	
	<uses-feature android:name="chan.extension" />
	
	<application android:icon="@drawable/ic_launcher" android:allowBackup="false" android:label="@string/text_app_name">
		
		<meta-data android:name="chan.extension.name" android:value="dvach" />
		<meta-data android:name="chan.extension.version" android:value="1" />
		<meta-data android:name="chan.extension.icon" android:resource="@drawable/ic_custom_dvach_white" />
		<meta-data android:name="chan.extension.source" android:value="https://raw.githubusercontent.com/Mishiranu/Dashchan/master/update/data.json" />
		<meta-data android:name="chan.extension.class.configuration" android:value=".DvachChanConfiguration" />
		<meta-data android:name="chan.extension.class.performer" android:value=".DvachChanPerformer" />
		<meta-data android:name="chan.extension.class.locator" android:value=".DvachChanLocator" />
		<meta-data android:name="chan.extension.class.markup" android:value=".DvachChanMarkup" />
		
		<activity android:name="chan.app.UriHandlerActivity" android:label="@string/text_activity_name"
		    android:theme="@android:style/Theme.NoDisplay">
			
			<intent-filter>
				<action android:name="android.intent.action.VIEW" />
				<category android:name="android.intent.category.DEFAULT" />
				<category android:name="android.intent.category.BROWSABLE" />
				<data android:scheme="http" />
				<data android:scheme="https" />
				<data android:host="2ch.hk" />
				<data android:host="2ch.pm" />
				<data android:host="2ch.cm" />
				<data android:host="2ch.re" />
				<data android:host="2ch.tf" />
				<data android:host="2ch.wf" />
				<data android:host="2ch.yt" />
				<data android:host="2-ch.so" />
			</intent-filter>
			
		</activity>
		
	</application>
	
</manifest>
```

Every extension must use `chan.extension` feature.

In application block you need to declare the following meta datas:

| Name | Value description |
| :--: | :---------------: |
| `chan.extension.name` | A short name of your extension (4-15 lowercase a-z chars) |
| `chan.extension.version` | API version |
| `chan.extension.icon` | 24dp x 24dp white icon identifier |
| `chan.extension.source` | JSON file URI containing updating data |
| `chan.extension.class.configuration` | ChanConfiguration implementation class name |
| `chan.extension.class.performer` | ChanPerformer implementation class name |
| `chan.extension.class.locator` | ChanLocator implementation class name |
| `chan.extension.class.markup` | ChanMarkup implementation class name |

Also your app may contain an activity. It's implemented in [DashchanStatic](https://github.com/Mishiranu/DashchanStatic) library. You can add this library from jcenter using Gradle:

```
dependencies {
    compile 'com.github.mishiranu:dashchan.static:+'
}
```

You just need to declare an activity with `chan.app.UriHandlerActivity` name and add all possible hosts/schemes to `intent-filter`.

### Chan Implementation

You can read a Javadoc that describes every `Chan*` class.

You also can use ready extensions as an example.

#### ChanConfiguration

[Javadoc](https://mishiranu.github.io/Dashchan/doc/reference/chan/content/ChanConfiguration.html).

In constuctor you can request features and apply static configuration.

You also need to implement some configuration getters (`obtain*` methods) to configure the client.

#### ChanLocator

[Javadoc](https://mishiranu.github.io/Dashchan/doc/reference/chan/content/ChanLocator.html).

The Javadoc describes what methods you must implements. Just do it.

#### ChanMarkup

[Javadoc](https://mishiranu.github.io/Dashchan/doc/reference/chan/content/ChanMarkup.html).

This class tells the client how to handle post markup. You can make text bold, italic, spoiled, etc.

If your extensions supports posting, you also must provide `CommentEditor` instance.

#### ChanPerformer

[Javadoc](https://mishiranu.github.io/Dashchan/doc/reference/chan/content/ChanPerformer.html).

This is the hardest part to implement. Every method of this class called by the client to perform requests to the server and handle response.

Read the Javadoc to understand what methods, when and how you must implement.