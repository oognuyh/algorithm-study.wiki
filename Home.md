## Steps

### Prerequisite

- upstream: https://github.com/oognuyh/algorithm-study
- origin: https://github.com/${github.username}/algorithm-study
- local: your computer directory

### Fork 

- upstream을 fork하여 내 저장소에 추가한다.

### Clone

```bash
git clone https://github.com/${github.username}/algorithm-study.git
```

- origin을 local로 가져온다.

```bash
git remote -v
```

- 연결 상태 확인
- origin 및 upstream이 잘 설정되어 있는지 확인

```bash
git remote add upstream https://github.com/oognuyh/algorithm-study.git
```

- upstream 추가

```bash
git pull upstream master
```

- upstream의 master branch를 가져와서 병합
- pull 대신 fetch & merge 명령어 사용 가능

### Push

```bash
git checkout -b ${issue.name}
```

- origin 저장소에 ${issue.name}이라는 branch를 생성하고 master에서 switch한다.

```bash
git add ./${issue.name}/${github.username}.${file.extension}
git commit -m "solve ${issue.name} (#${issue.no})"
git push origin ${issue.name}
```

- ${issue.name} 문제를 풀고 커밋 양식에 맞게 작성 후 origin의 ${issue.name} branch로 push
- 꼭 해당 파일만 push할 것


### Pull Request

```bash
git pull upstream master
```

- Pull Request를 생성하기 전에 최신 상태로 만들어 줌

- Github를 통해 origin의 ${issue.name} branch를 Pull 해달라고 upstream에 요청을 보낸다.

### Code Review 

- 코드 리뷰 후 승인이 되면 upstream의 master branch에 병합됨

### Merge

- 병합 후 git pull upstream master를 통해 최신 데이터 유지하고 다른 문제 풀이



