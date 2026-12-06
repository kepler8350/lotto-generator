# 로또 6/45 조합 생성기

1~45 번호판에서 제외수(와 고정수)를 고르고 조합 개수를 정하면, 남은 번호로 서로 다른 6개 조합을 만들어 주는 웹 앱입니다. 원터치 자동 생성 버튼(1/5/10/20개)도 있습니다.

- 과거 1~1253회 본번호 출현 횟수로 가중치를 주고, 합계 100~175 · 홀짝/저고 2:4~4:2 · 3연번 제외 등의 패턴 필터를 적용합니다.
- **주의:** 로또는 무작위 추첨이라 모든 조합의 1등 확률은 똑같이 1/8,145,060입니다. 이 방식은 통계적 참고일 뿐 확률을 높이지 않습니다.

## 실행

```bash
npm start   # http://localhost:3000
```

의존성이 없어 `npm install`이 필요 없습니다. 그냥 `index.html`을 브라우저로 열어도 동작합니다.

## 배포

- **GitHub Pages:** Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)`.
- **Railway:** New Project → Deploy from GitHub repo → 이 저장소 선택. `railway.json`에 시작 명령과 헬스체크가 들어 있습니다. 배포 후 Settings → Networking → Generate Domain으로 주소를 만듭니다.

## 통계 갱신

`index.html`의 `FREQ` 배열(1~45번 출현 횟수)과 `LAST`(최근 회차 번호), 화면의 "1253회" 문구를 새 회차에 맞게 바꾸면 됩니다.
