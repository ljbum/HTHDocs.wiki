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

Nginx 1.4.6
apt-get install -y nginx libpcre3 libpcre3-dev libssl-dev
wget http://zlib.net/zlib-1.2.8.tar.gz && tar xvzf zlib-1.2.8.tar.gz
wget http://nginx.org/download/nginx-1.4.6.tar.gz && tar xvzf nginx-1.4.6.tar.gz && cd nginx-1.4.6

./configure \
      --sbin-path=/usr/sbin/nginx \
      --conf-path=/etc/nginx/nginx.conf \
      --pid-path=/run/nginx.pid \
      --prefix=/etc/nginx \
      --with-http_ssl_module \
      --error-log-path=/var/log/nginx/error.log \
      --http-log-path=/var/log/nginx/access.log \
      --user=www-data \
      --group=www-data \
      --with-zlib=../zlib-1.2.8
 
 
make
make install
 
service nginx restart

server {
     listen 80;
     error_log /var/log/nginx/error_new.log;
     access_log /var/log/nginx/access_new.log;
     server_name contents-admin.memebox.com;

        location / {
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy_set_header X-NginX-Proxy true;

            proxy_pass http://127.0.0.1:3000/;
            proxy_redirect off;
        }

     gzip on;
     gzip_comp_level 2;
     gzip_proxied any;
     gzip_min_length 1000;
     gzip_disable     "MSIE [1-6]\.";
     gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript;
}
```

# Pricing
## Free Tier
* n개월 까지 [Free Tier](http://aws.amazon.com/ko/free/) 이용
* Provider region = Tokyo
* 최대 1년 간 아래 항목을 지원
  * EC2 t2.micro 제공
  * S3 5GB 제공 (GET 20,000 / PUT 2,000)
  * RDS AZ micro 제공 (20GB Storage / 20GB Backup / 10,000,000 I/O)
  * SES 62,000개 제공공

## After
* 2015.03.15 기준 환율 1,128
* AWS EC2
  * 2대의 m3.large (1 for Web Service  / 1 for API)
    * m3.large 기준 시간당 $0.203
    * vCPU 2, ECU 6.5, 7.5 GB Memory, 32GB SSD Storage
    * 750시간 기준 매월 KRW 171,738 x 2 = 343,476
  * 1대의 t2.small (for Test)
    * t2.small 기준 시간당 $0.040, 8GB EBS Magnetic 기준 월별 GB당 $0.080
    * vCPU 1, 2 GB Memory, 8GB Storage
    * 750시간 기준 매월 KRW 33,840 + 722 = 34,562
* AWS RDS
  * 최대 2대의 db.m3.medium (1 for Master / 1 for Slave)
    * db.m3.medium 기준 시간당 $0.120
    * vCPU 1, 3.75 GB Memory
    * 750시간 기준 매월 KRW 101,520 x 2 = 203,040
* AWS ElasticCache
  * 1대의 cache.m3.xlarge
    * cache.m3.xlarge 기준 시간당 $0.485
    * vCPU 4, 13.3 GB Memory
    * 750시간 기준 매월 KRW 410,310
* AWS S3
  * Storage 1TB 미만 $0.0330 GB 당
  * Output 1GB/월 초과시 0.140 GB 당
  * 측정 기준이 모호하여, 예비비로 매월 $50 할당, KRW 56,400
* Total
  * KRW 1,047,788
  * 환율 변동 및 예비비 감안 1,200,000 책정하는 것을 추천
  * 경험에 따른 추정으로, 동시접속 1,000 & 누적 회원 200,000의 경우 까지 위 스펙으로 서비스 제공
  * 지속적 최적화를 통해 비용을 감소하는 것이 옳으나, 빠른 서비스 확장 및 안정적 서비스 제공과 비용 절감 중 무엇을 택할지는 비즈니스 결정의 몫