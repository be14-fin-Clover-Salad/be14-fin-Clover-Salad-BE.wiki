# 1. 브랜치 전략

<aside>

기존의 형식은 Github Flow 를 따라 진행하되, 우리 프로젝트에 맞게 변환

</aside>

- main → develop → feature/refactor/hotfix → 중분류
    - 예시 : feature/delivery/hotfix

## 1 - 1. 브랜치 계층

1. main  :  완성된 서비스, 배포 가능한 상태여야 한 상태. 개발은 다른 계층에서 진행
2. develop : 다음 버전의 배포 단계, main  에 배포된 버전 다음 작업이라고 생각하면됨
3. feature/refactor/hotfix : 개발은 feature/ 코드 수정및 로직 변경은 refactor / develop에 올렸는데 오류가 나서 긴급한 수정건은 hotfix
    1. 그 후 중분류에 따른 브랜치를 파서 한 브랜치에 한 pr이 되게끔.