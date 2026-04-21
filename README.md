# MongoDBReplicaSetWithpodman
How to set up MongoDB ReplicaSet

---

# MongoDB Replica Set & API Testing 실습 (Podman 기반)

이 프로젝트는 **Podman**을 사용하여 **MongoDB Replica Set**을 구성하고, **Node.js**로 간단한 API를 빌드하여 고가용성(High Availability) 및 장애 조치(Failover)를 테스트하는 과정을 다룹니다. 

## 1. 학습 목표
* MongoDB Replica Set 아키텍처 이해
* <img width="467" height="390" alt="image" src="https://github.com/user-attachments/assets/11c2193b-647f-4d39-83e0-89a6986084b4" />

* Primary와 Secondary 간의 Failover(장애 조치) 동작 확인 
* Node.js를 이용한 기본 CRUD API 구축 및 Postman 테스트 

## 2. 사전 준비
Mac 환경에서 다음 도구들을 설치하고 초기화합니다. 

```bash
# 1. 필수 도구 설치 (Homebrew 사용)
# podman 과 mongo shell, Node.js 를 설치합니다.

brew install podman mongosh node 

# 2. Podman 머신 초기화 및 시작
podman machine init 
podman machine start

# 3. 설치 확인 :  podman 이 제대로 동작하는지 확인합니다. 확인 후 삭제 ( podman rm -f hello-world)
podman run hello-world 
```

## 3. 실습 단계

### Step 1: MongoDB Replica Set 노드 실행
3개의 MongoDB 컨테이너를 실행하여 Replica Set을 구성할 준비를 합니다. 
제 환경에서는 아래 명령어로 수행 시 컨테이너가 자꾸 죽는 현상이 발생해서 -platform linux/arm64, mongo:7.0 옵션과  bind_ip_all 옵션을 추가해서 수행했습니다. 
``` podman run -d --name mongo2 -p 27018:27017 mongo --replSet rs0 
```

```bash
podman run -d --name mongo2 --platform linux/arm64 -p 27117:27017 mongo:7.0 --replSet rs0 --bind_ip_all
podman run -d --name mongo2 --platform linux/arm64 -p 27118:27017 mongo:7.0 --replSet rs0 --bind_ip_all 
podman run -d --name mongo2 --platform linux/arm64 -p 27119:27017 mongo:7.0 --replSet rs0 --bind_ip_all
```
<img width="1033" height="346" alt="image" src="https://github.com/user-attachments/assets/4a842b80-1c5c-4e6a-94e5-194cbab4bbfd" />
<img width="1118" height="106" alt="image" src="https://github.com/user-attachments/assets/66f6afcb-f98a-4b49-8cba-ab84dd9a658b" />

```
# 정상적으로  running 되었는지 확인 
podman ps -a --filter name=mongo1 --format "{{.ID}} - {{.Names}} - {{.Status}}"
```


### Step 2: Replica Set 초기화
첫 번째 노드에 접속하여 복제셋을 활성화합니다. 

```javascript
// 노드 접속
mongosh mongodb://localhost:27017

// 복제셋 초기화 설정
rs.initiate({
  _id: "rs0",
  members: [
    {_id: 0, host: "host.containers.internal:27117"},
    {_id: 1, host: "host.containers.internal:27118"},
    {_id: 2, host: "host.containers.internal:27119"}
  ]
```
<img width="1050" height="936" alt="image" src="https://github.com/user-attachments/assets/1985c2b5-cbe9-4f55-958c-9c91e372b582" />

```
# 세컨더리 상태가 비정상이고 connection 문제가 있을 때는 아래 명령어로 각각의 컨테이너의 IP를 확인 후 그 IP 로 변경해줌

podman inspect -f '{{.NetworkSettings.IPAddress}}' mongo1
podman inspect -f '{{.NetworkSettings.IPAddress}}' mongo2
podman inspect -f '{{.NetworkSettings.IPAddress}}' mongo3

// mongo shell을 이용해 노드 접속 후 config를 변경해줌
podman exec -it mongo1 mongosh

var cfg = rs.conf();
cfg.members[0].host = "10.x.x.x:27017"; // mongo1
cfg.members[1].host = "10.x.x.x:27017"; // mongo2
cfg.members[2].host = "10.x.x.x:27017"; // mongo3


### Step 3: 샘플 데이터 삽입
테스트를 위한 데이터베이스와 문서를 생성합니다.

```javascript
use inventory [cite: 67]
# 테스트 데이터 삽입
db.products.insertMany([
  {name: "laptop", price: 1200},
  {name: "mouse", price: 25},
  {name: "keyboard", price: 70}
])

# 검증
db.products.find()
```

<img width="1060" height="829" alt="image" src="https://github.com/user-attachments/assets/63b9bb3e-4335-4466-947b-0ae7770681e7" />


### Step 4: Simple API 구축
[Node.js와 Express를 사용하여 MongoDB 데이터를 조회하는 API를 만듭니다. 

```bash
# 프로젝트 디렉토리 생성 및 이동
mkdir inventory-api && cd inventory-api 

# Node.js 프로젝트 초기화
npm init -y 

# 필수 패키지(Express, MongoDB 드라이버) 설치
npm install express mongodb
```
<img width="531" height="652" alt="image" src="https://github.com/user-attachments/assets/a0c85327-2350-4f0c-ba48-02d1ff0bedb8" />

* `server.js` 파일을 생성하고 아래 코드를 작성한 저장합니다. 
```
const express = require("express");
const { MongoClient } = require("mongodb");
const app = express();
const port = 3000;

// Replica Set 연결 문자열
const uri = "mongodb://localhost:27017/?replicaSet=rs0";
const client = new MongoClient(uri);

app.get("/products", async (req, res) => {
    try {
        const db = client.db("inventory");
        const products = await db.collection("products").find().toArray();
        res.json(products);
    } catch (err) {
        res.status(500).send(err.message);
    }
});

async function start() {
    await client.connect();
    app.listen(port, () => console.log(`API running on port ${port}`));
}

start();
```
# 터미널에서  `server.js` 실행
```
node server.js
```

### Step 5: Postman 테스트
Postman에서 `GET http://localhost:3000/products` 요청을 보내 데이터가 잘 들어오는지 확인합니다.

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
