# 순서  
  1. [Fork *](#1-Fork-*)
  2. Git Clone *
  3. Organization 원격 저장소 추가 *
  4. Organization 저장소 브랜치와 동기화
  5. 새 브랜치 생성

> `*` 표시가 있는 경우 최초 한 번만 진행하면 된다.

## 1. Fork *
- 우측 상단의 Fork 버튼을 눌러 Organization에 있는 프로젝트를 `Fork` 한다. 
![](https://images.velog.io/images/bky373/post/0d2f3d7c-9f21-4801-a7f8-666e7c5690ae/image.png)

## 2. Git Clone *
- 포크가 완료되면 내 깃헙 저장소에서 해당 프로젝트를 찾고 로컬 저장소에서 `git clone` 한다.
  > git clone [복제할 원격 저장소 URL]
  예) git clone https://github.com/bky373/toyscript.git
  
  ![](https://images.velog.io/images/bky373/post/15518b0d-0a3c-452b-aff8-34b8f60570fc/image.png)

## 3. Organization 원격 저장소 추가 *
- Organization 원격 저장소와 동기화하기 위해 **로컬에 Organization의 원격 저장소를 추가**한다.
  > Organization의 원격 저장소에 Merge가 쌓이면 최신 코드가 로컬과 달라지게 된다. 
로컬의 현재 코드를 최신 코드로 업데이트하기 위해 원격 저장소와 동기화가 필요한데 그 전에 원격 저장소를 추가하는 작업을 진행한다.

### 저장소 추가

  > git remote add [원격 저장소 별칭]&nbsp;[원격 저장소 URL]
   예) git remote add upstream https://github.com/toyscript/toyscript.git

### 추가된 저장소 확인

  > git remote -v

  - 저장소 추가 전

    ![](https://images.velog.io/images/bky373/post/0cacd563-214f-4cbb-8277-6c6edafe46b4/image.png)

  - 저장소 추가 후

    ![](https://images.velog.io/images/bky373/post/6fd820b1-db30-4a06-b35a-52a787fcba48/image.png)

### 저장소에서 원하는 브랜치 가져오기
  > git fetch upstream [원격 저장소 브랜치 이름]
    예) git fetch upstream features
    
 > fetch 명령을 실행한 후 `git branch -a`를 실행하면 `remotes/upstream/features`와 같은 브랜치가 새로 나타난다.
   아래는 브랜치 이름 없이 `git fetch upstream` 명령어를 실행하여 여러 브랜치가 함께 나타나고 있다.
![](https://images.velog.io/images/bky373/post/3aab1b9b-9e47-435c-9367-c980b1c50666/image.png)

## 4. Organization 저장소 브랜치와 동기화
-  현재 상태는 Organization 저장소의 브랜치를 가져오기만 한 상태로, 
      아직 로컬 저장소에 최신 코드가 반영된 것은 아니다.
    
 - 이제 Organization 저장소 브랜치의 최신 코드를 로컬 저장소의 브랜치에 반영하기 위해 동기화 작업을 진행한다. 이때  `rebase` 명령어를 사용한다.

 > git rebase upstream/[브랜치 이름]
    ex) git rebase upstream/features
    
    
## 5. 새 브랜치 생성
- 마지막으로 새로운 기능 추가하기 위해 로컬 저장소에서 새롭게 브랜치 생성한다.
   > 로컬 저장소의 코드를 Organization의 최신 코드로 변경하였다. 
      이제 새로운 기능을 추가하기 위해 새 브랜치를 생성한다.
      
   > git checkout -b [브랜치이름]
    	예) git checkout -b feat/login

# Ref
- [NEXTSTEP 코드 리뷰 문서](https://github.com/next-step/nextstep-docs)