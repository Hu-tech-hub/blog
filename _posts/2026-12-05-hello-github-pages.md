---
title: 블로그를 GitHub Pages로 옮겼습니다
date: 2026-12-05 23:30:00 +0900
categories: [Blog]
tags: [github-pages, jekyll]
---

티스토리에서 GitHub Pages로 블로그를 옮겼습니다. 이전 글은 [티스토리](https://yeobi0106.tistory.com/)에 있습니다.

## 옮긴 이유

- 글을 마크다운 파일로 관리할 수 있습니다.
- `git push` 한 번이면 자동으로 배포됩니다.

## 글 쓰는 방법

`_posts/` 폴더에 `YYYY-MM-DD-제목.md` 파일을 추가하고 `main`에 push하면 됩니다.

```md
---
title: 글 제목
date: 2026-12-05 21:00:00 +0900
categories: [분류]
tags: [태그1, 태그2]
---

본문
```
