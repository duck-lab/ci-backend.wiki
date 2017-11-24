# 通用扫码签到

<img width="450" alt="cki-qr-general-check-in" src="https://user-images.githubusercontent.com/2676686/33204738-70902a30-d13f-11e7-91a2-01a9b4815ce2.png">

```
# QR_CODE_GENERAL_REGIST()

participant User

participant API

opt [ User ]
  User->API:login
  API-->User:token
end
User->User: scan QR code
User->API: POST /event/:id/regist?token=XXX
alt [ Has Token ]
  API->API: Fetch User Info
  API->API: Fetch Event Info
  API->API: Regist user to event
  API-->USER: [success]Registed code
else [ No Token]
  API-->User: Request to identify
  opt [Mobile Verify]
    User->API: submit form
    API->API: verify mobile
    API->API: Registe event
    API-->User: Event registed code
  end
  opt [Register User]
    User->API: submit form
    API->API: create user
    API-->User: token
  end
  opt [Login]
    User->API: submit form
    API->API: verify user
    API-->User: token
  end
end
```