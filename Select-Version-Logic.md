## 고려해야할 사항
### 경우의 수
- [x] 0.x
- [x] 0.x.x
<br></br>
### 사용할 수 있는 기호
- [x] ^ : 최신 마이너 버전
- [x] ~ : 최신 패치 버전
- [ ] \* : 모든 버전
  - pragma solidity \*
  - pragma solidity \*.0
  - pragma solidity \*.x
  - pragma solidity \*.\*
  - pragma solidity \*.\*.0
  - pragma solidity \*.\*.x
  - pragma solidity \*.\*.\*
  - pragma soldity 0.\*
  - pragma soldity 0.\*.\*
  - pragma soldity 0.0.\*
- [x] = : 특정 버전
- [x] ≥ : 특정 버전 이상
- [x] ≤ : 특정 버전 이하
- [x] > : 특정 버전 초과
- [x] < : 특정 버전 미만
- [x] 숫자만 기입
  - pragma solidty 0.x.x
- [x] range 설정
  - ≥0.4.5 ≤0.7.0

|기호|명칭|예시|의미||
|:---:|:----------------------------:|:----------------------------:|:----------------------------:|:----------------------------:|
|^ | 캐럿 (Caret) | ^1.2.3 | 마이너, 패치 업데이트 허용(MAJOR 고정. 최상위 0이 아닌 숫자까지만 고정) | 기능 추가는 허용하지만 breaking change는 피하고 싶을 때. 일반적으로 가장 높은 버전이 설치됨 (e.g., 1.9.9)
|~ | 틸드 (Tilde) | ~1.2.3 | 패치 업데이트만 허용(마이너 고정) | 새 기능 없이 버그 수정(patch) 만 받고 싶을 때. 가장 최신 (e.g., 1.2.9)
|* | 와일드카드 | *, 1.2.* | 모든 버전 허용 | 테스트나 로컬에서 사용 추천. 실제 배포 환경은 지양.   (e.g., >=1.2.0 <1.3.0)
|x, X | 와일드카드 숫자 | 1.2.x, 1.x | 특정 자리 수만 고정, 나머지는 아무 버전 허용 | 명시적 범위 설정
|= | 정확한 버전 | =1.2.3 또는 1.2.3 | 해당 버전만 허용 | 정밀제어 필요한 경우
|<, <= | 미만 / 이하(bracket) | <2.0.0 | 특정 버전보다 낮거나 같은 버전만 허용 |  
|>, >= | 초과 / 이상 | >=1.2.3 | 특정 버전 이상만 허용 |  
|- | 하이픈 범위 | 1.2.3 - 2.3.4 | 해당 범위 전체 포함 |  
|\|\| | 논리합(OR) | <2.1.0 \|\| >2.6.0: 2.0.1, 3.1.0 | 여러 조건 결합 |  

### Caret Usage Strategy
* 가장 왼쪽 0이 아닌 자리까지만 고정. (Locks the left-most non-zero digit)
* Examples:

    - `^1.2.3` → `>=1.2.3 <2.0.0`
    - `^0.2.3` → `>=0.2.3 <0.3.0`
    - `^0.0.3` → `>=0.0.3 <0.0.4`
* 새로운 기능 추가는 허용하지만, 호환성을 깨뜨리는 변경(breaking changes)은 방지할 때 사용
* 0.x.y는 안정 버전이 아니기에 신중히 사용할 것

|시작 버전|허용 범위|설명|
|:---:|:----------------------------:|:----------------------------:|
|^1.2.3 | >=1.2.3 <2.0.0 | 일반적인 caret 규칙|
|^0.2.3| >=0.2.3 <0.3.0 | 0.x 버전에서는 patch만 업그레이드 허용|
|^0.0.3 | >=0.0.3 <0.0.4 |  |

### package.json Examples
```json
"dependencies": {
  "lib-a": "^1.0.0",  // Accepts 1.x.x
  "lib-b": "~2.2.0"   // Accepts 2.2.x only
}
```

### Pre-release / Build metadata
1. 사전 릴리즈 버전 : 
    - PATCH 뒤에 하이픈(-)과 점(.)으로 구분된 식별자(영문자, 숫자, 하이픈만 가능)를 붙여서 표시함
    - 식별자는 비어 있으면 안 되고, 숫자 식별자 앞에 0이 오면 안 됨
    - 사전 릴리즈는 정식 릴리즈보다 우선순위가 낮고, 불안정하거나 실험적인 기능이 포함됨
    
    e.g.)  `1.0.0-alpha`, `1.0.0-alpha.1`, `1.0.0-0.3.7`, `1.0.0-x.7.z.92`, `1.0.0-x-y-z`
    
2. 빌드 메타데이터 : 
    - PATCH 또는 사전 릴리즈 버전 뒤에 + 기호를 붙이고 식별자를 점(.)으로 이어붙여서 표시함
    - 식별자는 영문자, 숫자, 하이픈만 가능하며, 비어 있으면 안 됨
    - 버전 우선순위 비교에서는 빌드 메타데이터는 무시됨
    
    e.g.) `1.0.0-alpha+001`, `1.0.0+20130313144700`, `1.0.0-beta+exp.sha.5114f85`
    
3. 우선순위 : 
    - 정렬 기준: `MAJOR` → `MINOR` → `PATCH` → `사전 릴리즈`
    - 빌드 메타데이터는 비교 시 무시
    - 숫자는 크기 비교, 문자열은 사전순 비교하며, 사전 릴리즈는 정식 버전보다 항상 낮음
```
1.0.0-alpha
< 1.0.0-alpha.1
< 1.0.0-alpha.beta
< 1.0.0-beta
< 1.0.0-beta.2
< 1.0.0-beta.11
< 1.0.0-rc.1
< 1.0.0
```
***

## List
### 1. 부버전과 일치하는 것 중 가장 높은 버전을 고르면 되는 경우
- [x] 캐럿 기호(^)
- [x] ~
- [x] ≥
- [x] range
- [ ] \*

### 2. 추출한 target_version과 동일한 버전을 고르면 되는 경우
- [x] =
- [x] ≤
- [x] 숫자만 기입
    
### 3. 입력한 버전의 패치버전에서 -1(list에서)
- [x] <
    
### 4. 입력한 버전의 패치버전에서 +1(list에서)
- [x] >
    
### 5. range로 들어온 경우
- [x] 기호에 따른 1-4 로직 연결


### References
- [[npm Docs - Using SemVer](https://docs.npmjs.com/cli/v6/using-npm/semver)](https://docs.npmjs.com/cli/v6/using-npm/semver)
- [[npm Docs - About Semantic Versioning](https://docs.npmjs.com/about-semantic-versioning)](https://docs.npmjs.com/about-semantic-versioning)
- [[semver.org](https://semver.org/)](https://semver.org/)
- [[npm version cheatsheet](https://gist.github.com/jonlabelle/706b28d50ba75bf81d40782aa3c84b3e)](https://gist.github.com/jonlabelle/706b28d50ba75bf81d40782aa3c84b3e)