# 대한민국 유통·물류 바코드 및 감열 라벨 인쇄 실무 가이드 (880 EAN-13, 쿠팡 로켓그로스, 폼텍, SLCS/ZPL)

설치나 회원가입 없이 브라우저에서 바로 실행되는 무료 온라인 바코드·QR코드 스튜디오 **[bakodeu.com](https://bakodeu.com/)** 의 한국 유통·이커머스·제조 실무 레퍼런스 문서입니다.

## 바로가기 도구 모음
- **통합 바코드 생성기 (전 111종 규격)**: [https://bakodeu.com/](https://bakodeu.com/)
- **880 유통표준코드 (EAN-13) 체크디지트 자동 계산**: [https://bakodeu.com/ean-13/](https://bakodeu.com/ean-13/)
- **쿠팡 로켓그로스 바코드 (Code 128)**: [https://bakodeu.com/code128/](https://bakodeu.com/code128/)
- **엑셀 대량 생성 및 폼텍·아이라벨 A4 / 빅솔론·제브라 감열 인쇄**: [https://bakodeu.com/label/](https://bakodeu.com/label/)
- **유효기간 없는 고해상도 정적 QR코드 생성기 (SVG 벡터 지원)**: [https://bakodeu.com/qr/](https://bakodeu.com/qr/)
- **물류 박스용 GS1-128 & ITF-14**: [https://bakodeu.com/gs1-128/](https://bakodeu.com/gs1-128/) | [https://bakodeu.com/itf-14/](https://bakodeu.com/itf-14/)
- **카메라·이미지 바코드 및 QR 스캐너 (ZXing-C++ WASM)**: [https://bakodeu.com/scan/](https://bakodeu.com/scan/)

## 1. 대한민국 880 유통표준코드 (EAN-13) 체크디지트 계산 원리
대한상공회의소 유통물류진흥원(코리안넷)에서 부여하는 대한민국 국가번호 프리픽스는 `880`입니다. 앞 12자리 숫자(`d1`~`d12`)에서 홀수 자리 합계에 `1`을 곱하고 짝수 자리 합계에 `3`을 곱한 뒤, 합산값의 일의 자리를 `10`에서 뺀 값(`10`이면 `0`)이 13번째 검증 숫자(Check Digit)가 됩니다.

`bakodeu.com`의 [EAN-13 생성기](https://bakodeu.com/ean-13/)는 12자리만 입력해도 13번째 체크디지트를 자동으로 산출하며, 13자리를 입력할 경우 오타 여부를 즉시 검증합니다.

## 2. 쿠팡 로켓그로스 입고 라벨 규격 및 203dpi 감열 도트 정렬
쿠팡 로켓그로스 입고 상품에는 영문·숫자 혼합 표기가 가능한 `Code 128` 규격과 상품명·옵션명·유통기한 표기가 요구됩니다. 일반적인 `50×30mm` 또는 `60×40mm` 감열 롤 라벨 프린터(203dpi = `1mm당 8도트`)에서 브라우저 이미지를 그대로 축소 인쇄하면 디더링으로 인해 바 경계가 흐려집니다.

[라벨 인쇄 스튜디오](https://bakodeu.com/label/)는 프린터 헤드 해상도(203dpi / 300dpi)의 정수 도트 배수에 맞춰 최소 모듈 폭(X-dimension)을 스냅하며, 다음 감열 프린터 네이티브 명령어를 직접 생성합니다.
- **빅솔론 (Bixolon)**: `SLCS` 명령어 생성 및 WebUSB / Web Serial 직접 전송
- **제브라 (Zebra)**: `ZPL II` (`^BY`, `^BC`, `^BQ` 등)
- **TSC / 호환 기종**: `TSPL` 및 `EPL2`

## 3. 국내 A4 라벨지 규격 프리셋 (폼텍 & 아이라벨)
엑셀에서 복사한 2열 데이터(A열: 바코드 값, B열: 품명·옵션 캡션, 최대 10,000건)를 붙여넣어 아래 국내 표준 A4 라벨지에 1:1 물리 치수(`mm`)로 즉시 배치할 수 있습니다.
- **폼텍 (Formtec)**: `3102`, `3104`, `3105`, `3106`, `3107`, `3108`, `3112`, `3114`, `3218`
- **아이라벨 (iLabel)**: `CL551`, `CL540`, `CL239`, `CL238`, `CL237`, `CL227`, `CL224`

## 4. 개인정보 및 데이터 보안
모든 바코드 렌더링(`BWIPP / bwip-js`), 일괄 ZIP 패키징(`fflate`), 이미지 스캔 판독(`ZXing-C++ WebAssembly`)은 100% 방문자의 브라우저 내부에서만 동작하며 외부 서버로 어떠한 코드나 파일도 업로드하지 않습니다.

## 실무 기술 아티클
- [880 바코드(코리안넷 유통표준코드) 발급 기준과 체크디지트 계산법](https://bakodeu.com/blog/880-koreannet-ean13-check-digit-guide/)
- [쿠팡 로켓그로스 바코드 규격 및 폼텍 3102, 아이라벨 A4 인쇄 가이드](https://bakodeu.com/blog/coupang-rocket-growth-formtec-ilabel-barcode-guide/)
- [빅솔론 감열 프린터 바코드 출력 가이드: SLCS, ZPL II 및 도트 설정](https://bakodeu.com/blog/bixolon-thermal-printer-slcs-zpl-barcode-guide/)
