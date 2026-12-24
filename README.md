# 박시우 이력서

Jekyll + GitHub Pages 기반 한국어 이력서입니다. ([jglovier/resume-template](https://github.com/jglovier/resume-template) 기반, MIT)

- 웹: https://shiwoo-park.github.io/resume/
- 영문 이력서: https://shiwoo-park.github.io/resume-eng/

## 구조

| 위치 | 내용 |
| --- | --- |
| `_config.yml` | 이름, 직함, 자기소개, 소셜 링크, 섹션 on/off |
| `_data/experience.yml` | 경력 |
| `_data/projects.yml` | 프로젝트 |
| `_data/education.yml`, `skills.yml`, `interests.yml`, `links.yml` | 학력, 스킬, 관심사, 추가 링크 |
| `_layouts/resume.html` | 페이지 레이아웃 |
| `summary.md` | 이력서 전체 요약본 (`_data`와 수동 동기화) |

## 로컬 실행

```
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

`_config.yml` 수정 시에는 서버를 재시작해야 반영됩니다.
