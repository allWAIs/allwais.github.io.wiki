# 2022.11.28
allWAIs 컴포넌트, 기술스택, 페이지 계획

# 2022.11.29
allWAIs 페이지 디자인 figma로 작성

# 2022.11.30
allWAIs 계획 검토

# 2022.12.01
allWAIs 페이지 작성

# 2022.12.02~2022.12.04 
트러블 슈팅


1. webpack으로 번들링한 파일에서 import 가능한 function이 한 개도 없었다.

- webpack의 번들링에서 자세한 문제점을 찾기 위하여, 압축과 랜덤화시키는 함수들을 모두 제외시켰다.

- 번들링된 파일이 문제가 없다고 판단되어, 번들링된 파일을 node_module에서 src 폴더로 이동시켰다.

<br/>

2. eslint와 다른 많은 문제들이 생겼다.

- webpack이 문제 있게 번들링시킨 것인가? 라고 생각하고 검색해봤으나 문제가 없었다.

- eslint disable을 시키니 문제가 없이 실행되었다.

<br/>

3. https://browser.esm.js.map/에 대한 Compiled error가 생겼다.

![image](https://user-images.githubusercontent.com/18400730/205528576-7ea5d7b4-7870-476a-a2f3-a7318ab83439.png)

- webpack에서 map에 대한 loader를 설치하는 것으로 해결했다.

<br/>

4. Cannot read properties of null

![image](https://user-images.githubusercontent.com/18400730/205528682-e0308f65-4c3e-4339-ac04-d1105fdd169f.png)

- esbuild가 styled components를 해결하지 못해서 생긴 문제였다. babel을 세팅한 후 esbuild를 실행하거나, babel을 선택해야하는 선택지가 생겼다.

- allWAIs 팀원과의 회의로 이전에 ts로 전환하자는 의견이 있어서, babel과 ts로 진행할 것 같다.

<br/>

# 2022.12.05

프로젝트 툴체인을 알고 있는 범위 내에서, 새로 배우고 싶은 것을 얹었기 때문에, 프로젝트에 어울리는 번들러를 찾지 못한 것 같다.
<br/>
주말간의 트러블 슈팅을 하면서, ES module을 쉽게 적용할 수 있는 rollup으로 수정하기로 하였다.

# 2022.12.06

react-wai library의 peerdependencies에 있는 react와 allWAIs dependencies에 있는 react가 충돌이 일어났다.
![image](https://user-images.githubusercontent.com/18400730/205901287-68ce0335-565f-4611-9492-fd5c19805f15.png)

<br/>
이를 해결하기 위하여 dependencies, devdependencies, peerdependencies를 공부하였다. dependencies는 일반적인 실행에서 사용되는 node modules를 이야기하고, devdependencies 같은 경우는 런타임에는 실행되지않고 개발환경에서만 실행되고, peerdependencies는 버전이 호환성으로 강제되는 경우에 사용되었다. 라이브러리에서는 peerdependencies를 사용하라고 사용해서 문제가 생겼던 것 같다.

# 2022.12.07
프리티어와 eslint를 어제 적용하였더니, cr에러가 발생했다.
![image](https://user-images.githubusercontent.com/18400730/206061824-bcd63f21-3cb7-4df9-a600-394272719e4d.png)
<br/>
eslint파일에 prettier endOfLine을 적용하여 해결하였다
```
    rules: {
        'prettier/prettier': [
            'error',
            {
                endOfLine: 'auto',
            },
        ],
    },

```

# 2022.12.08
gh-pages를 publish는 build 폴더에 bundle된 파일을 업로드한다. 문제는, 이 파일이 git에 올라갈 필요가 없는데 불필요하게 업데이트가 되기 때문에 git에 build의 업로드를 막기 위하여 gitignore에서 제외해야한다.

## 문제점
git에 업로드할 때 build폴더가 gitignore에 없어야하지만, gh-pages에서 업로드를 위해서는 build가 gitignore에 없어야한다

## 해결책
```
npm run build
remove build/ .gitignore
gh-pages -d build
add build/ .gitignore
```
물론 remove build/ .gitignore와, add build/ .gitignore는 존재하지 않는 명령어이기 때문에 이를 새로 만들어줄 필요가 있었다. 명령어를 remove add 두 개로 나누기 때문에, cmd 폴더에 파일을 addBuild.js, removeBuild.js 두개로 만들었다.

removeBuild.js
```
import { readFileSync, writeFileSync } from 'fs';

const fileOptions = { encoding: 'utf8', flag: 'r' };
const fileText = readFileSync('.gitignore', fileOptions);

console.log('remove build/ in .gitignore');
writeFileSync('./.gitignore', fileText.replace('\nbuild/', ''));
```

addBuild.js
```
import { readFileSync, writeFileSync } from 'fs';

const fileOptions = { encoding: 'utf8', flag: 'r' };
const fileText = readFileSync('.gitignore', fileOptions);

console.log('add build/ in .gitignore');
writeFileSync('./.gitignore', fileText + '\nbuild/');
```

package.json scripts:deploy를 다음과 같이 수정하는 것으로 npm run deploy를 한번 사용하는 것으로 build 폴더를 핸들링하면서 publish를 할 수 있게 되었다.
```
"deploy": "npm run build && npm run removebuild && gh-pages -d build && npm run addbuild"
```

## 문제점
![image](https://user-images.githubusercontent.com/18400730/206390221-8074d2f3-f871-4b42-9988-2e1453536c5b.png)

## 해결책
library를 배포할 때 type을 module로 배포해준 것이 문제가 됬었다. next.js와 같은 ssr 방식을 사용하는경우 외부 모듈을 가져올 때 cjs를 사용하는 경우를 대비하여 type을 비워두고, main에 cjs module에 esm을 배치시켜서 해결했다.
```
  "main": "index.cjs.js",
  "types": "index.d.ts",
  "module": "index.esm.js",
```