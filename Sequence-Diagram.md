# 通用扫码签到

<img width="592" alt="cki-qr-general-check-in" src="https://user-images.githubusercontent.com/2676686/33209089-467a3078-d14f-11e7-8b12-d3e876bc208a.png">

```
# QR_CODE_GENERAL_REGIST()

participant User
participant "QR Device" as QRD
participant API

QRD->API: GET /event/:id/qrcode?token=xxx
API-->QRD: qr code
opt [ User ]
  User->API:login
  API-->User:token
end
User->User: scan QR code
User->API: POST /event/:id/regist?token=XXX

API->API: Fetch User Info
API->API: Fetch Event Info
API->API: Regist user to event
API-->USER: [success]Registed code

```

## 随机二维码


<img width="639" alt="cki-qe-independent-ckeck-in" src="https://user-images.githubusercontent.com/2676686/33209092-4a3e1238-d14f-11e7-9f92-d5853e4dc9df.png">

```
# QR_CODE_IDEPENDENT_REGIST()

participant User
participant "QR Device" as QRD
participant API

QRD->API: GET event/:id/random_qrcode?token=xxx
API-->QRD: qr code
opt [ User Login ]
  User->API:login
  API-->User:token
end
User->User: scan QR code
User->API: POST /event/:id/regist?token=XXX&code=xxx

API->API: Fetch User Info
API->API: Fetch Event Info
API->API: Regist user to event
API-->QRD: New QR code(socket)
API-->USER: [success]Registed code

```