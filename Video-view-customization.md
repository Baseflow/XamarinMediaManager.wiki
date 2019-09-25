### Add Video Player to the UI

**The video view will automatically be attached to the player. If you have multiple video views and you want to hook it up yourself do:**

```csharp
CrossMediaManager.Current.MediaPlayer.AutoAttachVideoView = false;
```

**After that you can manually add the video view like this:**

For android we need a `VideoView` in the axml layout.
```xml
<mediamanager.platforms.android.video.VideoView
	android:id="@+id/your_videoview"
	android:layout_width="match_parent"
	android:layout_height="300dp" />
```

Then find the view in code:
```csharp
playerView = view.FindViewById<VideoView>(Resource.Id.your_videoview);
```

For iOS, MacOS or tvOS we need to add a `VideoView` either in code, or in a Xib or Storyboard.
```csharp
var playerView = new VideoView();
View.AddSubview(playerView);
```

Then for all platforms we have to add the player view to the `MediaPlayer`
```csharp
CrossMediaManager.Current.MediaPlayer.VideoView = playerView;
```