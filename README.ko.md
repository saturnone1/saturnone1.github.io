# saturnone1.github.io

**한국어** · [English](README.md)

> Jekyll로 만들고 GitHub Pages([saturnone1.github.io](http://saturnone1.github.io))로 게시한 개인 사이트·블로그입니다. 작성 당시 주제는 **ROS와 자율주행 시스템**이었습니다.

![Jekyll](https://img.shields.io/badge/Jekyll-site-CC0000)
![Pages](https://img.shields.io/badge/GitHub-Pages-222)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-legacy-lightgrey)

> **레거시.** 보관용이며 적극적으로 관리하지 않습니다.

## 구조

```mermaid
flowchart LR
  cfg[_config.yml<br/>제목 · URL · 프로필 링크] --> layout[_layouts/<br/>기본 레이아웃 · HTML 압축]
  inc[_includes/<br/>profile · cv · portfolio · blog · contact · head · footer] --> layout
  assets[assets/<br/>Bootstrap 기반 테마: CSS · JS · 이미지 · 글꼴] --> layout
  layout -- "jekyll build" --> site[_site/<br/>커밋된 빌드 결과]
```

콘텐츠는 레이아웃이 아니라 `_includes/` 아래 섹션 파일에서 수정합니다. `_site/`는 이 저장소에 커밋된 생성물이므로 직접 고치지 말고 `jekyll build`로 다시 생성하십시오.

## 빠른 시작

```bash
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

## 요구 환경

Ruby와 Bundler(`Gemfile` / `Gemfile.lock` 참고).

## 라이선스 및 출처

[MIT](LICENSE). 라이선스 파일에는 이 사이트가 출발점으로 삼은 Bootstrap 기반 테마의 출처인 "Jekyll themes"(2017)가 저작권자로 기재되어 있습니다.
