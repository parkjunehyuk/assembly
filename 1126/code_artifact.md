# 🪙 스마트 거스름돈 계산기 (Smart Change Calculator)

x86 MASM 및 Irvine32 라이브러리를 기반으로 구현한 **프로시저 구조화 및 화폐 권종 연산 프로그램**입니다.  
고수준 언어(C, Java, Python)의 메소드 호출과 동일한 구조를 어셈블리어의 `PROC`, `CALL`, `RET` 및 스택(`PUSH`/`POP`) 원리로 구현했습니다.

---

## 📌 핵심 기능 요약

1. **금액 부족 예외 처리 (`CMP` + `JGE`)**
   - 지불한 금액이 물건 가격보다 적으면 오류 안내 메시지를 출력하고 다시 입력을 유도합니다.
2. **총 거스름돈 산출 (`SUB`)**
   - 지불 금액에서 물건 가격을 차감하여 반환할 총 거스름돈을 계산합니다.
3. **화폐 단위별 개수 분배 (`DIV` + `LOOP`)**
   - 5,000원 ~ 100원 권종별로 필요한 지폐 및 동전 개수를 순차적으로 계산하여 출력합니다.

---

## 💻 전체 소스 코드 (`ChangeCalc.asm`)

```masm
INCLUDE Irvine32.inc

; =====================================================================
; [1. 데이터 영역 (.data)] 안내 메시지, 입출력 변수 및 화폐 단위 배열 정의
; =====================================================================
.data
    msgTitle    BYTE "=== [어셈블리 기말 프로젝트] 스마트 거스름돈 계산기 ===", 0dh, 0ah, 0
    msgPrice    BYTE "1. 물건 가격을 입력하세요 (원): ", 0
    msgPaid     BYTE "2. 지불한 금액을 입력하세요 (원): ", 0
    msgError    BYTE "[오류] 지불 금액이 부족합니다! 다시 입력하세요.", 0dh, 0ah, 0dh, 0ah, 0
    msgChange   BYTE 0dh, 0ah, ">> 총 거스름돈: ", 0
    msgWon      BYTE " 원", 0dh, 0ah, "-------------------------------------------", 0dh, 0ah, 0
    msgUnit     BYTE " 원권/동전 개수: ", 0
    msgCount    BYTE " 개", 0dh, 0ah, 0

    price       DWORD ?                 ; 물건 가격
    paid        DWORD ?                 ; 지불 금액
    change      DWORD ?                 ; 총 거스름돈

    units       DWORD 5000, 1000, 500, 100
    unitCount   = ($ - units) / 4       ; 배열 요소 개수(4) 자동 계산

; =====================================================================
; [2. 코드 영역 (.code)]
; =====================================================================
.code

; [메인 프로시저] 고수준 언어의 메소드 호출처럼 3단계 프로시저를 순차 호출
main PROC
    mov edx, OFFSET msgTitle
    call WriteString

    call InputMoney             ; [호출 1] 금액 입력 및 부족 여부 검증
    call CalcChange             ; [호출 2] 총 거스름돈 산출 (SUB)
    call PrintUnits             ; [호출 3] 화폐 권종별 개수 분배 (DIV + LOOP)

    exit
main ENDP

; [프로시저 1] InputMoney : 금액 입력 및 조건 분기(CMP/JGE) 예외 처리
InputMoney PROC
RetryInput:
    mov edx, OFFSET msgPrice
    call WriteString
    call ReadInt                ; 키보드 입력값은 EAX에 저장됨
    mov price, eax

    mov edx, OFFSET msgPaid
    call WriteString
    call ReadInt
    mov paid, eax

    ; 지불 금액(EAX)과 물건 가격(price) 비교
    mov eax, paid
    cmp eax, price
    jge InputSuccess            ; 지불 금액 >= 물건 가격이면 정상 진행

    mov edx, OFFSET msgError    ; 부족할 경우 오류 출력 후 재입력 루프
    call WriteString
    jmp RetryInput

InputSuccess:
    ret                         ; 호출부(main)로 복귀
InputMoney ENDP

; [프로시저 2] CalcChange : 총 거스름돈 계산 (지불 금액 - 물건 가격)
CalcChange PROC
    mov eax, paid
    sub eax, price              ; EAX = paid - price
    mov change, eax

    mov edx, OFFSET msgChange
    call WriteString
    mov eax, change
    call WriteDec
    mov edx, OFFSET msgWon
    call WriteString

    ret                         ; 호출부(main)로 복귀
CalcChange ENDP

; [프로시저 3] PrintUnits : DIV(몫·나머지) 및 스택(PUSH/POP)을 활용한 권종별 출력
PrintUnits PROC
    mov ecx, unitCount          ; 반복 횟수 설정 (4회)
    mov esi, 0                  ; DWORD 배열 인덱스 초기화
    mov eax, change             ; 남은 거스름돈 초기값

NextUnit:
    ; WriteDec 호출 시 레지스터 값 변경을 막기 위해 스택에 백업
    push ecx
    push eax

    ; 1) 현재 화폐 단위 출력
    mov eax, units[esi]
    call WriteDec
    mov edx, OFFSET msgUnit
    call WriteString

    ; 2) 나눗셈(DIV)으로 화폐 개수(몫)와 남은 잔돈(나머지) 분리
    pop eax
    mov edx, 0                  ; [핵심] 32비트 나눗셈 전 나머지 레지스터(EDX) 0 초기화
    mov ebx, units[esi]
    div ebx                     ; EAX(몫: 개수), EDX(나머지: 다음 잔돈)

    push edx                    ; 다음 반복에 사용할 잔돈 백업

    ; 3) 계산된 화폐 개수(EAX) 출력
    call WriteDec
    mov edx, OFFSET msgCount
    call WriteString

    ; 4) 다음 화폐 단위(4바이트 이동)로 넘어가며 반복
    pop eax
    add esi, 4
    pop ecx
    loop NextUnit

    ret                         ; 호출부(main)로 복귀
PrintUnits ENDP

END main
```

---

## 🖥️ 실행 결과 예시

```text
=== [어셈블리 기말 프로젝트] 스마트 거스름돈 계산기 ===
1. 물건 가격을 입력하세요 (원): 3200
2. 지불한 금액을 입력하세요 (원): 2000
[오류] 지불 금액이 부족합니다! 다시 입력하세요.

1. 물건 가격을 입력하세요 (원): 3200
2. 지불한 금액을 입력하세요 (원): 10000

>> 총 거스름돈: 6800 원
-------------------------------------------
5000 원권/동전 개수: 1 개
1000 원권/동전 개수: 1 개
500 원권/동전 개수: 1 개
100 원권/동전 개수: 3 개
```