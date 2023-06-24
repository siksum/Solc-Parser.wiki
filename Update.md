## V1 update

1. solc version list crawling 방식
   - ethereum/solidity release 페이지에서 정적 크롤링
   - selenium, chromedriver를 이용한 동적 크롤링
   - request 모듈을 이용한 크롤링
   → https://binaries.soliditylang.org/macosx-amd64/list.json에서 release key 추출하는 방식(solc-select 방식 차용)
   → solc_list.txt output을 따로 두지 않더라도 빠르게 list 형태로 접근 가능함

2. 명령 실행 방식
   - shell script로 사용자의 입력을 처리하고, 기호에 따른 로직을 수행함. 최종적으로 solc-select install/use 하는 방식
   → 수행 로직은 parse.py에 모두 정의하고 main.py에서 호출하는 방식(python으로 모두 처리 가능함)

3. 버전 파싱
   - range로 들어왔을 때, max 버전에 위치한 기호에 따라 로직을 수행하도록 정의
   → min 버전에 위치한 기호에 따른 로직을 수행하며 `<`, `<=` 와 함께 다른 기호가 정의되어 있다면, 기호 뒤에 기술된 버전이 min 버전이 아니더라도 해당 기호에 따른 로직을 처리함

4. 적절한 버전 선택(가장 높은 패치 버전을 선택해야 할 때)
   - 부버전을 추출하여 같은 버전 리스트에 같은 부버전이 있을 때, 패치 버전에서 -1/+1
   → 해당 버전이 리스트에 존재할 때, 바로 앞/뒤 버전을 선택하도록 변경(따로 부버전 추출할 필요 없음)


***

## V2 update
1. 버전 파싱
   - pyparsing 방식에서 범위로 들어온 버전에 대해 처리하지 못하는 issue 발생
   - 정규 표현식으로 추출하는 방식으로 변경

2. solc-select dependency 제거
   - version install/use를 solc-select 명령을 subprocess로 처리하던 것을 내부 로직으로 가져와 바로 처리할 수 있도록 변경
   - 기존에는 이미 설치되어 있는 버전이라도 중복해서 설치되었음
   - input 파일에 대해 여러 번 설치하여 시간이 오래걸리는 문제가 발생하였으나, 설치된 버전을 확인하는 로직을 추가해 실행 속도를 높임

3. 복수 version install 기능 추가
   - solc-select에서는 한 번에 하나의 버전만 설치할 수 있음
   - 복수로 입력한 버전에 대해 한 번에 처리할 수 있음

4. uninstall 기능 추가
   - 불필요한 버전 바이너리에 대해 삭제할 수 있는 기능
   - 복수 버전 삭제 가능
   - 삭제 후, use로 설정된 버전 또한 삭제 되도록 update

5. 옵션 추가
   - 설치 가능한 버전 리스트, solc binary install/uninstall/use, 현재 solc 버전 및 설치된 버전 목록 출력 옵션 추가