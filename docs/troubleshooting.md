# Nginx 문제 해결

대상 VM에서 프로젝트 상태를 먼저 확인합니다. 로그에 인증 값이 있을 수 있으므로 외부에 공유하기 전에 가리세요.

```bash
cd /app/nginx-docker
sudo docker compose config --quiet
sudo docker compose ps -a
sudo docker compose logs --tail 50
```

## 설정 검사 실패

생성된 `conf/sites-enabled/default.conf`와 백엔드 이름을 확인합니다. `--check`에서는 nginx -t가 생략됩니다.

## 502 응답

컨테이너 내부에서 호스트나 백엔드로 연결되는 주소와 포트를 확인합니다. 다른 서버를 가리킬 때는 `jenkins_url`을 재정의하세요.

## 실행할 때마다 컨테이너가 바뀜

템플릿 작업이 변경으로 보고한 파일과 입력값을 비교합니다. 실행 중인 컨테이너를 먼저 내리지 말고 설정 변경과 중지 상태 복구를 구분하세요.

## codesuiteapp.user를 찾을 수 없음

플레이북 옆 `roles/codesuiteapp.user/tasks/main.yml`이 있는지 확인합니다. 디렉터리 이름을 저장소 이름과 혼동하지 마세요.

[README로 돌아가기](../README.md)
