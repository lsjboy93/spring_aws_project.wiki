# Git Convention

## Commit Message

> 1. 대문자로 시작
> 2. `.`  사용 안함
> 3. `what` 과 `why` 중심
> 4. 작성자, 작성시간 등의 정보는 제외

### Add (추가)

```
Add A [to 위치] [for 목적]
```

### Update (수정)

```
Update A [in 위치] [to 목적]
```

### Fix (해결)

```
Fix A [in 위치] [that 설명] [to 목적]
```

### Move (이동)

```
Move A to 위치
```

### Remove (삭제)

```
Remove A [from 위치]
```

### Simplify (단순화)

```
Simplify A
```

### Refactor (전면수정) 

```
Refactor A
```

### Set (변수 등 작은 수정)

```
Set A to 값
```

### Rename (이름변경)

```
Rename A to 이름
```

### 참고문서

[Refer1 | Commit Message](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)

[Refer2 | Commit Convention](https://meetup.toast.com/posts/106)

## Collaboration Convention

>1. `master` 브랜치 적용은 관리자로 제한
>2. `develop` 브랜치를 개발 최상단으로 사용
>3. 개발 feature 별로 브랜치 생성 후 `develop` 브랜치에 적용
>4. feature 브랜치는 적용 후 삭제
>5. pull은 `develop`, push는 `개별브랜치`

### Flow Example

> [Git-school | Visualizing-git](https://git-school.github.io/visualizing-git/)

![image](https://user-images.githubusercontent.com/59906546/88124018-10634500-cc07-11ea-8828-8ac3ff9153f6.png)

### Branch

- 브랜치 이동

```bash
$ git checkout 브랜치이름
```

- 생성 후 브랜치 이동

```bash
$ git checkout -b 브랜치이름
```

- 브랜치 리스트

```bash
$ git branch
```

- `develop` 브랜치에 적용

```bash
# 작업 위치 : develop에 적용할 branch

# 현재 branch 확인 (결과 중 좌측에 별표가 있는 branch가 현재 위치)
$ git branch

# 상태 확인
$ git status

# add, commit
$ git add .
$ git commit -m "Add A to B"

# push
$ git push origin 현재브랜치이름

# 이후 gitlab에서 merge request

# 관리자가 merge
```

- merge request 

  - push한 브랜치(testkenny) 에서 Merge request

    ![image](https://user-images.githubusercontent.com/59906546/88127345-54a61380-cc0e-11ea-91de-2a3bff71f55e.png)

  - Change branches

    ![image](https://user-images.githubusercontent.com/59906546/88127399-77d0c300-cc0e-11ea-8c2d-3e42ac227876.png)

  - `develop` 브랜치 선택

    ![image](https://user-images.githubusercontent.com/59906546/88127469-a64e9e00-cc0e-11ea-95b3-a68402815fa8.png)

  - Submit merge request

    ![image](https://user-images.githubusercontent.com/59906546/88127496-bbc3c800-cc0e-11ea-82b6-c9b80e99666a.png)

- 브랜치 삭제

```bash
$ git branch -d 브랜치이름
```

