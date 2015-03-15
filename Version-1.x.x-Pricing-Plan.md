# Server Pricing
## General Info
* Region : Tokyo
* 한국 기타 클라우드 서비스에 비해 오랜 서비스 제공기간 및 다방면의 서비스 동시 제공
* 학습 비용이 없다, CTO(이종범) 8개월 이상 서비스 운영 경험 유 (평균 15 인스턴스, VPC & 로드 밸런싱 & 오토 스케일링)
* 사용량 및 서비스 스펙에 따라 다양한 가격 책정이 가능하여, 사실상 계획상의 가변성 내포

## Free Tier
* n개월 까지 [Free Tier](http://aws.amazon.com/ko/free/) 이용
* 최대 1년 간 아래 항목을 지원
  * EC2 t2.micro 제공
  * S3 5GB 제공 (GET 20,000 / PUT 2,000)
  * RDS AZ micro 제공 (20GB Storage / 20GB Backup / 10,000,000 I/O)
  * SES 62,000개 제공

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
* VPC
  * 연결 시간당 $0.048
  * 매월 KRW 40,608
  * 현재 사용 여부를 검토하고 있지 않아 가격에 포함하지 않음
* SES
  * 마케팅 예산 및 계획에 따라 개수를 할당하여 추후 별도 책정
* Elastic Load Balancing
  * 연결 시간당 $0.027
  * 처리한 GB 당 $0.008
  * 매월 1TB 처리 기준 KRW 22,842 + 9,024 = 31,866
* Amazon Route 53 (DNS)
  * 25개 호스팅 영역, 월별 영역당 $0.50
  * 월별 첫 10억 쿼리, 쿼리 1백만 개당 $0.400
  * 측정 기준이 모호하므로, 예비비로 처리
* Total
  * KRW 1,079,654
  * 환율 변동 및 예비비 감안 1,300,000 책정하는 것을 추천
  * 경험에 따른 추정으로, 동시접속 1,000 & 누적 회원 200,000의 경우 까지 위 스펙으로 서비스 제공
  * 지속적 최적화를 통해 비용을 감소 고려
  * 그러나 빠른 서비스 확장 및 안정적 서비스 제공과 비용 절감 중 무엇을 택할지는 비즈니스 결정의 몫

# Resources Pricing
## Dev Tools & Hardware (1인 기준)
### List
* PHPStorm (or IntelliJ)
  * Annual License $200 (or $500)
* MacBook Pro
  * 15 Inch, 2.2GHz Core i7, 16GB Memory, 256 SSD
  * KRW 2,390,000
* 27 Inch Monitor
  * KRW 300,000
* 기타 개발 툴은 개발자 연봉 혹은 예비비 내에서 해결하도록 하고, 추후 예산 확보시 제공하도록
* 참고: 디자이너를 위한 리소스는 제외되어 있음 (NAS 등)
* 참고: 시리즈 A 이후의 회사의 일반적인 제공 비용은 KRW 2,000,000~3,000,000

### Total Estimation
* KRW 2,915,600 on each person

## Dev Tools for Team
### List
* Atlassian JIRA (or YouTrack)
  * Issue Tracking 즉 개발팀 업무 진행을 위한 툴로, 현재는 불필요하나 Starter Pack을 써 보는 것은 나쁘지 않음
  * 단 가급적 Account를 10개 이내로 유지하여 과다 지출을 방지
  * JIRA 기준 $10 for 10 Users (Starter Package) / $1,200 for 25 Users
* Wiki (Atlassian Confluence)
  * $10 for 10 Users / $1,200 for 25 Users
  * 마찬가지로 개발팀 인원에 따라 제공하며, 문서화 방안은 Github 등을 사용해도 무방
* Git Remote Repository (GitLab or Github Enterprise)
  * Github Bronze(10 private repository) 기준 $25 / month
  * Bitbucket(5 Users Free) 사용해도 무방

### Total Estimation
* KRW 50,760 / month

## IT Resource for Company
### 내부 네트워크 비용
* 추후 산정

### Google Apps Email
* 사용자당 매월 5 달러 ([링크](https://www.google.com/work/apps/business/pricing.html))

### Zendesk (or 국내 CS 툴)
* 추후 산정

## 연봉
* 회사 내규 혹은 협의에 따름

## 복지
* 개발 서적 지원비
  * 월 1~3권 혹은 KRW 50,000~100,000 내외
  * 추후 예산 확보시 제공되어도 좋음
  * 마찬가지로 개발자 개인 비용 내에서 해결해도 되는 사항