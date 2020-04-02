# How to test the VOD with the EasyST
{!toc}

## Run easyst client on TV
`[우식] EasyST 가 하나의 브랜드와 같은 의미이니 easyst 보다는 EasyST 로 통일하는게 좋을꺼 같습니다.`
`[우식] 상위 가이드에서는 TV Application 이라고 명명하고 있어서 통일 시킬 필요가 있어 보입니다.`

Turn on TV and searching the EasyST and download it in App store. You should login to download app. And run the EasyST and you get the 8-length pin in TV.
`[효진] Numbering 하는건 어떨까요? 또한 login 이 필요하다 등의 문구는 EasyST에서 로그인이 필요한 듯한 착각을 일으키니 굳이 안써도 될 것 같아요.`
```
[효진]
1. Turn on the TV
2. Download EasyST on the app store
3. Launch EasyST
4. Get the 8-digit pincode on the TV //다른 가이드에서는 8-digit 으로 표현하고 있으니 통일합시다.
```
![Run the EasyST][1]

## Connect web client
`[우식] 상위 가이드에서는 website 라고 명명하고 있어서 둘 중 하나로 통일시키는게 좋을듯합니다.`

[Open the web client](http://xxxxx) and insert the pin. Then the Disconnect label is chaneged to connecting label. After 1~3 seconds later, the label is to be connect. If you get a endless connecting please let us know. And if you enter a wrong pin, then you have see a error message.
`[효진] Then "Disconnect" label is changed to "Connecting" label.`
`[효진] Within 3 seconds, the label is shown as "Connected" label`
`[효진] If an endless "Connecting" label is blink, please let us know`
`[효진] In case you enter a wrong pin, you can see an error message`

![Connect the web client][2]

## Send the VOD url
On your web client, enter the bunny trailer url([http://media.w3.org/2010/05/bunny/trailer.mp4](http://media.w3.org/2010/05/bunny/trailer.mp4))  in the Streaming Information and click the send button. The tv client get url and confirm about switching. 
`[효진] The tv client get url and confirm about switching. 이 부분이 의미 전달이 잘 되지 않습니다. 어떤걸 switching 하는 건가요?!`

![Send the url from web client to TV client][3]

### VOD options
- General Tab
Select one of Streaming type in HTTP, Smooth Streaming, HLS and DASH. You can set the Live Reload and the UHD.
`[우식] Live Reload 가 Live Playback 으로 변경되어야 하는게 아닌가요..??`
`=> [효진] Live Reload, Live Playback 아니구 Live Streaming 아닌가요?`
`[효진] Select one of the Streaming Type among HTTP, Smooth Streaming, HLS or DASH`
`[효진] You can select the Live Streaming or the UHD`

![general tab][4]

- Subtitle Tab
If you want to test subtitle turn on the Subtitle option and set the path
`[효진] If you want to test the subtitle, turn on the subtitle option and set the path`
![subtitle tab][5]

- DRM Tab
You can test 4 types of DRM. PlayReady, PlayReady Gen., Verimatrix and Widevine.
![DRM tab][6]

## Log
In tv client, you have see the logs about error or input. Also you can check the log in detail on your web client.
`[효진] In tv client, you have see the logs about error or input. input이 어떤 의미로 쓰인 건지 잘 모르겠어요`
![web client log][7]

## Error Popup
Sometimes you can face the error popup. Check errors deeply in the 1.9 AVPlayError of [AVPlay API]
`[우식] 에러팝업 을 보여주기 위한 gif 의 컨텐츠를  bunny 로 쓰는게 어떨까요..?? `
`url 에 test 가 너무 많이 보이는게 좀 걸리네요 ^^;;;;`
`[효진] For more error details, you can refer the 1.9 AVPlayError of [AVPlay API]`
(https://developer.samsung.com/SmartTV/develop/api-references/samsung-product-api-references/avplay-api.html).
![error popup in tv client][8]


  [1]: /media/4490/tv-client-0327.gif
  [2]: /media/4491/web-client-0327.gif
  [3]: /media/4502/tv-client-send-url.gif
  [4]: /media/4500/general.jpg
  [5]: /media/4501/subtitle.jpg
  [6]: /media/4499/drm.jpg
  [7]: /media/4503/client-log.gif
  [8]: /media/4504/tv-client-error-popup.gif