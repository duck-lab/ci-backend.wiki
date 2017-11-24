# 用户签到

* 客户端(CD)：小程序，网页端，客户端
* 组织端(OD)：小程序，网页端，客户端
* API：服务端

## 扫固定码签到 [FIXED-QR-CODE]

使用场景： 提前注册(只需要到场认证)的场景 | 无限制参加的场景(统计用)

<img width="600" alt="cki-fixed-qr-code" src="https://user-images.githubusercontent.com/2676686/33216957-008f6ac0-d171-11e7-9a20-58bd2e82f1c6.png">

```
# FIXED_QR_CODE

participant "Client" as CD
participant "Organizer" as OD
participant API

OD->API: GET /event/:id/qrcode?token=xxx
API-->OD: QR Code(eid)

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

API-->CD: 200 {redirect, recoginzeCode}
```

## 扫固定码签到 [RANDOM-QR-CODE]

使用场景： 现场注册(一人一码，防止不到场注册)

<img width="701" alt="cki-random-qr-code" src="https://user-images.githubusercontent.com/2676686/33216958-0372c4e4-d171-11e7-87f4-b9b6d25bc003.png">

```
# RANDOM_QR_CODE

participant "Client" as CD
participant "Organizer" as OD
participant API

OD->API: GET /event/:id/qrcode?token=xxx
API-->OD: QR Code(eid, registCode)

CD->CD: Scan QR code

alt [ By Account ]
  CD->API:login
  API-->CD:token
  CD->API: POST /register?token=xxx {uid:xxx, eid:xxx, code:xxx}
  API->API: Fetch User Info
  API->API: Fetch Event Info
  API->API: Verify regist code
else [ By Mobile ]
  CD->API: POST /register?token=xxx {mobile:xxx, code:xxx, registCode:xxx,  eid:xxx}
  API->API: Verify Mobile
  API->API: Verify regist code
end

API->API: Regist user to event

API-->CD: 200 {redirect, recoginzeCode}
```

## 组织者扫用户码 [SCAN-BY-ORGANIZER]

使用场景： 组织者人工扫描用户二维码

<img width="555" alt="cki-scan-by-organizer" src="https://user-images.githubusercontent.com/2676686/33217976-7897518c-d175-11e7-9283-0a78cfb8713a.png">

```
# SCAN_BY_ORGANIZER

participant "Client" as CD
participant "Organizer" as OD
participant API

OD->OD: Open Scaner

CD->CD: Open Client

alt [ By Account ]
  CD->API:login
  API-->CD:token
  CD->CD: Open Event
  CD->API: GET /register/event/:eid?token=xxx 
  API->API: Fetch User Info
  API->API: Fetch Event Info
  API->API: Fetch/Create registe item
else [ By Mobile ]
  CD->CD: Get mobile code
  CD->API: GET /register/event/:eid?mobile=xxx&code=xxx
  API->API: Verify Mobile
  API->API: Verify regist code
  API->API: Fetch Event Info
  API->API: Fetch/Create registe item
end

API-->CD: QR Code(registerId)
OD->OD: Scan QR code
OD->API: PUT /register/:id/checkin

loop
 CD->API: GET /register/:id
end

API-->CD: 200 {redirect, recoginzeCode}
```