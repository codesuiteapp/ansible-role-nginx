# Nginx 업그레이드와 복구

호스트의 systemd 서비스 대신 Compose 프로젝트를 관리합니다. 적용 전 `nginx -t`를 실행합니다.

## 적용 전

`nginx_http_port`는 컨테이너의 실제 listen 포트와 함께 바뀝니다. Jenkins 기본 포트는 9876입니다. NPM을 같은 호스트에서 운영한다면 NPM에 18080과 18443을 할당하세요.

제어 머신에는 `community.docker` 3.6 이상, 대상에는 Docker Compose v2 플러그인이 필요합니다. `docker_compose_bin`을 변경해도 `community.docker.docker_compose_v2`의 CLI 탐색 경로는 바뀌지 않습니다.

## 적용과 복구

1. 현재 role 커밋과 이미지 태그, 설정 파일, 영속 데이터의 백업 위치를 기록합니다.
2. [실습 절차](getting-started.md)로 격리 환경에 먼저 적용합니다. 첫 기동, 동일 설정 재실행, 설정 변경을 차례로 확인합니다. 설정 변경 시 재생성으로 잠시 중단될 수 있습니다.
3. 문제가 생기면 추가 적용을 멈추고 이전 리비전과 설정을 복원합니다. 이전 이미지와 데이터 형식이 호환되는지 확인하고 영속 볼륨은 삭제하지 마세요.

[README로 돌아가기](../README.md)
