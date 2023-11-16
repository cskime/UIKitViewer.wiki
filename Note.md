## 추가 개발 예정

- 예시 코드 보기
- Apple document page로 이동 (safari)
- 색상 선택하는 palette 변경 -> iOS 기본 지원 palette 사용
- 속성 이름 및 namespace 위치 변경 -> 속성 이름 더 강조, namespace는 오른쪽에 작게 붙는 방식
- Calendar view 추가

## 코드 개선 사항

- 각 component에 더 적합한 방식으로 preview 보여주기
- 각 속성에 더 적합한 방식의 control 만들기
- 모듈화

## iOS 버전 대응

- 앱을 실행한 device에 설치된 iOS version보다 낮은 버전에서 사용하던 view 디자인을 사용할 방법은 아직 없는 것 같음
- 먼저 현재 설치된 iOS version에 맞는 view들만 사용하도록 개발하자
- 다른 버전의 UIKit view들을 보고 싶다면, 해당 iOS version이 설치된 device로 확인하면 된다.
