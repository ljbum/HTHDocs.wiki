# Process Overview
* OAuth를 이용한 API 서버 구동 전까지 일부 기능은 Controller에서 처리

## /home
* Version 1.0.0에서 프로모션 페이지로 활용

### Urls

#### POST : /createAction
  
<br />

## /login
* Facebook OAuth 도입 검토

### Urls

#### POST : /loginAction

<br />

## /
* 비로그인시 /profile로 redirect
* 쪽지 등 기본적인 Dashboard

<br />

## /profile
* Card UI 채택
* Controller & Api 혼용
* 기존 RethinkDB 설계에서 MySQL구조로 변경

### Urls

#### GET : /profile

#### GET : /profile/:user_id (low priority)

#### GET : /profile/create

#### POST : /api/v1/profile/create

#### POST : /api/v1/profile/update

#### POST : /api/v1/profile/delete

<br />

## /people

### Urls

#### GET : /people

#### GET : /people/:field_id

<br />

## /message

### Urls

#### GET : /message (or /user/message)

#### GET : /message/private/:user_id
* 상대 유저와의 메세지 송/수신 목록

#### GET : /message/:message_id
* message_id(int)

#### POST : /api/v1/message/create
* send message

#### POST : /api/v1/message/update
* change message status

#### POST : /api/v1/message/delete
* close message

<br />

## TODO

* [ ] 스키마 작성
* [ ] Index 체크 (From KorDB) (later)
* [ ] RethinkDB >> MySQL
* [ ] Routes 변경
* [ ] API 기본 작성

## TODO-later

* [ ] Docker
* [ ] MongoDB (or RethinkDB)

# Server setting
* Ubuntu 14.04 / Vagrant
```
MySQL 5.6
sudo apt-get install mysql-server-5.6

NodeJS 0.12
https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager
npm install -g n
n 0.12.0

Redis Server 2.8.4
sudo apt-get install redis-server
```

