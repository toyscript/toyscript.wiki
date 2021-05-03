# 프로젝트 구현 중 발생한 에러 목록

- 여러 개의 에러를 중복해서 올리지 마세요. 


- [프로젝트 에러 목록]
    - [개발환경 관련 에러](#개발환경-에러)
    - [구현 관련 에러](#구현-에러)
    - [기타 관련 에러](#기타-에러)
    
## 개발환경 관련 에러

### 1. 개발환경 구축 및 유지보수 과정에서 에러가 발생했다면 무엇이었는지 기입해주세요

예시)
- VM 연결 오류
- 파이썬 가상환경 설정 오류
- VM에서 git clone 오류
- 기타


### 2. 에러를 해결한 방법을 설명해주세요. (해결 방법이 설명된 link가 있다면 첨부해주세요. 해결 방법을 못 찾을 시, 5. 궁금한 점에 기입해주세요.)




### 3. 그 외 궁금한 점이나 추가적인 에러가 있다면 기입해주세요.

1. 
2. 





## 구현 이슈


## 1. 구현 시 에러가 있었다면 무엇이었는지 기입해주세요

[1] npm start 에러 시 아래 에러 발생
```
gimsuyeon-ui-MacBookAir:frontend sy$ npm start

> frontend@0.1.0 start /Users/sy/Desktop/toyscript/frontend
> react-scripts start


There might be a problem with the project dependency tree.
It is likely not a bug in Create React App, but something you need to fix locally.

The react-scripts package provided by Create React App requires a dependency:

  "webpack-dev-server": "3.11.1"

Don't try to install it manually: your package manager does it automatically.
However, a different version of webpack-dev-server was detected higher up in the tree:

  /Users/sy/node_modules/webpack-dev-server (version: 2.9.7) 

Manually installing incompatible versions is known to cause hard-to-debug issues.

If you would prefer to ignore this check, add SKIP_PREFLIGHT_CHECK=true to an .env file in your project.
That will permanently disable this message but you might encounter other issues.

To fix the dependency tree, try following the steps below in the exact order:

  1. Delete package-lock.json (not package.json!) and/or yarn.lock in your project folder.
  2. Delete node_modules in your project folder.
  3. Remove "webpack-dev-server" from dependencies and/or devDependencies in the package.json file in your project folder.
  4. Run npm install or yarn, depending on the package manager you use.

In most cases, this should be enough to fix the problem.
If this has not helped, there are a few other things you can try:

  5. If you used npm, install yarn (http://yarnpkg.com/) and repeat the above steps with it instead.
     This may help because npm has known issues with package hoisting which may get resolved in future versions.

  6. Check if /Users/sy/node_modules/webpack-dev-server is outside your project directory.
     For example, you might have accidentally installed something in your home folder.

  7. Try running npm ls webpack-dev-server in your project folder.
     This will tell you which other package (apart from the expected react-scripts) installed webpack-dev-server.

If nothing else helps, add SKIP_PREFLIGHT_CHECK=true to an .env file in your project.
That would permanently disable this preflight check in case you want to proceed anyway.

P.S. We know this message is long but please read the steps above :-) We hope you find them helpful!

npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! frontend@0.1.0 start: `react-scripts start`
npm ERR! Exit status 1
npm ERR! 
npm ERR! Failed at the frontend@0.1.0 start script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     /Users/sy/.npm/_logs/2021-04-04T11_18_35_293Z-debug.log
```


## 2. 문제가 발생한 코드를 기입해주세요

[1] npm start



## 3. 에러를 어떻게 고칠 것 인지 설명해주세요. (해결 방법이 설명된 link가 있다면 첨부해주세요. 해결 방법을 못 찾을 시, 5. 궁금한 점에 기입해주세요.)

[1] `6. Check if /Users/sy/node_modules/webpack-dev-server is outside your project directory. For example, you might have accidentally installed something in your home folder.` 설명에서 나온 경로의 node_modules 폴더 삭제

## 4. 오류 해결 시 어려운 점을 아래 리스트 중에 체크하고 어떻게 해결해야 될지 자세히 기입해주세요.

- 에러 Label

| 에러 Label| 해당사항 체크(✅,❎ ) |
| ------ | ------ |
| 버그(코드오류) |  |
| 서버 에러 |  |
| 통신 에러 |  |
| local 에러 |  |
| gitlab 에러 |  |
| 기타 에러 |  |

- 에러에 대한 자세한 설명 및 해결방안:



## 5. 그 외 궁금한 점을 기입해주세요.

1. 
2. 










