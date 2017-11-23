
## User
User is the users of this system (include organizer and participant)

```
_id: string                 // uuid
password: string            // 密码，加密的密码
secretSalt: string          // 加密密码盐
mobile: string              // 手机号，当用户未注册时可使用手机号来验证身份（不会创建user）。
email: string               // Email
nickName: string            // 昵称
reanName: string            // 姓名
country: string             // 国家
province: string            // 省市
city: string                // 城市
address: string             // 地址
wechatOpenId: string        // openId
wechatUnionId: string       // unionId
isMobileVerified: boolean   // 手机号是否验证过
isEmailVerified: boolean    // 电子邮件是否验证过
```

## Organizer
Organizer is a mapping of users and events with roles

```
userId: string                // uid 也是 Organizer的 id
eventId: string               // eid
* role: string                // 角色 [`Admin`, `Manager`, `Viewer`] `管理员（增删改查）`， `维护理者(改查)`， `访问者`
```

## Event
Event is events that been created in this project

```
objectId: string                    // uuid
title: string                       // 标题，活动名称
repeatType: string                  // 重复， [`NONE`, `BY_DAY`, `BY_MONTH`] 不重复，每日，每周，每月
repeatConfig: [number]              // 重复的配置 [1,2,3]
startAt: date                       // 开始时间
endAt: date                         // 结束时间
country: string                     // 国家
province: string                    // 省市
city: string                        // 城市
address: string                     // 地址
organizer:{                         // 组织者信息
  name: string                      // 名称
  logo: string                      // logo地址
  contact: string                   // 联系电话
  email: string                     // 联系Email
  address: string                   // 组织者地址
  site: string                      // 组织者网站
}
limitParticipantAmount: number      // 限定人数
isRegisteredOnly: boolean           // 仅限定注册人员
checkInType: [string]               // 签到类型 [`QR_CODE_GENERAL`, `QR_CODE_INDEPENDENT`, `SCAN`] `通用二维码`，`独立二维码`, `扫描`
redirect: string                    // 重定向，签到成功后重定向地址
nestedEvents: [string]              // 子Event，项目中包含的子项目。
isAutoCheckIn: boolean              // 自动checkIn，子项目专用，当母项目checkIn之后，对应的子项目是否自动checkIn
```

## Sign
Sing is the mapping of user and events (checkedIned and non-checkIned)

```
id: string              // uuid
uid: string             // UserId
eid: string             // EventId
mobile: number          // MobileNo 当用户未注册的时候使用mobile进行关联
signcode: string        // 签到使用的二维码
isSigned: boolean       // 是否签到 默认位false，当有User和event的关联，且isSigned位false的时候，表示用户以注册(限制注册用户checkIn场景使用。)
```
