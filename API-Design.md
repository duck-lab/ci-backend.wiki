## User

#### GET /users/me
获取自己用户信息

#### GET /users/:uid
获取用户信息

#### POST /users
创建用户

#### PUT /users/:uid
更新或创建用户

#### PATCH /users/me
更新自己用户信息

#### PATCH /users/:uid
更新用户信息

#### DELETE /users/:uid
删除用户

## Organizer

#### GET /organizers
获取当前管理员低级别的所有管理员

#### GET /organizers/me
获取我当前所有管理的项目

#### POST /organizers
创建新的管理员

#### PUT /organizers/:id
更新或创建管理员

#### PATCH /organizers/:id
修改系统管理员

#### DELETE /organizers/:id
产出系统管理员

## EVENT

#### GET /events
获取活动/查询活动

#### GET /events/:id
获取活动详情

#### POST /events
创建活动

#### PUT /events/:id
创建或修改活动

#### PATCH /events/:id
修改活动

#### DELETE /events/:id
删除活动

## Sign

#### GET /signs
查询活动/用户的签到信息

#### GET /signs/:id
查询指定签到信息

#### POST /signs/
签到

#### PATCH /signs/:id
签到(用于仅限注册用户签到)

#### DELETE /signs/:id
取消签到信息



