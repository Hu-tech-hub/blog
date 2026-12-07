# 생산기술 공부 기록

- 주소: https://hu-tech-hub.github.io/blog/
- 테마: [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy)

## 글 쓰기

`_posts/`에 `YYYY-MM-DD-제목.md` 파일을 추가하고 `main`에 push하면 GitHub Actions가 자동으로 배포합니다.

## 로컬 미리보기

```bash
bundle install
bundle exec jekyll s
```

## 카테고리

| 카테고리 | 내용 | 템플릿 |
|---|---|---|
| 스마트팩토리 | HINT 교육에서 배운 내용 정리 | `_templates/smart-factory.md` |
| 전기기사 | 전기기사 내용 리뷰 | `_templates/electrical-engineer.md` |
| 프로젝트 | 프로젝트 정리 | `_templates/project.md` |
| 독서 노트 | 책을 읽고 정리한 생각 | `_templates/reading-note.md` |

카테고리는 글의 `categories`에 적으면 자동으로 생깁니다. 글이 하나도 없는 카테고리는 사이트에 보이지 않습니다.
