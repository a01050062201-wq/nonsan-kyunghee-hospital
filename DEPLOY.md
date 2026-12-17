# 논산경희한방병원 홈페이지 — 웹 배포본 관리 안내

공개 주소: https://a01050062201-wq.github.io/nonsan-kyunghee-hospital/
저장소: https://github.com/a01050062201-wq/nonsan-kyunghee-hospital (public, 브랜치 `main`, 루트 배포)

이 폴더는 피클 미니앱 원본 `miniapps/nonsan-kyunghee-hospital/`을 그대로 올리되,
일반 웹브라우저(GitHub Pages)에서 동작하도록 **아래 세 가지만** 바꾼 배포본입니다.

| 항목 | 원본(미니앱) | 배포본(웹) | 이유 |
|---|---|---|---|
| `.nojekyll` | 없음 | 빈 파일 추가 | GitHub Pages가 Jekyll 처리를 건너뛰고 `assets/`를 그대로 서빙 |
| 지도 iframe `src` | `embed/googlemap/36.2045406,127.0854924,16` | `https://maps.google.com/maps?q=36.2045406,127.0854924&z=16&hl=ko&output=embed` | `embed/googlemap/...`은 피클 앱 전용 상대경로라 웹에서는 404 |
| 헤더 전화번호 CSS | `.tel-mini{…}` | `flex:0 0 auto;white-space:nowrap` 추가 | 넓은 화면에서 `041-735-3535`가 3줄로 쪼개지던 문제 |

## 원본이 바뀌었을 때 갱신 방법

```bash
# 1) 원본 복사 (.nojekyll 은 유지)
cp /workspace/miniapps/nonsan-kyunghee-hospital/index.html downloads/_gh_pages_kh/index.html
cp -r /workspace/miniapps/nonsan-kyunghee-hospital/assets/* downloads/_gh_pages_kh/assets/

# 2) 아래 두 곳을 다시 패치 (위 표의 2·3번)
#    - iframe src → https://maps.google.com/maps?q=36.2045406,127.0854924&z=16&hl=ko&output=embed
#    - .tel-mini 규칙에 flex:0 0 auto;white-space:nowrap

# 3) 커밋·푸시 (Pages가 자동 재빌드)
cd downloads/_gh_pages_kh
git add -A && git commit -m "홈페이지 갱신" && git push origin main
```

반영 확인(보통 30~60초):

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://a01050062201-wq.github.io/nonsan-kyunghee-hospital/
gh api repos/a01050062201-wq/nonsan-kyunghee-hospital/pages/builds/latest --jq '.status'
```

주의: GitHub Pages는 `Cache-Control: max-age=600`으로 응답하므로, 방금 올린 내용이
안 보이면 10분 뒤 새로고침하거나 주소 뒤에 `?v=2`처럼 값을 붙여 확인합니다.
