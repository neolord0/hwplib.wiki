# HWP 파일 구조와 HWPLIb에 대하여

## 1. MS Compound File Binary Format
; hwp 파일은 MS 오피스 파일과 동일하게 MS Compound File Binary Format(CFBF)을 하부 구조로 채택하고 있다. CFBF은 디스크 구조인 FAT(File Allocation Table)을 파일 내부에 구현한 것이다. FAT이 디렉토리와 파일로 계층적으로 구성된 것처럼, CFBF는 Storage와 Stream으로 구성된다.