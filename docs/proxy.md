# 프록시 경로와 upstream

[가상 호스트 템플릿](../templates/default.conf.j2)은 활성화한 서비스만 렌더링합니다. 아래 설정을 실습 플레이북의 `vars`에 합치고 예시 주소는 컨테이너에서 접근할 수 있는 주소로 교체합니다.

## Jenkins와 GitLab 연결

```yaml
use_jenkins: true
jenkins_backend_host: host.docker.internal
jenkins_port: 9876
use_gitlab: true
gitlab_url: "http://gitlab.example.invalid/gitlab"
```

같은 호스트에 게시한 Jenkins에는 `host.docker.internal`을 사용합니다. Nginx 컨테이너의 `localhost`는 컨테이너 자신입니다. 다른 호스트를 사용하면 `jenkins_url`을 전체 URL로 지정하세요. 경로 접두사는 Jenkins 설정과 일치해야 합니다.

| 요청 경로 | 활성화 변수 | 대상 |
| --- | --- | --- |
| `/jenkins` | `use_jenkins` | `jenkins_url` |
| `/batch` | `use_batch` | `batch_url` |
| `/nexus` | `use_nexus` | `nexus_url` |
| `/gitlab` | `use_gitlab` | `gitlab_url` |
| `/jira` | `use_jira` | `jira_url` |
| `/argocd` | `use_argocd` | `argocd_url` |
| `/grafana` | `use_grafana` | `grafana_url` |
| `/prometheus` | `use_prometheus` | `prometheus_url` |

Grafana의 `/grafana/api`는 `grafana_url`에 `/api`를 붙입니다. Flame, AWX, Portainer는 별도 가상 호스트입니다. 각각 `use_flame`, `use_awx`, `use_portainer`와 해당 서비스의 `*_domain_name`, `*_url`을 확인합니다. Portainer는 템플릿이 참조하는 `portainer_domain_name`을 직접 지정하세요.

## 복수 백엔드 연결

```yaml
use_upstream: true
upstream_name: builds
upstream_servers:
  - ci1.example.invalid:8080
  - ci2.example.invalid:8080
use_jenkins: true
jenkins_url: "http://builds/jenkins"
```

upstream 정의와 해당 이름을 사용하는 프록시 경로가 모두 필요합니다. 적용 전에 백엔드 DNS와 경로를 확인합니다. 설정을 바꾼 뒤 테스트 VM에서 실행합니다.

```bash
sudo docker exec nginx-lab nginx -t
curl -fsS http://127.0.0.1:8080/healthcheck
curl -I http://127.0.0.1:8080/jenkins
```

`/server_status`는 기본 호스트의 상태 응답이고 `/nginx_status`는 연결 통계를 제공합니다. 관리 경로의 외부 접근을 제한하세요. 인증서 파일 복사나 `redirect_ssl` 설정만으로 TLS 리스너가 만들어지지는 않습니다.

[README로 돌아가기](../README.md)
