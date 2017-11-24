# 用户签到

* 客户端(CD)：小程序，网页端，客户端
* 组织端(OD)：小程序，网页端，客户端
* API：服务端

## 扫固定码签到 [FIXED-QR-CODE]

使用场景： 提前注册的场景 | 无限制参加的场景(统计用)

<img width="600" alt="cki-fixed-qr-code" src="https://user-images.githubusercontent.com/2676686/33216183-b99f7734-d16d-11e7-9724-8c204fb5a512.png">

```
# FIXED_QR_CODE

participant "Client" as CD
participant "Organizer" as OD
participant API

OD->API: GET /event/:id/qrcode?token=xxx
API-->OD: QR Code(info)

CD->CD: Scan QR code

alt [ By Account ]
  CD->API:login
  API-->CD:token
  CD->API: POST /register?token=xxx {uid:xxx, eid:xxx}
  API->API: Fetch User Info
  API->API: Fetch Event Info
else [ By Mobile ]
  CD->API: POST /register?token=xxx {mobile:xxx, code:xxx, eid:xxx}
  API->API: Verify Mobile
end

API->API: Regist user to event

API-->CD: 200 {redirect, registCode}
```
