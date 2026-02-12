---
layout: default
title: "2D 무한 러너 게임 강의"
---

# 2D 무한 러너 게임 강의 자료

쿠키런 같은 **2D 무한 러너** 게임을 **유니티(Unity)** 로 참고 블로그와 함께 단계별로 만드는 강의안입니다.

---

## 단계별 학습 (진행 순서)

| 단계 | 문서 |
|------|------|
| 1 | [요구분석]({{ site.github.repository_url }}/blob/main/단계별-학습/1단계-요구분석.md) |
| 2 | [프로젝트·씬 구성]({{ site.github.repository_url }}/blob/main/단계별-학습/2단계-프로젝트-씬-구성.md) |
| 3 | [플레이어 점프]({{ site.github.repository_url }}/blob/main/단계별-학습/3단계-플레이어-점프.md) |
| 4 | [장애물 프리팹·이동]({{ site.github.repository_url }}/blob/main/단계별-학습/4단계-장애물-프리팹-이동.md) |
| 5 | [장애물 스포너]({{ site.github.repository_url }}/blob/main/단계별-학습/5단계-장애물-스포너.md) |
| 6 | [충돌·게임오버]({{ site.github.repository_url }}/blob/main/단계별-학습/6단계-충돌-게임오버.md) |
| 7 | [점수·난이도·마무리]({{ site.github.repository_url }}/blob/main/단계별-학습/7단계-점수-난이도-마무리.md) |

## 참고 자료

- [지식 및 링크 가이드]({{ site.github.repository_url }}/blob/main/참고자료/지식-및-링크-가이드.md)

## 스크립트

스크립트 전체 코드는 **단계별 학습** 문서(3~6단계) 안에 포함되어 있습니다. 해당 단계 문서에서 복사해 사용하면 됩니다.

---

## 최근 글

{% for post in site.posts limit:5 %}
- **{{ post.date | date: "%Y-%m-%d" }}** — [{{ post.title }}]({{ post.url }})
{% endfor %}

{% if site.posts.size == 0 %}
*아직 게시글이 없습니다. `docs/_posts/`에 마크다운을 추가하면 여기에 표시됩니다.*
{% endif %}
