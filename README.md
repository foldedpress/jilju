# 질주체 Jilju 1.100

![질주체](images/og.png)

오른쪽으로 12도 기울이고, 가로획의 왼쪽 끝을 모두 칼날처럼 깎은 글꼴입니다. 바람이 앞에서 불어와 뒤로 지나간 듯 보이도록 했습니다. ㅅ, ㅈ, ㅊ의 오른 다리는 어느 글자에서나 기둥과 나란히 내려오게 했습니다.

Stripe에는 글자의 위쪽에 속도선을 그었습니다. 줄은 아래로 갈수록 26에서 54까지 굵어지고, 틈은 46에서 18까지 좁아지다 통으로 이어집니다(글자 크기 1,000 기준).

소개와 써 보기: https://notjust.co.kr/jilju/

## 내려받기

[Jilju.zip](https://github.com/foldedpress/jilju/releases/latest/download/Jilju.zip): OTF, 웹용 WOFF2, 라이선스 전문

지금까지는 맥의 크롬 브라우저에서만 확인했습니다. 종이에 찍어 보거나 인디자인, 일러스트레이터, 윈도에서 써 보지는 못했습니다.

## 1.100에서 바뀐 내용

- 주, 조, 좌의 ㅈ이 질, 체의 ㅈ, ㅊ과 다른 모양이었습니다. 두 다리를 벌리던 꼴을 없애고, ㅅ, ㅈ, ㅊ 모두 오른 다리가 어깨에서 꺾여 기둥과 나란히 내려오는 한 가지 모양으로 맞췄습니다. 받침도 같습니다.
- ㅈ, ㅊ의 왼 삐침이 윗줄 칼날이 끝나는 데서 바로 이어지게 했습니다.
- ㅜ, ㅠ, ㅝ, ㅞ, ㅍ, ㄲ에서 칼날 끝과 기둥이 조금씩 어긋나 생긴 턱을 없앴습니다.
- 짙기 편차 Regular 13.1%에서 12.8%로

짙기 편차는 글자마다 먹이 차지하는 넓이의 편차입니다. 작을수록 고릅니다. 전체 기록은 [FONTLOG](FONTLOG.txt)에 있습니다.

## 견본

![Regular, Stripe](images/styles.png)

![이어 쓴 글](images/text.png)

## 규칙

- 왼쪽 끝을 칼날로 깎았습니다. 가로획은 왼쪽 아래를, 기둥은 밑을 비스듬히 잘랐습니다.
- ㅇ은 여덟모로 깎았습니다. 네모난 ㅁ과 헷갈리지 않도록 모서리를 더 크게 깎았습니다.
- 0에는 사선을 그었습니다. O와 갈리도록 허리를 비스듬히 비웠습니다.

## 글자

한글 11,172자를 모두 넣었습니다. 여기에 한글 낱자 93자, 로마자와 유럽 글자, 그리스 글자, 숫자, 문장부호와 기호를 더해 모두 12,322자입니다. 한자와 가나, 키릴 글자는 넣지 않았습니다.

## 쓰는 법

24pt 이상 제목. 행간 130~150%. 한글과 로마자에 커닝을 넣었으니, 쓰는 프로그램에서 커닝을 '메트릭'으로 두세요.

## 라이선스

[SIL 오픈 폰트 라이선스 1.1](OFL.txt)을 따릅니다. 인쇄, 웹, 영상, 로고에 무료로 쓸 수 있고, 고치거나 다시 나눠도 됩니다. 글꼴 파일만 따로 팔 수는 없습니다. 고친 글꼴을 나눌 때는 같은 라이선스를 붙여야 합니다.

## AI 활용

이 글꼴은 AI(Claude)를 써서 만들었습니다. 글자를 그리는 스크립트와 글꼴 파일, 검사, 소개 페이지와 이 문서를 Claude와 함께 작업했습니다. 글꼴의 방향을 잡고 시안을 고르고 고칠 곳을 짚은 사람은 한하람입니다.

이미지 생성 AI는 쓰지 않았습니다. 글자의 윤곽은 모두 [build](build/BUILD.md)의 스크립트로 계산했습니다.

## 함께 만든 여덟 벌

- [세모꼴](https://github.com/foldedpress/semokkol): 곁줄기를 세모로 바꾼 글꼴
- [모깎기체](https://github.com/foldedpress/mokkakgi): 꺾이는 곳마다 45도 틈을 낸 글꼴
- **질주체**: 획의 왼쪽 끝을 칼날로 깎은 기운 글꼴
- [굽은관체](https://github.com/foldedpress/gubeungwan): 둥글게 휜 관에 구슬을 꿴 글꼴
- [기운모꼴](https://github.com/foldedpress/kiunmo): 두 줄에 한 칸씩 기운 픽셀 이탤릭
- [방울모꼴](https://github.com/foldedpress/bangulmo): 픽셀 칸마다 방울을 놓아 이은 글꼴
- [주사선체](https://github.com/foldedpress/jusaseon): 브라운관의 주사선으로 그은 글꼴
- [오락실체](https://github.com/foldedpress/oraksil): 아래로 갈수록 점이 작아지는 글꼴

## 만든 곳

접힌프레스, 한하람디자인스튜디오 (https://notjust.co.kr)

## English

A heavy Hangul face slanted 12 degrees, with every horizontal stroke cut to a blade on the left. The Stripe cut adds speed lines that thicken toward the baseline.

- All 11,172 modern Hangul syllables, Latin with European accents, Greek, figures, punctuation and symbols: 12,322 characters
- Styles: Regular, Stripe
- 1.100 gives ㅅ, ㅈ and ㅊ one skeleton in every position. So far it has been checked only in Chrome on macOS, not in print, InDesign, Illustrator or Windows.
- Free for commercial use under the SIL Open Font License 1.1

This font was made with AI. Claude was used for the drawing scripts, font production, checks, web page and this document. Han Haram set the direction, chose between versions and pointed out what to fix. No image-generation AI was used.
