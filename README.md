# bitbentoblog

bitbento의 회사 블로그입니다. Jekyll 테마 Mediumish를 기반으로 사진과 대표 이미지가 있는 카드형 블로그로 구성했습니다.

## 로컬 실행

Ruby 3 이상 환경을 권장합니다.

```bash
bundle install
bundle exec jekyll serve
```

GitHub Pages 프로젝트 사이트로 배포할 경우 기본 주소는 다음 형태를 예상합니다.

```text
https://kimkwangjung.github.io/bitbentoblog
```

## 글 작성

새 글은 `_posts` 폴더에 아래 형식으로 만듭니다.

```text
YYYY-MM-DD-title.md
```

대표 이미지를 쓰려면 글 맨 위 front matter에 `image`를 넣습니다.

```yaml
---
layout: post
title: "글 제목"
author: bitbento
categories: [Company]
tags: [bitbento]
image: assets/images/11.jpg
featured: false
---
```

