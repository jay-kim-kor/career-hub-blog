# jay-kim-kor.github.io

**현재 공사중입니다.** GitHub Pages 는 `maintenance/index.html` 한 장만 배포하고 있습니다.

## 왜 내렸나

이력서·포트폴리오를 웹사이트가 아니라 문서(PDF)로 관리하는 방식으로 옮겼습니다.
작성 중인 지원 서류가 공개 저장소로 섞여 나갈 위험을 구조적으로 없애기 위해,
원본 관리 저장소(career-hub)와의 submodule 연결도 끊었습니다.

## 원래 사이트를 되살리려면

- `archive/astro-portfolio` 브랜치에 마지막 배포 상태가 그대로 보존되어 있습니다.
- `.github/workflows/deploy.yml` 을 그 브랜치의 버전으로 되돌리면 Astro 빌드가 다시 돕니다.
- Astro 소스(`src/`, `astro.config.mjs`, `package.json`, `tailwind.config.mjs`)는
  `main` 에 그대로 남겨두었습니다. 지우지 마십시오.

## 연락

김재훈 (Jay Kim) · DevOps / SRE Engineer
jkim94937@gmail.com
