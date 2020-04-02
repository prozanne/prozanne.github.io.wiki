![][1]

{!toc}

It provides users more convenient media test environment.
To test media content on TV, all you need is input media content information on EasyST website on your computer. 
`[효진] 문장 맨 앞에서 To를 사용할 때는 In order to 를 사용하는 것이 깔끔해보입니다.(길이가 길어보인다면 그냥 To로 써도 무관) input이 동사로 사용된 것이라면 inputting이 문법상 맞을 것 같아요.`
You don’t need to develop the application for testing media content.
`[효진] 사용자가 만들 테스팅용 새로운 앱을 지칭하므로 an application 이나 another application 으로 쓰는 것이 의미 전달에 좋을 것 같아요.`

![][6]

# EasyST Website
**Go to EasyST website :** [**https: developer.samsung.com/smarttv/easy-st**](developer.samsung.com/smarttv/easy-st)
`[효진] https:  => https://`

![][2]

**1. Pin Code**
* Enter the 8-digit code provided by EasyST TV application
* This code will be used to select which TV to test

**2. Streaming Information**
* Enter the content information such as URL and DRM ans so on.
`[효진] ans so on => and so on`
* You can see the options you selected.

**3. Streaming Options**
* General
   - Streaming Type 
     - HTTP / Smooth Streaming / HLS / DASH
     - The trickplay range supported depends on the streaming type.
`[효진] The supported range of the trickplay ~ 로 사용하는게 나을 것 같아요.`
        So, according to your selection, the trickplay range provided by the TV app is different.
`[효진] So, according to your selection, the range of the trickplay which is provided by the TV application would be different. 가 의미적으로 더 맞을 것 같아요.`
        Please refer to the [specification](https://developer.samsung.com/SmartTV/develop/specifications/general-specifications.html) and [avplay guide](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references/avplay-api.html) for the supported range.
   - Live Playback
     - If this option is turned on,  the TV app support  getting the duration of live streaming.
`[효진] support => supports, live streaming => the live streaming`
   - UHD
     - If this option is turned on, the resolution will be fixed to UHD.
`[효진] turned off 가 맞겠죠?`
`[우식] 해당 옵션은 엄밀히 말하면 Adative Streaming 컨텐츠의 최대 해상도가 UHD 일 경우 설정이`
`필요한 건데 너무 장황하겠죠...?? 혹시나 User 의 컨텐츠 해상도를 UHD 로 고정(변경) 해준다고`
`오해하진 않겠죠??`
* Subtitle
   - It provides external subtitle only.
* DRM
  - Playready / Playready Gen. / Verimatrix / Widevine
  - You need to enter the options required for each DRM.
`[효진] You need to enter the required options for each DRM`

**4. Log**
* Logs can be checked on the website and TV application

# EasyST TV Application
![][3]
**1. User Guide**
* EasyST provides a simple guide at the top of first scene.
`[효진] first scene => the first scene`

**2. Pin Code**
* Enter the 5-digit code provided by EasyST TV application
`[우식] 8자리 변경 된 부분 업데이트가 누락된거 같습니다.`

![][5]
**1. Streaming URL**
* You can check the streaming URL at the top of media player page.
`media player page => the media player page`

**2. Log**
* Logs can be checked on the website and TV application
`[효진] 두 군데 모두 볼 수 있음을 어필하기 위해 끝에 both를 붙여볼까요! Logs can be checked on the website and TV application both`

**3. Video Information**
* State
   - NONE / IDLE / READY / PLAYING / PAUSED
   - If you want getting more information of state, Please check [AVPlay Life-cycle](https://developer.samsung.com/smarttv/develop/guides/multimedia/media-playback/using-avplay.html).
`[효진] If you want getting => If you want to get more infromation of the state`
* Range
   - Start time and duration of live streaming.
* Duration
   - Duration of content.
* Time
   - Current Time of content.
`[우식] Current playback time of content 라고 해주는건 어떨까요..??`
* Subtitle
   -  Subtitles are shown.

**4. Video Controller**
* Async Play / Sync Play / Stop / Puase / Resume
   Seek To 10s / Trick Play / Jump FW 10s / Jump BW 10s
   Select Track / Display Mode / Subtitle On&OFF / Subtitle Sync
* It provides many fetures for media content test.
`[효진] It provides various features for testing the media content 이 의미적으로 좋지 않을까요?`
* You can check what to supplement in your service by checking error message that occur through various tests using the  video controller. 
`[효진] 어떤 의미인지 와닿지 않네요. Through the occurred error messages during various tests (using video controller), you can check what to supplement for your service. 이 의미가 맞나요?`


# Supported Platforms
EasyST is supported on 2017 and later Samsung Smart TVs.

# Related Link
Please check the following links to check the media spec of Samsung TV and AVPlay API detail spec.
* [SmartTV General Specification](https://developer.samsung.com/smarttv/develop/specifications/general-specifications.html)
* [SmartTV Video Specification](https://developer.samsung.com/smarttv/develop/specifications/media-specifications/2020-tv-video-specifications.html)
* [Multimedia Guide for AVPlay](https://developer.samsung.com/smarttv/develop/guides/multimedia/media-playback/using-avplay.html)
* [AVPlay API Guide](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references/avplay-api.html)


  [1]: /media/4487/easyst_title_2.png
  [2]: /media/4488/webpage_2.png
  [3]: /media/4506/main_with_8pin_2.png
  [4]: /media/4505/sd_tv_pincode.png
  [5]: /media/4489/sd_tv.png
  [6]: /media/4502/tv-client-send-url.gif