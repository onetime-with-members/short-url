# OneTime 단축 URL

`1-ti.me` 요청을 처리하는 Next.js 서비스입니다. 운영 서버에서 Docker 컨테이너로 실행하고 Nginx에서 요청을 전달합니다.

## 운영 배포

`main`에 PR을 머지하면 GitHub Actions에서 Docker 이미지를 빌드해 GHCR에 푸시하고, 운영 서버의 배포 스크립트를 SSH로 실행합니다. GitHub Actions에서 `Run workflow`로 수동 배포할 수도 있습니다.

GitHub의 `prod` 환경에서 아래 변수를 설정합니다. Docker 이미지 빌드 시 사용되므로 값을 바꾸면 다시 배포합니다.

| 변수 | 값 |
| --- | --- |
| `NEXT_PUBLIC_SERVER_API_URL` | 운영 API의 기본 URL |
| `NEXT_PUBLIC_SITE_DOMAIN` | OneTime 메인 사이트 URL |
| `NEXT_PUBLIC_SHORT_URL_DOMAIN` | `https://1-ti.me` |

URL 끝에 슬래시를 붙이지 않습니다. 컨테이너 내부 포트는 3000입니다. Nginx가 호스트에서 실행된다면 `proxy_pass`에 Docker가 공개한 호스트 포트를 사용합니다.

## 502 확인

운영 서버에서 아래 명령을 실행합니다. `curl`의 주소와 포트는 실제 `proxy_pass` 값으로 바꿉니다.

```bash
sudo nginx -T
sudo tail -n 30 /var/log/nginx/error.log
sudo docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
curl -i -H 'Host: 1-ti.me' http://127.0.0.1:3000/
```

- 직접 요청에서 연결이 거절되면 컨테이너의 실행 상태, 로그, 공개 포트를 확인합니다.
- 직접 요청에 응답이 오고 공개 주소에서만 502가 발생하면 Nginx 오류 로그의 upstream 주소와 프로토콜을 비교합니다.
- Nginx 설정을 수정했다면 `sudo nginx -t && sudo systemctl reload nginx`를 실행한 뒤 공개 주소와 실제 단축 링크를 확인합니다.
