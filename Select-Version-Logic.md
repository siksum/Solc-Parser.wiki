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