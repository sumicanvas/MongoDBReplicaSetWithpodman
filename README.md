# MongoDBReplicaSetWithpodman
How to set up MongoDB ReplicaSet

---

# MongoDB Replica Set & API Testing 실습 (Podman 기반)

[cite_start]이 프로젝트는 **Podman**을 사용하여 **MongoDB Replica Set**을 구성하고, **Node.js**로 간단한 API를 빌드하여 고가용성(High Availability) 및 장애 조치(Failover)를 테스트하는 과정을 다룹니다. [cite: 1, 4, 11, 14]

## 1. 학습 목표
* [cite_start]MongoDB Replica Set 아키텍처 이해 [cite: 2, 4]
* [cite_start]Primary와 Secondary 간의 Failover(장애 조치) 동작 확인 [cite: 5]
* [cite_start]Node.js를 이용한 기본 CRUD API 구축 및 Postman 테스트 [cite: 5, 6, 7]

## 2. 사전 준비
[cite_start]Mac 환경에서 다음 도구들을 설치하고 초기화합니다. [cite: 10, 16, 17]

```bash
# 1. 필수 도구 설치 (Homebrew 사용)
[cite_start]brew install podman mongosh node [cite: 18, 20]

# 2. Podman 머신 초기화 및 시작
[cite_start]podman machine init [cite: 21, 23]
[cite_start]podman machine start [cite: 24]

# 3. 설치 확인
[cite_start]podman run hello-world [cite: 25, 27]
```

## 3. 실습 단계

### Step 1: MongoDB Replica Set 노드 실행
[cite_start]3개의 MongoDB 컨테이너를 실행하여 복제셋을 구성할 준비를 합니다. [cite: 28, 29]

```bash
[cite_start]podman run -d --name mongo1 -p 27017:27017 mongo --replSet rs0 [cite: 31]
[cite_start]podman run -d --name mongo2 -p 27018:27017 mongo --replSet rs0 [cite: 32]
[cite_start]podman run -d --name mongo3 -p 27019:27017 mongo --replSet rs0 [cite: 33]
```
> [cite_start]**[이곳에 `podman ps` 실행 결과 캡처 추가]** [cite: 36, 39, 40, 41]

### Step 2: Replica Set 초기화
[cite_start]첫 번째 노드에 접속하여 복제셋을 활성화합니다. [cite: 42, 43]

```javascript
// 노드 접속
[cite_start]mongosh mongodb://localhost:27017 [cite: 45]

// 복제셋 초기화 설정
rs.initiate({
  _id: "rs0",
  members: [
    {_id: 0, host: "host.containers.internal:27017"},
    {_id: 1, host: "host.containers.internal:27018"},
    {_id: 2, host: "host.containers.internal:27019"}
  ]
[cite_start]}) [cite: 48, 49, 50, 51, 52, 53, 55]
```
> [cite_start]**[이곳에 `rs.status()` 결과 중 PRIMARY/SECONDARY 상태 캡처 추가]** [cite: 56, 58, 61, 62, 63]

### Step 3: 샘플 데이터 삽입
[cite_start]테스트를 위한 데이터베이스와 문서를 생성합니다. [cite: 64, 65]

```javascript
[cite_start]use inventory [cite: 67]

db.products.insertMany([
  {name: "laptop", price: 1200},
  {name: "mouse", price: 25},
  {name: "keyboard", price: 70}
[cite_start]]) [cite: 70, 71, 72, 73]
```

### Step 4: Simple API 구축
[cite_start]Node.js와 Express를 사용하여 MongoDB 데이터를 조회하는 API를 만듭니다. [cite: 77, 85]

```bash
[cite_start]mkdir inventory-api && cd inventory-api [cite: 80, 81]
[cite_start]npm init -y [cite: 84]
[cite_start]npm install express mongodb [cite: 85]
```

[cite_start]`server.js` 파일을 생성하고 아래 코드를 작성한 뒤 실행합니다. [cite: 86, 88, 109]
> [cite_start]**[이곳에 API 서버 실행(`node server.js`) 캡처 추가]** [cite: 105, 109]

### Step 5: Postman 테스트
[cite_start]Postman에서 `GET http://localhost:3000/products` 요청을 보내 데이터가 잘 들어오는지 확인합니다. [cite: 110, 111, 114]
> [cite_start]**[이곳에 Postman 응답 결과 JSON 캡처 추가]** [cite: 115, 117, 119, 120, 121]

### Step 6: Failover 시뮬레이션
[cite_start]Primary 노드를 강제로 중단시켜 새로운 Primary가 선출되는지 확인합니다. [cite: 122, 123]

```bash
# Primary 노드 중단
[cite_start]podman stop mongo1 [cite: 125]

# 다른 노드에서 상태 확인
[cite_start]mongosh mongodb://localhost:27018 [cite: 128]
[cite_start]rs.status() [cite: 131]
```
* [cite_start]**결과:** 새로운 PRIMARY가 선출되며, 기존 API는 중단 없이 정상적으로 응답해야 합니다. [cite: 134, 135]

---

## 4. 실습 결과 (Outcome)
* [cite_start]MongoDB의 **고가용성(High Availability)** 원리 이해 [cite: 138]
* [cite_start]복제셋 아키텍처 및 API 연동 실습 완료 [cite: 139, 140]
* [cite_start]장애 발생 시 자동 복구(Failover) 동작 검증 [cite: 141]
