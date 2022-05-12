## Steps

### prerequisite

- upstream: https://github.com/oognuyh/algorithm-study
- origin: https://github.com/KHG0217/algorithm-study
- local: your computer directory

### fork 

- upstream을 fork하여 내 원격 저장소에 추가한다.

### clone

```bash
git clone https://github.com/KHG0217/algorithm-study.git
```

- origin을 local로 가져온다.

```bash
git remote -v
```

- 내 원격 상태 확인(연결되어 있는 곳)

```bash
git remote add upstream https://github.com/oognuyh/algorithm-study.git
```

- upstream 연결 추가

```bash
git pull upstream master
```

upstream 저장소의 master branch를 가져와서 병합

### push

```bash
git checkout -b BOJ2048
```

- origin 저장소에 BOJ2048이라는 branch를 생성하고 master에서 switch한다.
-- origin의 master를 사용하고 PR을 보내도 딱히 상관은 없음

```bash
git add /Week1/BOJ2048/KHG0217.java
git commit -m "solve BOJ2048 (#1)"
git push origin BOJ2048
```

- 1주차 백준의 2048번 문제를 풀고 커밋 양식에 맞게 작성 후 origin의 BOJ2048 branch로 푸시
- 해당 파일만 보냄


### Pull Request

```bash
git pull upstream master
```
- pull 대신 fetch후 merge 해는 것도 추천
- Pull Request를 생성하기 전에 최신 상태로 만들어 줌

- Github를 통해 origin의 BOJ2048 branch를 Pull 해달라는 요청을 upstream에 보낸다.
- 코드 리뷰 후 승인이 되면 upstream의 master branch에 병합됨
- 병합 후 git pull upstream master를 통해 최신 데이터 유지



