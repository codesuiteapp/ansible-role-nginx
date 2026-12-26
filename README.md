# Nginx

Jinja2로 가상 호스트와 백엔드 경로를 구성하고 Nginx 리버스 프록시를 배포합니다.

호스트의 systemd 서비스 대신 Compose 프로젝트를 관리합니다. 적용 전 `nginx -t`를 실행합니다.

[전체 Ansible Role 목록과 사용 가이드](https://github.com/codesuiteapp/ansible-roles/blob/main/docs/roles.md)

## 사용 가이드

1. [설치와 첫 실행](docs/getting-started.md)
2. [주요 설정과 기본값](docs/configuration.md)
3. [업그레이드와 복구](docs/upgrade.md)
4. [문제 해결](docs/troubleshooting.md)
5. [프록시 경로와 upstream](docs/proxy.md)

[기본값](defaults/main.yml) · [실행 작업](tasks/main.yml) · [이슈](https://github.com/codesuiteapp/ansible-role-nginx/issues) · [라이선스](LICENSE)
