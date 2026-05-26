# 바이브코딩 항해일지 – 책 소개 랜딩페이지

『바이브코딩 항해일지 – AI와 함께한 30일간의 프로젝트』 입문자용 소개 페이지입니다.

## 로컬 미리보기

```bash
cd goorm-260526-vibecoding-book
python3 -m http.server 8080
```

브라우저에서 [http://localhost:8080](http://localhost:8080) 을 엽니다.

## GitHub Pages 배포

1. GitHub에 새 저장소를 만들고 이 폴더의 파일을 push합니다.
2. 저장소 **Settings → Pages** 로 이동합니다.
3. **Source**: Deploy from a branch
4. **Branch**: `main` / **Folder**: `/ (root)`
5. 저장 후 몇 분 뒤 아래 주소에서 확인합니다.

   `https://<username>.github.io/<repository-name>/`

루트의 `index.html`이 바로 서빙되며, `.nojekyll` 파일로 Jekyll 처리를 비활성화합니다.

## 파일 구조

```
├── index.html
├── css/style.css
├── js/main.js
├── assets/Book-Vibe-Coding-Log-postcover-by-NextPlatform.jpg
├── .nojekyll
└── README.md
```

## 링크

- [예스24](https://www.yes24.com/product/goods/186936120)
- [교보문고](https://product.kyobobook.co.kr/detail/S000219726261)
- [넥스트플랫폼 공식 소개](https://nextplatform.net/book-the-vibe-coding-log-a-30-day-voyage/)
- [깃허브 예제 모음](https://nextplatform.net/book-the-vibe-coding-log-a-30-day-voyage-github-repos/)
