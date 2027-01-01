# english-study-voice

[english-study-web](https://github.com/kyh5270/english-study-web) 앱이 들려주는 영어 음성 파일입니다. 앱 저장소의 용량 한도 때문에 새 음성을 여기에 둡니다.

- `voice/`는 미국 발음, `voice-gb/`는 영국 발음입니다. 파일 이름은 읽을 말과 목소리에서 정해집니다.
- `hear/1/`은 앱이 내 녹음을 기기 안에서 글로 옮길 때 쓰는 TinyASR 엔진과 모델입니다. 출처와 사용 허가는 그 폴더의 `NOTICE.txt`에 있습니다. 파일을 바꿀 때는 새 번호의 폴더를 만듭니다.
- `rhythm.json`은 긴 말마다 잰 쉼입니다.
- Actions의 "음성 만들기"가 앱 저장소의 문장 가운데 녹음이 없는 것만 만들고, 받아써서 다르게 들리면 다시 만든 뒤 Pages로 내보냅니다.
- 학습 기록은 여기에 없습니다.
