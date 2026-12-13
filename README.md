# 냉장고 요리사 (cooker.today)

냉장고 재료를 넣으면 끼니에 맞는 요리 10가지를 추천하고, 고른 요리의 레시피를 인분에 맞춰 열량과 함께 알려 주는 웹사이트입니다.
완성된 요리 사진을 올리면 음식별 열량을 추정해 주는 "사진 칼로리" 화면도 있습니다.

- 웹페이지: `index.html`, `client.js`, `kcal.js`, `kcal.css`, 공용 로직 `logic.js`, 참고 사진 `photos/`
- 서버: `functions/` (Firebase Cloud Functions, `/api/ask`)
- 배포: [DEPLOY.md](DEPLOY.md)
- 처음 설계와 계획: [docs/design.md](docs/design.md), [docs/plan.md](docs/plan.md)

## 테스트

```bash
npm --prefix functions install
```

```bash
node --test
```
