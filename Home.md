# HWP 파일 구조와 HWPLIb에 대하여

## 1. MS Compound File Binary Format
; hwp 파일은 MS 오피스 파일과 동일하게 MS Compound File Binary Format(CFBF)을 하부 구조로 채택하고 있다. CFBF은 디스크 구조인 FAT(File Allocation Table)을 파일 내부에 구현한 것이다. FAT이 디렉토리와 파일로 계층적으로 구성된 것처럼, CFBF는 Storage와 Stream으로 구성된다.

<img width="452" alt="그림1" src="https://user-images.githubusercontent.com/24711108/124703209-d4ff7a80-df2c-11eb-8466-992349d0de25.png">

이 구조의 장점은 파일 전체를 다시 쓰지 않고도, 특정 스트림을 추가/삭제/수정 할 수 있다는 데 있다. 아마도, 이 때문에 hwp 파일의 하부 구조로 채택되었을 거 같다.
이 부분을 파싱하기 위해, HWPLib는 Apache POI 라는 라이브러리를 사용한다.
