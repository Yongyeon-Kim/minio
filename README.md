# MinIO 및 RustFS 콘솔 프로젝트

이 프로젝트는 S3 호환 오브젝트 스토리지인 MinIO 서버와, RustFS 프로젝트의 웹 콘솔을 함께 실행하기 위한 Docker Compose 설정입니다.

## 사전 요구 사항

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)

## 시작하기

MinIO 서버와 웹 콘솔을 시작하려면, 프로젝트 루트 디렉토리에서 아래 명령어를 실행하세요. `-f` 옵션을 사용하여 두 개의 `docker-compose` 파일을 동시에 적용합니다.

```bash
docker-compose -f docker-compose.yaml -f docker-compose_rustfs.yaml up -d
```

서비스가 정상적으로 시작되면 다음 주소로 접근할 수 있습니다.

- **MinIO API 서버**: `http://localhost:9000`
- **MinIO 기본 콘솔**: `http://localhost:9002`
- **RustFS 콘솔**: `http://localhost:9901`

### 기본 접속 정보

- **사용자 이름**: `admin`
- **비밀번호**: `password`

**주의**: 이 비밀번호는 예시이며, 실제 운영 환경에서는 반드시 변경하여 사용해야 합니다.

## 프로젝트 구조

- `docker-compose.yaml`: MinIO 서버를 실행하기 위한 설정 파일입니다.
- `docker-compose_rustfs.yaml`: RustFS 콘솔(웹 UI)을 빌드하고 실행하기 위한 설정 파일입니다.
- `console_rustfs/`: Nuxt.js 기반의 웹 콘솔 프론트엔드 프로젝트 소스 코드입니다.
- `rustfs/`: Rust로 작성된 RustFS 프로젝트의 소스 코드입니다.
- `data/`: MinIO에 저장되는 실제 데이터(버킷, 파일 등)가 위치하는 디렉토리입니다. 이 디렉토리는 `.gitignore`에 의해 버전 관리에서 제외됩니다.

## 서비스 중지

실행 중인 모든 서비스를 중지하려면 아래 명령어를 사용하세요.

```bash
docker-compose -f docker-compose.yaml -f docker-compose_rustfs.yaml down
```
