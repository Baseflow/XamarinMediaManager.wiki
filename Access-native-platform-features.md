## Platform specific features

|Feature|Android|iOS, Mac, tvOS|UWP|Tizen|WPF
| ------------------- | :-----------: | :------------------: | :------------------: |:------------------: |:------------------: |
|Audio|✓|✓|✓|✓|✓|
|Video|✓|✓|✓|✓|✓|
|Queue|✓|✓|✓|✓|✓|
|Notifications|✓|✓|✓|✓|✓|
|Volume|✓|✓|✓|✓|✓|
|Media Extraction|✓|✓|✓|✓|✓|
|HLS|✓|✓|||
|DASH|✓||||
|SmoothStreaming|✓||||
|ChromeCast|✓||||
|Airplay||✓|||
|Xamarin.Forms|✓|✓|✓||✓|

You can also directly access the native platform implementation if you need it!
```csharp
//Android
CrossMediaManager.Android.*
//iOS, MacOS or tvOS
CrossMediaManager.Apple.*
//UWP
CrossMediaManager.Windows.*
//Tizen
CrossMediaManager.Tizen.*
//WPF
CrossMediaManager.Wpf.*