## 

### **Docker 환경 확인**

```
# Docker가 실행 중인지 확인
docker --version

# Docker Compose가 설치되어 있는지 확인
docker-compose --version

```

---

## 🚀 개별 서비스 실행 방법

개별 서비스를 실행하려면 다음 명령어를 사용하세요.

### ✅ 특정 서비스 실행

```
docker-compose up -d --build <서비스_이름>

```

예제:

```
docker-compose up -d --build hub-service

```

### ✅ 특정 서비스 중지

```
docker-compose stop <서비스_이름>

```

예제:

```
docker-compose stop hub-service

```

### ✅ 특정 서비스 로그 확인

```
docker logs -f <서비스_이름>

```

예제:

```
docker logs -f hub-service

```

### ✅ 특정 서비스 삭제 (완전히 정리)

```
docker-compose rm -f <서비스_이름>

```

예제:

```
docker-compose rm -f hub-service

```

---

## 🚀 전체 서비스 실행 및 종료 방법

### ✅ 모든 서비스 한 번에 실행 (빌드 포함)

```
docker-compose up -d --build

```

### ✅ 모든 서비스 중지 (컨테이너 유지)

```
docker-compose stop

```

### ✅ 모든 서비스 종료 및 컨테이너 삭제

```
docker-compose down

```

### ✅ 모든 서비스 종료 + 볼륨 및 네트워크 삭제 (완전 정리)

```
docker-compose down -v

```

---

## 🧹 캐시 및 불필요한 리소스 정리

> 🛠 Docker를 장기간 사용하면 불필요한 캐시와 사용되지 않는 컨테이너가 남아 있을 수 있습니다. 아래 명령어로 정리하세요.
> 

### ✅ 사용하지 않는 Docker 리소스 정리

```
docker system prune -a --volumes -f

```

### ✅ 특정 컨테이너 실행 전 캐시 삭제

```
docker builder prune -f && docker-compose up -d --build <서비스_이름>

```

---

## 🔍 서비스 상태 확인

### ✅ 현재 실행 중인 컨테이너 목록 확인

```
docker ps -a

```

### ✅ 현재 실행 중인 Docker 네트워크 확인

```
docker network ls

```

### ✅ 특정 컨테이너가 속한 네트워크 확인

```
docker network inspect msa-network

```

---

## ⚠️ 문제 해결

> 🛠 아래 문제 발생 시 해당 해결 방법을 참고하세요.
> 
> 
> (토글 리스트로 활용 가능)
> 

```
lsof -i :<포트번호>
kill -9 <PID>

```

예제 (포트 8080 사용 중인 프로세스 종료):

```
lsof -i :8080
kill -9 12345  # (PID 값 입력)

```

```
docker exec -it <서비스_이름> curl -v http://eureka-server:8761/eureka/apps/

```

```
docker logs -f <서비스_이름>

```

---

## 🎯 빠른 실행 명령어 모음

| 동작                             | 명령어                                                   |
|----------------------------------|--------------------------------------------------------|
| 특정 서비스 실행                    | `docker-compose up -d --build <서비스>`                   |
| 특정 서비스 중지                    | `docker-compose stop <서비스>`                           |
| 특정 서비스 로그 확인               | `docker logs -f <서비스>`                               |
| 특정 서비스 삭제                   | `docker-compose rm -f <서비스>`                         |
| 모든 서비스 실행                    | `docker-compose up -d --build`                           |
| 모든 서비스 중지                    | `docker-compose stop`                                   |
| 모든 서비스 삭제                    | `docker-compose down`                                   |
| 사용하지 않는 Docker 리소스 정리     | `docker system prune -a --volumes -f`                    |
| 특정 서비스 실행 전 캐시 삭제       | `docker builder prune -f && docker-compose up -d --build <서비스>` |
