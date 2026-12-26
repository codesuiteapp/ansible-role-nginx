# Nginx 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `nginx_http_port` | 8080 | 호스트에 게시하는 포트입니다. |
| `nginx_home` | /app/nginx-docker | Compose 프로젝트 경로입니다. |
| `nginx_image` / `nginx_ver` | library/nginx / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `env` | dev | 서비스와 컨테이너 이름은 nginx-환경명입니다. 실습에서는 nginx-lab입니다. |
| `domain_name` | _ | 기본 가상 호스트의 server_name입니다. |
| `nginx_https_port` | 8443 | 포트 게시만으로 TLS가 설정되지는 않습니다. |
| `use_flame` / `use_jenkins` | true / false | 실습에서는 두 옵션을 모두 끕니다. |
| `jenkins_backend_host` / `jenkins_port` | host.docker.internal / 9876 | jenkins_url을 직접 지정하면 해당 주소로 프록시합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[프록시 경로와 upstream](proxy.md)에서 추가 설정을 확인합니다.

[기본 변수](../defaults/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
